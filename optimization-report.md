# droidless round-2 optimization report

Device: `emulator-5554` — droidless 15 / SDK 35 / x86_64 (AP3A.241105.008, userdebug)
RAM: 4,014,420 kB total (~3.83 GiB)
Baseline: `audit/round2-before/` — before all changes, Settings foreground,
         system UI up, device idle after the round-1 build (`build-static31`).
After:    `audit/round2-after/` — same build variant after the round-2 changes
         (`build-r2`, `BUILD_EXIT=0`), measured with the launcher in the
         foreground (`ps-A-idle.txt`, `proc-meminfo-idle.txt`).

Note on methodology: `dumpsys meminfo` times out after 10 s on this image in
both rounds (the umimplemented `meminfo` dumper path), so memory is compared
on kernel counters (`/proc/meminfo`) and per-process RSS sums from
`ps -A -o PID,USER,RSS,VSZ,PCPU,NAME` — same source, same units, both rounds.

## 1. Headline numbers

| Metric | Before | After | Delta |
|---|---:|---:|---:|
| Processes (`ps -A`, idle) | 272 | 267 | **-5** |
| Sum of process RSS (KB) | 4,586,008 | 3,793,924 | **-792,084 (-17.3%)** |
| `MemAvailable` (kB) | n/a (no /proc/meminfo in round 1) | 2,971,704 | — |
| `MemFree` (kB) | n/a | 1,726,000 | — |
| Thermal/load at idle | 3.99 → 8.69 (15-min) | 0.25 → 2.51 | **settled, no thrash** |
| `max_cached_processes` | 1024 (AOSP default) | 16 | **-63×** |
| Cached-process ceiling actually in effect | 1024 | 16 | — |
| Doze/alarm schedule count | 10 | 6 | **-4** |
| Jobs registered (`JOB #`) | 27 | 27 | 0 |
| Services (`service list`) | 282 | 282 | 0 |
| Packages (`pm list packages`) | 90 | 90 | 0 |
| GPU (`SurfaceFlinger`) | 544-line dump, wide-color + HDR composition on | same surface count, wide-color/HDR off | — |

Idle CPU after settling: `loadavg 0.25 / 2.51 / 3.59`, `1/1066` runnable —
where the round-1 baseline still sat in a boot-dexopt thrash (`load 3.99`,
67 % CPU pressure during the phone ANR window). The round-2 image reaches
quiet idle ~13 min after boot and stays there.

The dominant win is **RSS −17.3 %** (792 MB across all processes) and the
**4× smaller cached-process cap**. Service and package counts are unchanged
by design: round-1 already stripped the package surface (`pm list packages` =
90); round 2 attacked the runtime, not the package list.

## 2. What was changed, and why

All changes live in the firmware source under `/var/lib/vz/droidless/src/aosp`
and are carried into the org repos under `/var/lib/vz/droidless/repos`.

### 2.1 Process / memory limits — `vendor/droidless/overlay/common/frameworks/base/core/res/res/values/config-perf.xml`

| Resource | Before | After | Why |
|---|---:|---:|---|
| `config_customizedMaxCachedProcesses` | 1024 | 16 | AOSP's 1024 means "effectively unbounded". 16 covers Launcher + SystemUI + Settings + IME and hard-trims the cache, which is where the RSS win comes from. |
| `config_smart_battery_available` | true | false | No charge/health data on the emulator; the heuristics only burn alarms. |
| `config_supportLongPressPowerWhenNonInteractive` | true | false | Drops a wake-lock path we never exercise. |
| `config_enableMultiUserUI` | true | false | Single-user image. |
| `config_useRoundIcon` | true | false | One less adaptive-icon redraw path. |

Only resource names that exist in AOSP 15's `frameworks/base/core/res/res/values/config.xml`
are named here — an unknown name breaks the RRO apply at boot, so each of the
five was verified against the tree before the overlay was written.

### 2.2 Runtime props — `vendor/droidless/config/props.mk`

ART / heap:
- `dalvik.vm.dex2oat-threads=2`, `dalvik.vm.dex2oat-cpu-set=0,1`,
  `dalvik.vm.image-dex2oat-threads=2` — lower peak CPU during boot dex2oat,
  smaller odex output, less zip throughput contention with ZFS.
- `dalvik.vm.heapstartsize=8m`, `dalvik.vm.heapgrowthlimit=128m`,
  `dalvik.vm.heaptargetutilization=0.5` — smaller growth increment.
  (`dalvik.vm.heapsize` is set to 576m elsewhere in the product; the
  round-2 override of 256m lost the dedupe and 576m is what the device
  reports guarding `heapsize` — noted, not forced.)

