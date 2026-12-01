<div align="center">
<h1>ZhangSystemHook</h1>
<p>A native libxposed API 102 system-enhancement module: accessibility anti-detection, audio-route correction, screenshot-detection blocking, and device-policy adjustments.</p>
<img src="https://img.shields.io/badge/platform-LSPosed%20libxposed%20102-orange" alt="LSPosed"><img src="https://img.shields.io/badge/Android-8.1%2B-3DDC84" alt="Android"><img src="https://img.shields.io/badge/minSdk-27-blue" alt="minSdk"><img src="https://img.shields.io/badge/Kotlin-JVM%2017-7F52FF" alt="Kotlin"><img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License">
</div>

<p align="center">
🇨🇳 <a href="./README.md">简体中文</a> | 🇺🇸 <a href="./README.en.md">English</a>
</p>

## Table of Contents

- [Introduction](#introduction)
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Usage](#usage)
- [How It Works](#how-it-works)
- [API Reference](#api-reference)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Introduction

ZhangSystemHook is a **pure native libxposed API 102** system module. It installs hooks inside `system_server`, the Settings Provider, the ColorOS launcher, and explicitly scoped target apps, providing five independent capability groups:

1. **Accessibility anti-detection** — hides accessibility services, enabled state, and related events from chosen apps.
2. **Audio route correction** — stops third-party apps from forcing the system into call mode and fixes speaker / Bluetooth / earpiece and call-volume behavior.
3. **Screenshot detection blocking** — blocks the Android 14+ official capture callback, with an optional enhanced mode that filters media queries.
4. **Device policy and launcher** — relaxes device-owner preconditions and adjusts ColorOS recent-task app-lock rules.
5. **Unified settings UI** — iOS-style groups, dark mode, app search, config import/export, and self-tests.

YukiHookAPI, the legacy `XposedBridge` API, the KSP entry, and the cross-process data channel have all been removed; configuration uses libxposed Remote Preferences.

> [!WARNING]
> The module injects into `system_server` and changes system-service return values. A wrong allowlist can break target apps, disable accessibility, or destabilize the system. Use it only on devices you own and can recover, and keep a way to disable the module from Recovery.

## Features

| Group | Capability |
|---|---|
| Accessibility | Service registration, service lists, Settings/Provider, app queries, listeners; user allowlist, system block/allow lists, system-component protection |
| High-performance mode | Skips node/event hooks by default; disabling installs extended hooks on demand, re-enabling makes them pass through |
| Audio | Call-mode fallback, communication-device routing, speaker, Bluetooth compatibility, media vs call/SCO volume sync, earpiece state |
| Screenshot | Android 14+ `onScreenCaptured` blocking; enhanced mode filters media queries and screenshot-keyword URI observers |
| Device policy | `hasAccountsOnAnyUser`, device-owner preconditions |
| ColorOS launcher | Recent-task app-lock count, default lock, validity checks |
| Settings | Grouped UI, dark mode, master switch, framework status, app categories/search, launcher icon toggle, import/export, self-tests |

## Requirements

| Item | Value |
|---|---|
| `minSdk` | 27 (Android 8.1) |
| `targetSdk` | 35 |
| `compileSdk` | 37 |
| JVM Target | 17 |
| Build chain | AGP 9.3.0, Gradle 9.5.0, AGP-bundled Kotlin |
| libxposed API / service | 102.0.0 |
| Module metadata | `minApiVersion=102`, `targetApiVersion=102`, `staticScope=false`, `exceptionMode=protective` |
| Recommended scope | `system`, `com.android.providers.settings`, `com.android.launcher` |
| Version | from `version.properties`; current `VERSION_CODE=21` → `1.2.1` |

> [!WARNING]
> A framework supporting **libxposed API 102** is mandatory. Old LSPosed builds limited to API 93 cannot load this module. In API 102 the system framework id is `system`, not the legacy `android`.

## Installation

<details>
<summary>Expand: install, scope, reboot</summary>

1. Install the APK (`io.github.fairyxh.ZhangSystemHook`).
2. Enable the module in LSPosed or another API 102 framework.
3. Confirm the recommended scope:
   - **System Framework** (`system`) — accessibility core, audio, DPM, capture callback;
   - **Settings Provider** (`com.android.providers.settings`) — Settings Provider paths;
   - **ColorOS launcher** (`com.android.launcher`) — recent-task app-lock features.
4. **Reboot the system** to load the new core hooks.
5. Open the module settings and configure lists and toggles.
6. In-app extended features (extended accessibility queries, enhanced screenshot) require adding the target app to the **framework scope** and restarting it.

</details>

> [!WARNING]
> A system reboot is required after install or upgrade to load new system-side hooks; restarting a target app only refreshes in-app hooks. Distribution channel: Xposed-Modules-Repo (`io.github.fairyxh.ZhangSystemHook`).

## Quick Start

```powershell
# Build + unit tests
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:assembleRelease --console=plain --no-daemon > build.log 2>&1
Get-Content build.log -Tail 80

# Artifacts
app/build/outputs/apk/debug/app-debug.apk
app/build/outputs/apk/release/app-release-unsigned.apk
```

If a sync client watches the project directory, move outputs and caches elsewhere:

```powershell
.\gradlew.bat :app:assembleDebug --console=plain --no-daemon `
  --project-cache-dir D:/BuildCache/ZhangSystemHook `
  -PbuildOutputRoot=D:/BuildOutput/ZhangSystemHook > build.log 2>&1
Get-Content build.log -Tail 80
```

## Usage

### Allowlist semantics (important)

| Caller | Default mode | System-allowlist mode |
|---|---|---|
| Ordinary user app | checked = allow, unchecked = block | same |
| System / updated-system app | checked = block, unchecked = allow | checked = allow, unchecked = block |
| `android.` system component | follows the system blocklist | protected/pass when `block_system=false` |
| The module itself | blocked on the system side (self-test) | blocked on the system side |

- Shared-UID apps pass only when **all** their packages are in the allowed set.
- Enhanced screenshot reuses the same list as its target set, but it is a different purpose from the accessibility list.
- With the master switch or accessibility switch off, everything passes.

### High-performance mode

- On by default: installs only system-service and Settings-path core hooks, skipping node/event hooks.
- Off: installs extended hooks on demand — `ContentResolver.query`, `queryIntentServices`, `getPackageInfo`, `registerReceiver`, `AccessibilityNodeInfo`, `AccessibilityEvent`, and more.
- Re-enabling makes extended hooks pass through quickly; fully removing installed node hooks requires restarting the target app.

### Audio correction

- Third-party `IN_CALL` / `IN_COMMUNICATION` / `CALL_SCREENING` requests become `MODE_NORMAL`;
- Earpiece routing for communication devices is replaced with the speaker;
- App reads/writes of `VOICE_CALL` / SCO volume map to the media stream;
- Earpiece connection state is reported unavailable.

Real calls, Bluetooth, and OEM routes still need device regression. Media 0 maps to the call stream's minimum index 1, so communication audio is not guaranteed to be fully silent.

### Screenshot blocking

- **Official callback**: blocks `ActivityRecord.onScreenCaptured` / `reportScreenCaptured` on Android 14+, enabled by default;
- **Enhanced mode**: off by default; wraps media-query cursors for scoped target apps, filtering rows containing `screenshot`, `截屏`, `截图`, `pictures/screenshots`, or `dcim/screenshots`;
- Does not modify the media database, does not stop screenshots from being taken or saved, and does not clear `FLAG_SECURE`.

### Migration and import/export

- First launch migrates known keys from the module's own legacy preferences;
- With no framework connection, edits are stored locally and synced later;
- Import accepts the legacy `_block_apps`-only XML; new exports include feature switches too.

## How It Works

### Module layout (experimental diagram)

```mermaid
graph TD
    A[HookEntry onModuleLoaded] --> B[bind remote prefs]
    A --> C[onSystemServerStarting]
    A --> D[onPackageReady]
    C --> C1[AccessibilityHooker]
    C --> C2[AudioCommunicationModeHooker]
    C --> C3[ScreenCaptureDetectionHooker]
    C --> C4[DevicePolicyHooker]
    D --> D1[in-app accessibility path]
    D --> D2[enhanced screenshot]
    D --> D3[ColorOS launcher hooks]
```

### Injection

- Entry: `io.github.fairyxh.ZhangSystemHook.hook.HookEntry`, extending the no-arg `XposedModule`.
- Declaration: `META-INF/xposed/java_init.list`.
- Scope: `META-INF/xposed/scope.list` = `system`, `com.android.launcher`, `com.android.providers.settings`.
- `staticScope=false`: the settings page can request dynamic scope for the core and listed apps; the framework decides.

### Unified return contract

`HookRuntime` maps callbacks onto `hook(method).intercept(chain)`:

| Operation | Behavior |
|---|---|
| before rewrites `args` | `chain.proceed(newArgs)`, original return preserved |
| before sets `result` (including null) | skips the original; after can still process |
| after sets `result` | original ran; only the return value is replaced |
| before callback throws | pass through with original args |
| after callback throws | keep original return, no re-execution |
| original throws | propagate, never retry |
| master switch off | plain `chain.proceed()` |

Method tables are cached per Class; duplicate installs of the same callback class are deduplicated, preventing re-hooking on config refresh and contention over `ContentResolver.query` between accessibility and enhanced screenshot.

### Permission and identity resolution

- System and Settings Provider paths resolve the caller from the **Binder UID**;
- Access is allowed when the system is not booted, the user is locked, identity is unknown, or the UID is a system base UID;
- Boot-state checks run every 5 s; UID classification is cached for 60 s with a cap of about 512 entries;
- In-app paths use the captured `Application Context` and process package name;
- The module APK does **not** inject itself; accessibility self-tests go through the system-service path.

### Key hook points

| Group | Hook points |
|---|---|
| Accessibility | `AccessibilityManagerService.addClient`, service-list methods, `ContentProvider.Transport.call`, `Settings.Secure.get*/get*ForUser`, in-app `AccessibilityManager` |
| Audio | `AudioService.setMode`, `setOriginalMode`, `onUpdateAudioMode`, `setModeInt`, `AudioSystem.setPhoneState`, `setCommunicationDevice*`, `setSpeakerphoneOn`, `adjust*Volume*`, `getStreamVolume`, `setStreamVolume*`, `setDeviceConnectionState*`, `getDevicesForAttributes` |
| Screenshot | `ActivityRecord.onScreenCaptured` / `reportScreenCaptured`, `ContentResolver.registerContentObserver`, `ContentResolver.query` |
| DPM | `DevicePolicyManagerService.hasAccountsOnAnyUser`, `enforceCanSetDeviceOwnerLocked`, `checkDeviceOwnerProvisioningPreConditionLocked` |
| Launcher | `AppLockModel.isExceededLockLimit`, `AppLockInfo.isAllowDefaultLock` / `isUseless` |

Exact signatures and return types are in [`docs/HOOKS_AND_FEATURES.md`](docs/HOOKS_AND_FEATURES.md).

### Audio logging and performance

43 audio info/debug logs use lazy expressions with rate limiting; methods, fields, and reflection candidates are cached; delayed corrections re-check the switch, owner, and actual mode before acting.

## API Reference

The module exports **no** Service, ContentProvider, or broadcast action. The only externally visible contract is the preference keys and the XML import/export format.

### Preference keys

| Key | Type | Default | Purpose |
|---|---|---|---|
| `_enable_module` | boolean | — | Master switch |
| `accessibility_hook_enable` | boolean | — | Accessibility hook switch |
| `high_performance_mode` | boolean | true | High-performance mode (skip node/event hooks) |
| `allow_client_method` | boolean | — | Always allow `addClient` |
| `system_app_whitelist` | boolean | — | Switch system apps to allowlist semantics |
| `block_system` | boolean | — | Whether to block `android.` system components |
| `_block_apps` | string set | — | User-app list |
| `show_notice` | boolean | — | Diagnostic/rate-limit toasts |
| `MothodMonitor_SW` | boolean | false | Method monitor (key spelling is the project's original) |
| `enable_android14_screenshot_blocker` | boolean | true | Android 14+ capture callback blocking |
| `enable_enhanced_screenshot_blocker` | boolean | false | Enhanced screenshot filtering |
| `block_third_party_communication_mode` | boolean | false | Block third-party call mode |
| `dpm_enabled` | boolean | true | Device-policy adjustments |
| `launcher_enabled` | boolean | true | ColorOS launcher adjustments |
| `extended_filter_enabled` | boolean | false | Advanced broadcast/reflection filtering |

## Configuration

- **Storage**: local preference mirror + libxposed Remote Preferences; offline edits record pending keys and sync on connect.
- **Priority**: an existing remote config wins over an unmodified legacy mirror.
- **Hot path**: the `target` side uses read-only remote prefs + a strong change listener + an in-memory snapshot; no polling and no list rebuilds.
- **Import/export**: XML serialized with `XmlSerializer`; accepts legacy `_block_apps`-only files.

> [!WARNING]
> Launcher-icon hiding only toggles the `.Home` activity-alias; settings remain reachable from the framework manager. Never disable the main Activity to hide the icon.

## Project Structure

```text
ZhangSystemHook/
├── app/src/main/
│   ├── java/io/github/fairyxh/ZhangSystemHook/
│   │   ├── core/          # HookRuntime, policy, reflection cache, volume mapping
│   │   ├── hook/          # HookEntry and per-feature hookers
│   │   ├── data/          # snapshot, remote prefs, migration, XML
│   │   ├── application/   # native Application, startup checks, rate-limited notices
│   │   ├── ui/            # iOS-style UI and app list
│   │   └── utils/tool/    # libxposed service connection and dynamic scope
│   ├── res/               # UI resources (build filters .baiduyun.*)
│   └── resources/META-INF/xposed/
│       ├── java_init.list
│       ├── module.prop
│       └── scope.list
├── app/src/test/          # allowlist, volume, snapshot, interception tests
├── docs/                  # hook notes, migration record, screenshots, release notes
├── version.properties     # VERSION_CODE=21
└── build.gradle.kts
```

## FAQ

**Q: The framework does not list or cannot enable the module.**
Confirm the framework supports libxposed API 102. Old LSPosed (API 93) cannot load it.

**Q: No "System Framework" entry in scope.**
API 102 uses `system`; some managers label it System Framework. Do not substitute `android`.

**Q: Accessibility blocking does not affect one app.**
Check whether it is in the allowed set, shares a UID with other packages, or needs framework scope. The module passes through while the system is booting or the user is locked.

**Q: Nothing changed after disabling high-performance mode.**
Extended hooks are installed when high-performance mode is turned off; re-enabling makes them pass through. Fully removing node hooks requires restarting the target app.

**Q: Screenshot blocking does not work.**
The official callback needs Android 14+ and loaded system-side hooks (reboot). Enhanced mode additionally needs the target app in scope, and only filters media-query results — it never prevents the capture itself.

**Q: Audio changes affect a real call.**
Audio paths use UID and mode checks, but real calls, Bluetooth, and OEM routes may differ. Validate on a test device and disable `block_third_party_communication_mode` if needed.

**Q: The build passes but the device shows no effect.**
A successful build is not ROM adaptation. Real effect depends on install signature, call hits, and device behavior; the acceptance boundary is in [`docs/API102_MIGRATION.md`](docs/API102_MIGRATION.md).

## Contributing

- Hook-point changes must update `docs/HOOKS_AND_FEATURES.md`.
- New features need independent switches and must not change existing behavior by default.
- Allowlist and volume-mapping changes need unit tests under `app/src/test/`.
- Never commit `build.log`, APK artifacts, or signing files.

## License

GPL-3.0 (see `LICENSE`).

> This project modifies system-service behavior and may conflict with vendor ROM internals. Use it only on devices you own and in authorized scenarios.
