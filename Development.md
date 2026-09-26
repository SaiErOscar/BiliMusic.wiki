[⬅ Back to Home](Home) · [中文：开发指南](开发指南)

# Development Guide

## Requirements

- Node.js 20+ (CI uses Node 24)
- npm
- Git

## Quick Start

```bash
git clone https://github.com/SaiErOscar/BiliMusic.git
cd BiliMusic
npm install
npm run dev        # Vite + Electron development mode
```

## Common Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development with hot reload |
| `npm run build` | Build renderer + main (incl. preload copy) |
| `npm run electron:start` | Build then launch Electron |
| `npm run electron:build` | Produce installers via electron-builder |
| `npm run lint` / `lint:fix` | ESLint check / autofix |
| `npm run test` / `test:watch` | Vitest run / watch |
| `npm run build:ota` | Build OTA renderer patch |
| `npm run build:web` | Build web renderer bundle |
| `npm run cap:sync` | Build web and sync into the Android project |
| `npm run harmony:prepare` | Build and sync resources into the HarmonyOS project |
| `npm run harmony:build` | Sync resources and attempt an HAP build |

## Code Style

- TypeScript strict mode; ESM modules (`"type": "module"`)
- ESLint 9 flat config; keep `npm run lint` clean — CI enforces it
- Renderer code never touches Node APIs directly; everything goes through `window.electronAPI` (typed in `src/types/electron.d.ts`)
- New IPC channels must come with preload bridging and type definitions

## Testing

Unit tests (Vitest + jsdom) live in `tests/`:

- `lyrics.test.ts` — title cleaning and lyric matching
- `sync.test.ts` — favorites two-way sync and tombstone mechanism
- `autoColor.test.ts` / `lyricAutoColor.test.ts` — auto color algorithms
- `fonts.test.ts` — font enumeration and Chinese name decoding
- `semver.test.ts` — version comparison (OTA / update checks)

```bash
npm run test
npm run test:watch
```

## Debugging Tips

- Main-process logs print to the terminal; use DevTools (`Ctrl+Shift+I`) for the renderer
- The desktop lyric window is a separate window — open its DevTools via right-click on the window itself
- Changes under `electron/` require a restart (`npm run electron:start`); `src/` hot-reloads
- If "some code never seems to run", check for the ASI trap: a statement ending in `})` without a semicolon followed by a line starting with `[` is parsed as member access

## Contribution Workflow

1. Branch from `master`
2. Make sure `npm run lint && npm run test` pass
3. Open a PR (or push to your fork)
4. Commit messages follow the `feat:` / `fix:` / `chore:` prefix convention

> Maintained by [SaiErOscar](https://github.com/SaiErOscar), derived from [Hanversion](https://github.com/Hanversion)'s open-source project.

## Related

- [Build and Release](Build-and-Release) · [Versioning](Versioning) · [Architecture](Architecture)
