# Crosshair Overlay — Android

Native Kotlin overlay app: draggable crosshair + performance HUD rendered via
`TYPE_APPLICATION_OVERLAY`, the same public API vendor overlays (ROG Armoury
Crate, Game Genie) use to draw on top of other apps.

## Build on GitHub (no local Android Studio needed)

A workflow at `.github/workflows/build.yml` builds both APKs on every push
and on manual trigger:

1. Create a new repo on GitHub (empty, no README/license/.gitignore from
   GitHub's side — this project already has those).
2. From this extracted folder:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. Open the repo's **Actions** tab on GitHub — the "Build APK" workflow runs
   automatically on the push. It installs JDK 17 and the Android SDK, then
   runs `assembleDebug` and `assembleRelease`.
4. When the run finishes (green check), open it and scroll to **Artifacts**:
   `CrosshairOverlay-debug-apk` and `CrosshairOverlay-release-unsigned-apk`.
   Download either zip, extract the `.apk` inside, transfer it to an Android
   device (or `adb install`), and allow "install unknown apps" for whichever
   app you used to transfer it.

The release APK is **unsigned** (no signing config is set in
`app/build.gradle.kts`) — Android will install an unsigned debug-style
release APK via `adb install` or sideloading, but it cannot be published to
the Play Store without signing it first. To sign it yourself: generate a
keystore with `keytool`, add a `signingConfigs` block referencing it, and
wire `release { signingConfig = signingConfigs.getByName("release") }` — ask
and I'll wire that in directly if you want to go that route.

To re-run the workflow without a new commit: **Actions → Build APK → Run
workflow** (enabled by the `workflow_dispatch` trigger already in the file).

## Build locally instead

1. Open the `CrosshairOverlay/` folder in Android Studio (Iguana or newer).
2. Let Gradle sync — it pulls `com.android.application` 8.5.2 and Kotlin
   1.9.24 from Google/Maven Central, no manual SDK config needed beyond a
   standard Android Studio install.
3. `Build > Make Project`, or from a terminal in the project root:
   ```
   ./gradlew assembleDebug
   ```
   Output APK: `app/build/outputs/apk/debug/app-debug.apk`.
4. Install on a device with `adb install app-debug.apk`, or run directly
   from Android Studio with a connected device (USB debugging on).

Minimum SDK 26 (Android 8.0) — `TYPE_APPLICATION_OVERLAY` requires 26+.

## First run

1. Launch the app, tap **Grant overlay permission** — this opens the system
   "Display over other apps" settings page for this app specifically; toggle
   it on and return.
2. Adjust shape/size/thickness/gap/opacity/color, tap **Start overlay**.
3. Open any other app or game — the crosshair and HUD stay on top.
4. The HUD window is draggable (touch and drag it); the crosshair window is
   click-through (`FLAG_NOT_TOUCHABLE`) so it never blocks game input.
5. **Stop overlay** or swipe away the persistent notification to tear down
   the foreground service cleanly.

## What the HUD actually measures, and why

Android's SDK does not expose GPU utilization, GPU clock, or CPU clock speed
to third-party apps without root — ROG Armoury Crate gets that data because
ASUS ships a signature-permission system service with vendor-level access
your app is never granted. This is a platform boundary, not a design choice
in this codebase. Here's what's real vs. approximated vs. omitted:

| Metric | Source | Reliability |
|---|---|---|
| Overlay FPS | `Choreographer` frame callback | Real, but measures *this app's own* overlay composition rate, not the underlying game's render rate — a second process's GPU frame timing isn't observable without root. Labeled "(overlay)" in the HUD so it's never confused with game FPS. |
| CPU % | `/proc/stat` aggregate line, delta between samples | Real on most AOSP-derived builds. Some OEM skins (Samsung One UI in particular) restrict this file via SELinux even without root — `SystemStats.readCpuSnapshot()` returns `null` on failure and the HUD prints `N/A (restricted)`, never a fabricated number. |
| CPU temp | `/sys/class/thermal/thermal_zone*/type` scanned for a cpu/soc/tsens-labeled zone | Real where exposed; many devices don't expose this path either. Null → `N/A`. |
| RAM (system + app) | `ActivityManager.MemoryInfo` + `Debug.getPss()` | Real, no restrictions. |
| Battery % / temp / voltage | `BatteryManager` via sticky `ACTION_BATTERY_CHANGED` intent | Real, no restrictions. |
| Network throughput | `TrafficStats.getTotalRxBytes/TxBytes()` delta over the sample interval | Real; this is cumulative device traffic since boot, not per-app, which is what `TrafficStats` exposes without the `PACKAGE_USAGE_STATS` special permission. |
| GPU % / GPU clock / CPU clock | — | **Not implemented.** Not available to a non-root, non-signature app on stock Android. See below if you need this. |

## If you need real GPU/CPU clock and utilization

That requires one of:
- **Root** (Magisk): read `/sys/class/kgsl/kgsl-3d0/gpubusy` (Adreno) or the
  equivalent vendor path for other GPU families, plus
  `/sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq` for per-core clock.
  I can write the root-aware variant of `SystemStats` if you confirm the
  target device's GPU vendor (Adreno/Mali/PowerVR path differs).
- **A native profiling tool already installed on the device** (e.g. a vendor
  diagnostic app) queried via its own exported content provider, if one
  exists for your specific device.

Neither is something this app does by default, since both depend on a
specific device/root setup rather than being portable Android SDK calls.

## Permissions declared

- `SYSTEM_ALERT_WINDOW` — draw the overlay windows.
- `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_SPECIAL_USE` — keep the overlay
  alive while the app is backgrounded; Android 14+ requires foreground
  services to declare a type, `specialUse` is the correct one for an overlay
  HUD (no existing typed category — camera/location/etc. — fits this).
- `POST_NOTIFICATIONS` — required on Android 13+ to show the persistent
  foreground-service notification.
- `ACCESS_NETWORK_STATE` — read network throughput counters.

No camera, microphone, contacts, storage, or location permissions are
requested; none are needed for anything this app does.
