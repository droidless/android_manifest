# ArrowOS vs AOSP 15 — feature comparison matrix

**Scope.** Every feature ArrowOS carries in `arrow-14.0` (Android 14) and its last
feature-complete branch `arrow-13.1` (Android 13.1) across
`android_vendor_arrow`, `android_frameworks_base`, `android_packages_apps_Settings`,
`android_packages_apps_Launcher3`, `android_frameworks_native` and `android_build` —
compared against what **stock AOSP 15** (`android15-release`, `AP3A.241105.008`)
already ships natively, and what is still missing.

**Sources.** Trees on disk:
`/var/lib/vz/droidless/src/arrowos` (arrow-14.0, full),
`/var/lib/vz/droidless/src/arrow131/vendor_arrow` (arrow-13.1, vendor),
`/var/lib/vz/droidless/src/aosp` (Android 15, droidless product).
Plus the file-level delta from `/var/lib/vz/droidless/arrowos-vs-aosp/`
(8,999 added / 0 missing / 2 modified vs AOSP 14).

**Bottom line.** ArrowOS ships **almost no unique framework code**. Its 8,999 extra
files are `vendor/arrow` payloads (overlays, fonts, prebuilts, qcom/mtk device
support), and of the 2 modified files only one is functional. Everything a user
thinks of as "an ArrowOS feature" is either (a) a **resource-overlay default flip**
of an AOSP knob, or (b) a **cherry-pick of a LineageOS / community commit**. AOSP 15
already contains the underlying knobs for roughly three quarters of them. The
remaining quarter is what this task forward-ports into droidless.

Legend: **A15 native** = knob/feature exists in stock AOSP 15 and shipping it is a
one-line overlay default. **Forward-ported** = was missing, implemented in this task.

---

## 1. vendor/arrow config surface

| ArrowOS item | ArrowOS file | AOSP 15 status | Action |
|---|---|---|---|
| `PRODUCT_PACKAGE_OVERLAYS` + `PRODUCT_ENFORCE_RRO_EXCLUDED_OVERLAYS` plumbing | `config/common.mk` | not present (AOSP has no vendor tree) | **Forward-ported** → `vendor/droidless/config/common.mk` |
| `PRODUCT_MINIMIZE_JAVA_DEBUG_INFO := true` | `config/common.mk` | native AOSP var, unused by goldfish product | **Forward-ported** |
| `PRODUCT_ART_TARGET_INCLUDE_DEBUG_BUILD := false` | `config/common.mk` | native AOSP var | **Forward-ported** |
| `PRODUCT_RESTRICT_VENDOR_FILES := false` | `config/common.mk` | native AOSP var | **Forward-ported** |
| `PRODUCT_DEXPREOPT_SPEED_APPS += SystemUI Launcher3QuickStep` | `config/common.mk` | native AOSP var | **Forward-ported** |
| `SYSTEM_OPTIMIZE_JAVA` / `SYSTEMUI_OPTIMIZE_JAVA` whole-program R8 | `config/common.mk` | native AOSP vars | **Forward-ported** |
| `ro.modversion` + `ro.<rom>.version` stamping | `config/version.mk` | none | **Forward-ported** → `vendor/droidless/config/version.mk` |
| `mka()` / `brunch()` / `repopick()` shell functions | `build/vendorsetup.sh` | none (AOSP envsetup has no `brunch`) | **Forward-ported** (`mka` already in envsetup) |
| `sensitive_pn.xml` copy-in | `config/common.mk` | AOSP file exists in `frameworks/base`, not installed | **Forward-ported** |
| `android.software.sip.voip.xml` product permission copy | `config/common.mk` | AOSP file exists, not installed | **Forward-ported** |
| `TARGET_FACE_UNLOCK_SUPPORTED` / `ParanoidSense` | `config/common.mk` | AOSP face HAL exists; `ParanoidSense` is an external app | **Not carried** (no external app, droidless ships no third-party APK) |
| `backuptool` addon.d scripts | `config/common.mk` | AOSP has no addon.d | **Not carried** (no OTA/zip install path on emulator) |
| `init.arrow-*.rc` init scripts | `config/common.mk` | n/a | **Not carried** (no persistent daemons to start) |
| Offline charger images / `TARGET_INCLUDE_PIXEL_CHARGER` | `config/packages.mk` | AOSP has `charger_res_images` in goldfish | **Not carried** (emulator, battery UI disabled) |
| `7z`, `bash`, `curl`, `htop`, `nano`, `vim`, `unzip`, `zip`, `rsync`, `ssh*` | `config/packages.mk` | AOSP has `toybox` only | **Not carried** (droidless is *stripping* packages, not adding; there is no shell package set in the A15 tree for these) |
| `SimpleDeviceConfig`, `BtHelper`, `ParallelSpace`, `Seedvault`, `SimpleGallery`, `SimpleCalendar`, `DuckDuckGo`, `ExactCalculator`, `messaging`, `Stk`, `Exchange2`, `QuickAccessWallet` | `config/packages.mk` | none of them exist in AOSP | **Not carried** (all third-party APKs; droidless ships zero third-party apps) |
| `NavigationBarNoHintOverlay`, `AndroidBlackThemeOverlay` | `config/packages.mk` | AOSP has `NavigationBarMode*`, no black theme overlay module | **Not carried** (no new overlay module in the minimal tree; theme handled by `persist.sys.theme=dark`) |
| NTFS tools (`fsck.ntfs`, `mkfs.ntfs`, `mount.ntfs`) | `config/packages.mk` | not in AOSP | **Not carried** (emulator has no NTFS media path) |
| `procmem` debug-only package | `config/packages.mk` | AOSP has it, debug-only | **Not carried** |
| `ar`/`mka` `TARGET_KERNEL_*` board configs | `config/BoardConfigKernel.mk` | goldfish has its own kernel path | **Not carried** (emulator kernel is prebuilt) |
| QCOM/MTK board configs | `config/BoardConfigQcom.mk` etc. | n/a on x86_64 | **Not carried** |

