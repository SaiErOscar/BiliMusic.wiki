[⬅ Back to Home](Home) · [中文：多端适配](多端适配)

# Multi-Platform

The Electron desktop app is the core; the same renderer extends in three directions: HarmonyOS PC, Android and Web.

## HarmonyOS PC

The project lives in `platform/HarmonyOS`, built on Huawei's official Electron-on-HarmonyOS adapter, reusing the Electron main process and renderer.

### Build

```bash
npm run harmony:prepare  # build renderer + main, sync resources
npm run harmony:build    # sync resources and attempt CLI HAP build
```

**Resource sync**: `harmony:prepare` copies the renderer `dist/` into `web_engine/src/main/resources/rawfile` and the main process `dist-electron/` into `resfile`; `libadapter.so` loads them at runtime.

**Caveats**:

- hvigor requires a pure-ASCII project path
- CLI hvigor and the DevEco 6.1 SDK differ in metadata format (`sdk-pkg.json` vs `uni-package.json`). If the CLI cannot detect the SDK, open `platform/HarmonyOS` in DevEco Studio and build there (the IDE's hvigor-support matches the SDK)

### Feature differences vs desktop

| Capability | Desktop | HarmonyOS |
| --- | --- | --- |
| In-app update | ✅ electron-updater + OTA | ❌ version display only; updates via HAP distribution |
| Tray | ✅ full tray menu | status-bar icon only, no right-click popup |
| Global color picker | ✅ (Windows first) | coming in later versions |

## Android

Built on Capacitor 8, reusing the web renderer:

```bash
npm run cap:sync   # build the web bundle and sync into android/
```

- Unified network layer and cookie bridging; playback uses Referer anti-hotlink headers
- Open the `android/` project in Android Studio to build the APK

## Web Build

```bash
npm run build:web  # browser-runnable renderer output
```

The web bundle feeds both Capacitor and `harmony:prepare`, keeping one UI artifact across platforms.

## Platform-Agnostic Core (roadmap)

The v1.4 plan decouples business logic from `electronAPI` into a platform-agnostic layer, so desktop / mobile / HarmonyOS share one core with thin per-platform adapters.

## Related

- [Architecture](Architecture) · [Build and Release](Build-and-Release)
