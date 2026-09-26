[⬅ Back to Home](Home) · [中文：故障排查](故障排查)

# Troubleshooting

## Installation & Upgrade

### Windows installer upgrade fails

**Symptom**: errors during upgrade, or leftover files from the old version.

**Common causes**: stale registry keys from the previous install (GUID conflict), the old process still holding files, or overly long build output paths aborting NSIS.

**Fix**:
1. Make sure BiliMusic has fully quit (check Task Manager for `BiliMusic.exe`)
2. Uninstall the old version, then install the new one
3. If it keeps failing, try a shallower install path (Windows MAX_PATH limit)

### Androws / old HarmonyOS runtime conflict

If the HarmonyOS build fails to install, check the device for an old Androws runtime and remove it first.

## Playback

### Audio 403 / won't play

Bilibili audio links are time-limited and Referer-checked. The app caches URLs and retries on 403. If failures persist:
1. Check login state (expired cookies require re-login)
2. Switch playback quality and retry
3. Update to the latest version (API changes are tracked release by release)

### Wrong or missing lyrics

Title cleaning is rule-based; obscure covers may mismatch:
1. Use "manual search" in the lyrics panel to pick the right version
2. Fix a global time shift with ±0.2s steps (saved per track)

## Desktop Lyrics

### Settings don't apply / slider snaps back

Historical issues before v1.3.9 (an ASI trap left events unbound; optimistic updates overwritten by reflows) are fixed — just upgrade.

### Garbled Chinese font names

The Windows font registry output is GBK-encoded; older versions decoded it as UTF-8. Fixed in v1.3.9.

### Color picker returns wrong colors

Before v1.3.9-pre4 the captured bitmap was read as RGBA while `NativeImage.toBitmap()` returns BGRA on Windows (red/blue swapped). Fixed.

## Build & Development

### g++ / native dependency compile failures (MSYS2)

Old GCC runtime DLLs from a portable Git `mingw64/bin` can be loaded first by `cc1plus`, producing exit code 1 with zero diagnostics. Fix PATH ordering: MSYS2 toolchain before portable Git.

### electron-builder misses binaries

Packages with binaries (`ffmpeg-static` etc.) must be covered by `asarUnpack`; after packaging they live in `app.asar.unpacked`.

### CI build failures

- Run `npm run lint` and `npm run test` locally — CI enforces both
- On macOS without certificates, confirm `CSC_IDENTITY_AUTO_DISCOVERY: false`
- Multi-arch `latest*.yml` must come from **one job per OS building all architectures**; splitting jobs overwrites update metadata

## Sync

### Favorites sync keeps failing

On API failure the app falls back to the local cache. Persistent failures usually mean Bilibili risk control or expired cookies: re-login and avoid rapid manual refresh loops.

### Deleted items "resurrect" after WebDAV sync

Confirm you're on a version with the tombstone mechanism; older versions lack it and two-way deletes can restore each other's deletions.

## Related

- [Build and Release](Build-and-Release) · [Data and Persistence](Data-and-Persistence)