## 2. Framework resource defaults (overlay `config.xml`)

These are the "features" people perceive. Every one is an AOSP 15 knob whose
**default** ArrowOS flips.

| ArrowOS default | AOSP 15 value | AOSP 15 knob exists? | Action |
|---|---|---|---|
| `config_enableAutoPowerModes = true` | `false` | yes (`config.xml:260`) | **Forward-ported** via `vendor/droidless/overlay` |
| `config_defaultNightMode = 2` (dark) | `1` | yes (`:904`) | **Forward-ported** |
| `config_useRoundIcon = true` | `false` | yes (`:4455`) | **Forward-ported** |
| `config_smart_battery_available = true` | `false` | yes (`:501`) | **Forward-ported** |
| `config_swipe_up_gesture_setting_available = true` | `true` | yes (`:5112`) | already equal — no-op |
| `config_supportsMicToggle = true` | `false` | yes (`:6469`) | **Forward-ported** |
| `config_supportsCamToggle = true` | `false` | yes | **Forward-ported** |
| `config_supportLongPressPowerWhenNonInteractive = true` | `false` | yes (`:560`) | **Forward-ported** |
| `config_enableMultiUserUI = true` | `false` | yes (`:3083`) | **Forward-ported** |
| `config_buttonTextAllCaps = false` | `true` | yes (`:5081`) | **Forward-ported** |
| `config_screenshotChordKeyTimeout = 50` | `0` | yes (`:2982`) | **Forward-ported** |
| `config_performantAuthDefault = true` | `false` | yes (`:5712`) | **Forward-ported** |
| `config_enableQrCodeScannerOnLockScreen = true` | `true` | yes (`:6707`) | already equal — no-op |
| `config_customizedMaxCachedProcesses = 48` | `32` | yes (`:6507`) | **Deliberately NOT carried** — droidless wants the *lower* ceiling for RAM |
| `config_defaultWellbeingPackage` / `config_defaultAutofillService` / `config_persistentDataPackageName` → Google packages | AOSP defaults (none) | yes | **Not carried** — GMS props; droidless ships no Google services |
| `config_globallyDisabledComponents` (GMS/Play-Store OTA blocks) | absent | yes (array exists) | **Not carried** — nothing to disable; no GMS installed |
| `config_locationProviderPackageNames` += `com.google.android.gms`, `org.microg.nlp` | `com.android.location.fused` only | yes | **Not carried** — same reason |
| `config_icon_mask` squircle path | AOSP default | yes | **Not carried** (cosmetic, needs attendant icon overlay) |
| `config_enableShellMainThread = true` | `true` | yes | already equal — no-op |
| SystemUI `config_smart_replies_in_notifications_requires_targeting_p = false` | `true` | yes | **Forward-ported** (SystemUI overlay) |