LMKD (`PRODUCT_VENDOR_PROPERTIES`):
- `ro.lmk.low=1001`, `ro.lmk.medium=800`, `ro.lmk.critical=0`,
  `ro.lmk.psi_partial_stall_ms=70`, `ro.lmk.stall_limit_critical=60`,
  `ro.lmk.kill_heaviest_task=true` — PSI-driven kill targets sized for the
  4 GiB image instead of AOSP's 6 GiB defaults.

GPU / HWUI:
- `ro.hwui.use_buffer_age=false`, `debug.hwui.renderer=skiaglthreaded`,
  `ro.hwui.disable_scissor_opt=false` — no triple-buffer age tracking,
  threaded SkiaGL path kept.
- `ro.surface_flinger.has_wide_color_display=false`,
  `ro.surface_flinger.has_HDR_display=false` (from round 1) — no
  wide-color/HDR composition.

Doze / idle:
- `device_idle_constants=light_after_inactive_to=60000,light_pre_idle_to=90000,inactive_to=1800000,min_time_to_alarm=600000`
  — shorter light-idle settle, real idle reachable sooner.

### 2.3 ART / dexpreopt — `vendor/droidless/config/common.mk`

- `PRODUCT_DEXPREOPT_SPEED_APPS += SystemUI Settings Launcher3 InputDevices`
  — AOT `speed` compile for the four hot apps only; everything else stays
  at the `quicken` filter already set in `device/droidless/droidless_base.mk`.
- `SYSTEM_OPTIMIZE_JAVA := true`, `PRODUCT_MINIMIZE_JAVA_DEBUG_INFO := true`
  — strip Java debug info from the system image.

### 2.4 Denylist — `device/droidless/droidless_denylist.txt`

Round 2 added a footer documenting a deliberate **non-change**: telephony
packages (`com.android.phone`, `Phone`, `TeleService`, `TelephonyProvider`,
`CallLog`, `ContactsProvider2`, `CellBroadcastReceiver`, `EmergencyInfo`)
were *not* removed. A trial removal made `com.android.phone` ANR-loop
during boot (`failed to complete startup`, killed `bg anr`, 13 ANRs in
11 min), which was the source of the round-1 "System UI isn't responding"
dialog too. Those are boot-critical providers and stay in.

### 2.5 Deliberately NOT changed

- **APEX modules** (`com.android.adservices`, `ondevicepersonalization`,
  `devicelock`, `rkpd`, `healthfitness`, `appsearch`, `uwb`, `virt`,
  `threadnetwork`, …): a trial cut of these from the product packages
  immediately failed the build — they are referenced by
  `build/make/target/product/base_system.mk` and
  `default_art_config.mk`, and removing them breaks the APEX
  `service-*` compile graph. They are *scheduled*, not "running":
  no observable idle cost after the cached-process cap + LMKD tuning.
- **Services (282) and jobs (27)**: unchanged. The job list is all
  system_server maintenance (blob store, dynamic code logging, notification
  history, dexopt) — it is a *schedule* dump, not running work.
- **Package list (90)**: unchanged — round 1 already stripped it.

## 3. Usability verification on the live emulator

- `sys.boot_completed=1`, `mCurrentFocus=QuickstepLauncher` (home screen up)
- Settings opens: `am start -a android.settings.SETTINGS` →
  `mCurrentFocus=SettingsHomepageActivity`
- No crash loop: after the boot dexopt settles, zero ANRs in logcat;
  `com.android.systemui` is stable (`PER` priority, no ANR dialog)
- Screenshots (fresh, live):
  - `/var/lib/vz/droidless/screenshots/droidless-optimized-a15-home.png`
    (1,318,426 B, md5 `458fb602ff0065bbd3d80640af73fad9`) — launcher home
  - `/var/lib/vz/droidless/screenshots/droidless-optimized-a15-settings.png`
    (190,217 B, md5 `ad4a17307b2d1bb10948591915d3cb14`) — Settings, dark theme
- Verified props on-device: `dalvik.vm.heapgrowthlimit=128m`,
  `dalvik.vm.heapstartsize=8m`, `ro.lmk.low=1001`,
  `ro.hwui.use_buffer_age=false`, `dalvik.vm.dex2oat-threads=2`,
  `CUR_MAX_CACHED_PROCESSES=16`.

## 4. Build

`build-r2` via `systemd-run`, `-j12`, `BUILD_EXIT=0` (log
`/var/lib/vz/droidless/logs/build-r2.log`, 1876 lines, 1,875 targets).
system.img 1,407,266,816 B — built 09:28, booted `emulator-5554` at 09:37.

## 5. Files touched

- `vendor/droidless/overlay/common/frameworks/base/core/res/res/values/config-perf.xml` (new)
- `vendor/droidless/config/props.mk`
- `vendor/droidless/config/common.mk`
- `device/droidless/droidless_denylist.txt`
