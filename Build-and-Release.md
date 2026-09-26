[⬅ Back to Home](Home) · [中文：构建与发布](构建与发布)

# Build and Release

## Local Build

```bash
npm run build            # renderer + main process
npm run electron:build   # installers, output to release/
```

| Platform | Format |
| --- | --- |
| Windows | NSIS installer (.exe), x64 / ia32 / arm64 |
| macOS | DMG + ZIP, x64 / arm64 |
| Linux | AppImage + DEB, x64 / arm64 |

Without a signing certificate on macOS, set `CSC_IDENTITY_AUTO_DISCOVERY=false` to skip signing.

## CI: Automated Release

Workflow: `.github/workflows/build.yml` (Build Multi-Platform)

**Trigger**: push a `v*` tag (`git tag v1.3.11 && git push origin v1.3.11`), or run manually via workflow_dispatch (build only, no publish).

**Pipeline**:

1. Three OS jobs run in parallel (windows-latest / macos-latest / ubuntu-latest). Each OS makes a **single** electron-builder invocation covering all architectures, producing one `latest*.yml` with a multi-arch `files` array (electron-updater picks by running architecture) — splitting across jobs would overwrite each other's metadata
2. Each job runs `npm ci` → `lint` → `test` → `build` → `electron-builder --publish never`
3. The Linux job additionally builds the platform-independent OTA bundle (`renderer-<version>.asar` + `ota.json`)
4. Artifacts are uploaded and a dedicated release job publishes the GitHub Release

## OTA Renderer Hot-Update

UI-layer fixes can ship without a full installer:

- Patch is an asar with SHA-512 verification
- After applying, the client enters a heartbeat window; repeated renderer startup failures roll back automatically
- Build: `npm run build:ota` (runs `npm run build` first, then `scripts/build-ota.mjs`)

## Auto-Update

Desktop builds integrate `electron-updater`, reading the `latest*.yml` metadata published by CI. HarmonyOS has no in-app update (distribution goes through HAP); the settings page only shows the version.

## Release Checklist

1. Bump `package.json` version and update `docs/CHANGELOG.md`
2. Update README download links
3. `npm run lint && npm run test` all green
4. commit → tag (`vX.Y.Z`) → push branch and tag
5. Wait for the three-platform CI builds; verify Release assets
6. Build the Windows installer locally and verify install + upgrade paths

## Related

- [Versioning](Versioning) · [Troubleshooting](Troubleshooting) · [Development](Development)