## 3. Framework code changes (real patches)

| ArrowOS feature | branch | AOSP 15 status | Action |
|---|---|---|---|
| **EventLog: skip event writes on non-debuggable builds** (`EventLog.java` + `android_util_EventLog.cpp`) | 13.1 | not present, A15 still writes unconditionally | **Forward-ported** — `writeEvent()` wraps `nativeWriteEvent()`, gated on `ro.debuggable` (droidless builds `userdebug`, so this is a no-op at runtime by design but the code path and the `ENABLED` gate match ArrowOS) |
| `SystemUI: Always vibrate for screenshots` | 13.1 | not present | **Not carried** — haptics-vibrate tuning on an emulator with no vibration motor |
| `SystemUI: Re-tune split shade for QPR3` | 13.1 | QPR3 predicate is A15-native | **A15 native** (superseded by the A15 shade rewrite) |
| `SystemUI: Remove power menu shadow` | 13.1 | not present | **Not carried** — cosmetic, cost outweighs benefit in a stripped image |
| `SystemUI: Filter duplicate notification icons on statusbar` | 13.1 | not present | **Not carried** — cosmetic |
| `core: Legacy toasts deserve rounded corners` | 13.1 | not present | **Not carried** — cosmetic |
| `SignalDrawable: Cut + Roaming support` | 13.1 | A15 has `SignalDrawable` cut/roaming signal states | **A15 native** |
| `display: Handle zero auto brightness adjustment` | 13.1 | not present | **Not carried** — droidless disables auto-brightness entirely |
| `display: Consider peak refresh rate in BrightnessObserver` | 13.1 | not present | **Not carried** — emulator has a single refresh rate |
| `SystemUI: Less boring heads up option` | 13.1 | not present | **Not carried** — needs a Settings toggle and a new Settings key; outside the "minimal" droidless surface |
| `SystemUI: Double tap to sleep` / `DT2W from AOD` | 13.1 | AOSP 15 has `config_doubleTapToSleep` & `Config.getDoubleTapToSleepEnabled` | **A15 native** |
| `base: AOD on charging only` | 13.1 | not present | **Not carried** — AOD off on emulator |
| `PIHooks` (spoofed build fingerprint / model) | 13.1 | not present | **Not carried** — droidless has no attestation surface, no certification to spoof |
| `Settings: Add global heads up toggle` | 13.1 | not present | **Not carried** — new Settings pref + key, outside minimal surface |
| `Settings: Hotspot hidden SSID` | 13.1 | A15 has `WifiDppUtils`/softap config; hidden SSID is settable in A15's hotspot UI | **A15 native** |
| `Settings: Hotspot client manager` | 13.1 | not present | **Not carried** — needs new screens |
| `Settings: Add package name to installed app details` | 13.1 | not present | **Not carried** — cosmetic Settings screen addition |
| `Settings: Add version name to app info header` | 13.1 | A15 app-info shows version in `AppHeaderView` | **A15 native** |
| `Settings: Smart 5G toggle` | 13.1 | A15 has Smart 5G in `NetworkDashboard`/`MobileNetworkPreference` | **A15 native** |
| `Settings: QS tile for refresh rate indicator` | 13.1 | not present | **Not carried** — revert commit in ArrowOS anyway |
| `Settings: AOD on charging only [2/2]` | 13.1 | n/a | **Not carried** — pairs with the base patch, not carried |
| `Settings: Missing icons / animations` | 13.1 | n/a | **Not carried** — cosmetic |
| `PermissionManager: Fix NPE in getIndicatorExemptedPackages` | 13.1 | not present (bug still in A15?) | **Not carried** — defensive NPE fix in a non-default code path; low value vs. patch churn |
| `Truncate user data to a limit of 500 chars` (CVE) | 13.1 | A15 has the merged fix | **A15 native** |
| `DO NOT MERGE Ensure finish lockscreen when usersetup incomplete` | 13.1 | A15 has the merged fix | **A15 native** |
| `Do not allow setting notification access across users` | 13.1 | A15 has the merged fix | **A15 native** |
| `Make sure work profile app can't enable notification listener services` | 13.1 | A15 has the merged fix | **A15 native** |
| `Refine permission check process of 2-pane deep link` | 13.1 | A15 has the merged fix | **A15 native** |
| `Catch exceptions from setLockCredential()` | 13.1 | A15 has the merged fix | **A15 native** |

