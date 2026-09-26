[⬅ Back to Home](Home) · [中文：技术架构](技术架构)

# Architecture

## Overview

```
┌──────────────────────────────────────────────┐
│                 React UI                      │
│   Pages · Components · Contexts · Hooks · Services │
└──────────────────────┬───────────────────────┘
                       │ window.electronAPI
┌──────────────────────▼───────────────────────┐
│           Electron Preload Bridge             │
│  Bili API · Lyrics API · Download · Window · Tray · Storage │
└──────────────────────┬───────────────────────┘
                       │ IPC
┌──────────────────────▼───────────────────────┐
│           Electron Main Process               │
│  Protocol · BrowserWindow · Tray · API Proxy · ffmpeg · OTA │
└──────────────────────┬───────────────────────┘
        ┌──────────────┴──────────────┐
┌───────▼────────┐          ┌─────────▼─────────┐
│ Desktop Builds │          │ HarmonyOS PC /     │
│ Win/mac/Linux  │          │ Android            │
└────────────────┘          └────────────────────┘
```

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19 + TypeScript 5 |
| Build tool | Vite 6 |
| Styling | Tailwind CSS 4 + CSS Variables |
| Animation | Framer Motion |
| Desktop runtime | Electron 36 (ESM) |
| Mobile | Capacitor 8 (Android) |
| HarmonyOS | Official Electron-on-HarmonyOS adapter |
| A/V merging | ffmpeg-static (cross-platform binary) |
| Testing | Vitest + jsdom |
| Linting | ESLint 9 flat config |
| Sync | WebDAV |
| Hot update | OTA asar renderer patch |

## Project Layout

```
BiliMusic
├─ electron/               Main process & preloads
│  ├─ main.ts              Entry point
│  ├─ preload.cjs          Secure renderer bridge
│  ├─ biliApi.ts           Bilibili API proxy + download + ffmpeg + login window
│  ├─ lyricsApi.ts         Lyrics API proxy
│  ├─ miniWindows.ts       Desktop lyric / mini windows
│  ├─ colorPicker.ts       Global color picker
│  ├─ autoColor.ts         Auto colors (cover extraction + screen sampling)
│  ├─ webdav.ts            WebDAV sync
│  ├─ otaUpdater.ts        OTA renderer patch
│  └─ *-preload.cjs        Tray / mini window / picker preloads
├─ src/
│  ├─ components/          Player, lyrics, queue, download, layout, login, favorites
│  ├─ contexts/            Player, auth, now-playing state
│  ├─ hooks/               Theme, settings, lyrics
│  ├─ pages/               Discover, search, recommend, playlists, favorites, settings, downloads
│  ├─ services/            Bilibili data, lyric matching, batch download store
│  ├─ styles/              Global styles, Apple Music-style system
│  └─ types/               Type definitions (incl. electron.d.ts IPC types)
├─ tests/                  Vitest unit tests
├─ scripts/                Build, OTA and HarmonyOS sync scripts
├─ platform/HarmonyOS/     HarmonyOS PC Electron project
└─ android/                Capacitor Android project
```

## Key Design Decisions

### IPC pattern

`ipcMain.handle` in main + `ipcRenderer.invoke` in renderer, exposed as `window.electronAPI` via contextBridge in `preload.cjs`. Types live in `src/types/electron.d.ts`. Tray, desktop-lyric mini window and the picker window each have their own preload to minimize the exposed surface.

### All Bilibili API traffic goes through main

Authenticated or risk-control-sensitive endpoints are proxied through `net.fetch` in the main process with login cookies. Responses pass through a shared `parseBiliResponse` that validates status code and content-type, so raw JSON parse errors never surface in the UI.

### ffmpeg bridging

Under ESM, `ffmpeg-static` is resolved with `createRequire(import.meta.url)`; after packaging the binary sits in `app.asar.unpacked`. Video downloads merge audio and video streams into MP4 via ffmpeg.

### Player state persistence

Main player state and progress share one localStorage key `bilimusic_player_state` (progress throttled to every 5 s), so the full context survives restarts.

### Background batch downloads

Batch tasks are lifted into a module-level store (`batchDownloadStore`); downloads continue after the dialog unmounts and progress can be restored at any time.

### Audio/video folder tagging

When the download target is an empty folder, a hidden marker `.bilimusic-video` / `.bilimusic-audio` records its purpose; later downloads route by that marker.

### Desktop lyric rendering

The lyric window is a separate BrowserWindow with inline HTML (no frontend build dependency), fed by the `mini:state` IPC channel. On Windows the font list is read from the registry (GBK decoding required).

## Related

- [Development](Development) · [Build and Release](Build-and-Release) · [Data and Persistence](Data-and-Persistence)