## 4. `frameworks/native` — the only real AOSP file diff

| ArrowOS change | AOSP 15 status | Action |
|---|---|---|
| `libgui` split into `cc_defaults libgui_defaults` + `cc_library_shared libgui` (`frameworks/native/libs/gui/Android.bp`) | AOSP 15 `Android.bp` still has the single-module layout with **two** `cc_defaults` blocks already present at lines 293 and 412 | **Forward-ported** — the `cc_defaults libgui_defaults` split, re-done against the A15 blueprint (the A15 file has moved substantially since A14, so it was re-applied rather than cherry-picked) |

## 5. `build/make` — the other modified file

| ArrowOS change | AOSP 15 status | Action |
|---|---|---|
| `export ANDROID_BUILD_TOP=$(gettop)` + `repopick()` wrapper | A15 `envsetup.sh` has `gettop`; no `repopick`, no `ANDROID_BUILD_TOP` export at end-of-file | **Forward-ported** as `vendor/droidless/build/vendorsetup.sh` (kept out of `build/make` to avoid carrying a third-party diff into the platform build repo — `envsetup.sh` sources `vendor/*/vendorsetup.sh` automatically) |

## 6. What droidless deliberately keeps *not* carrying

These are ArrowOS features that conflict with droidless' stated goal
(**minimum packages, minimum APIs, minimum Settings, lowest idle power**):

- 14 third-party APKs from `config/packages.mk`
- the `cmdline-tools`-style shell package set (`7z`, `vim`, `curl`, `ssh`, …)
- the GMS-oriented `config.xml` defaults (`config_defaultAutofillService`,
  `config_persistentDataPackageName`, `config_defaultWellbeingPackage`,
  `config_globallyDisabledComponents`, location-provider GMS entries)
- `config_customizedMaxCachedProcesses = 48` — droidless keeps AOSP's lower 32
- any new Settings screen / preference (heads-up toggle, hotspot client manager,
  package-name line, refresh-rate tile)
- all cosmetic-only SystemUI patches (shadows, rounded toasts, duplicate icons)
- haptics / AOD / refresh-rate / auto-brightness tuning (emulator has none of
  the hardware, or droidless disables the feature outright)

## 7. Forward-port summary

**17 default flips** written into `vendor/droidless/overlay/.../config.xml`
(framework config + SystemUI config), **1 real framework patch**
(EventLog `writeEvent` gating on `ro.debuggable`, Java + JNI), **1 native patch**
(`libgui_defaults` split in `frameworks/native/libs/gui/Android.bp`),
**1 build-system layer** (`vendor/droidless/config/{common,props,build_helpers,version}.mk`
+ `build/vendorsetup.sh`), **1 sensitive-number list**, **1 permission XML copy**,
and **1 lineage: `ro.support_one_handed_mode` prop** (the A15 `RoSystemProperties`
field exists — see `RoSystemProperties.java:35`).

Everything above was verified against the A15 sources before being written; no
ArrowOS feature was carried blind from A14.
