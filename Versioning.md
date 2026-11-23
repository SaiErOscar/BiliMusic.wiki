[⬅ Back to Home](Home) · [中文：版本策略](版本策略)

# Versioning

## Version Numbering

Semantic versioning `MAJOR.MINOR.PATCH`:

- **MAJOR**: architectural or incompatible changes
- **MINOR**: a feature set (e.g. v1.3 = desktop lyrics and appearance system)
- **PATCH**: fixes and small improvements — the current iteration granularity (v1.3.9 → v1.3.10 → v1.3.11)

## Preview Workflow

Every patch release follows a fixed path:

```
beta series (polish) → pre series (preview) → stable
```

- **beta** (e.g. `v1.3.9-beta1~9`): multiple rounds of interaction fixes for one feature
- **pre** (e.g. `v1.3.10-pre1~2`, pattern `x.x.x-preN`): feature frozen, under preview validation
- **stable** (`v1.3.10`): tagged once pre builds pass validation; the tag triggers CI publishing

Every beta / pre / stable goes through the full loop: build → verify → commit / tag / push → report artifact paths.

## Iteration Loop

After a fix or feature lands:

1. Bump the version in `package.json`
2. Update `docs/CHANGELOG.md` (user-facing: what problem was solved, not which files changed)
3. Update README download links
4. git commit → tag → push (SSH `origin` as primary, HTTPS remote `https` as fallback)
5. Build the Windows installer locally to verify

## Changelog

Full history: [docs/CHANGELOG.md](https://github.com/SaiErOscar/BiliMusic/blob/master/docs/CHANGELOG.md), covering everything since the first release on 2026-08-04. Recent versions:

| Version | Date | Theme |
| --- | --- | --- |
| v1.4.15 | 2026-11-18 | Listening experience and local library (eight preview rounds, pre1~pre8): ten-band equalizer, crossfade between tracks, M3U import/export, shareable QR codes, local music scanning with playback (hand-written ID3/FLAC/MP4 tag parsing, lm:// protocol for file streaming); pre7 added main-process type checking (47 existing errors cleared) wired into CI; pre8 fixed four P0 issues from the code risk audit — app:// path traversal, download stream crash, silent storage write failures, and removal of an unused dangerous IPC channel — plus a cross-platform backslash traversal that only CI could catch |
| v1.4.14 | 2026-11-07 | AI across the app (ten preview rounds, pre1~pre10): OTA version reporting and release notes, recommendation feedback loop, player-page AI insight and title cleanup, conversational assistant, out-of-library recommendations (model supplies keywords, search filters), AI translation rework, voice assistant covering 56 actions and 33 settings; closes with settings two-column balance, WorkBuddy credentials in backups, and the flickering unconfigured hint |
| v1.4.13 | 2026-10-31 | WorkBuddy integration and AI settings panel rebuild; native confirm dialog (dialog.showMessageBox replacing window.confirm) and system media controls (eight action handlers, HardwareMediaKeyHandling vs Windows SMTC conflict resolved) |
| v1.4.12 | 2026-10-25 | AI listening profile (playback telemetry, local aggregation, summary-only prompts) and recommendation groundwork |
| v1.4.11 | 2026-10-24 | Root fix for MV export cover framing (portrait covers overflowing the 1:1 slot) |
| v1.4.10 | 2026-10-20 | Exported MV follows the audio visualizer (offline FFT spectrum timeline) |
| v1.4.9 | 2026-10-18 | Theme system, audio visualizer, bilingual lyrics, settings regroup and list virtualization |
| v1.4.8 | 2026-10-18 | Playback extras (speed, sleep timer, global media keys) and MV export path A rewrite |
| v1.4.7 | 2026-10-07 | MV export smoothness tiers; Android MediaStore, notification media controls, WebDAV sync |
| v1.4.6 | 2026-10-05 | MV video export from the player page; download record improvements |
| v1.4.5 | 2026-10-04 | Lyric enhancements (none state, desktop lyric fade animation) |
| v1.3.11 | 2026-09-22 | Auto-color swatches show live colors |
| v1.3.10 | 2026-09-19 | Desktop lyric auto colors (cover + screen sampling) |
| v1.3.9 | 2026-09-12 | Global color picker; nine rounds of appearance-panel fixes |
| v1.3.8 | 2026-09-08 | Font options (three-panel split) |
| v1.3.1 | — | Desktop lyric visibility state-machine rewrite |

## v1.4.14 Release Notes (2026-11-07)

**Theme**: Turning AI from scattered features into a capability layer that runs through the whole app. Promoted after ten preview rounds (pre1~pre10).

### Main line: three AI directions plus the voice assistant

| Preview | Delivery |
| --- | --- |
| pre3 | Recommendation feedback loop: explicit like / dislike, disliked tracks removed from the candidate pool |
| pre4 | Player-page AI insight and track title cleanup (off / rule / ai) |
| pre5 | Conversational music assistant: six intents, never throws |
| pre9 | Voice assistant covering all 56 actions and 33 settings, with multi-step sessions |

### A design that was disproved (pre6 to pre7)

pre6 had the model emit "title + BV id" directly, with the app verifying existence and the model judging whether titles matched. **It failed**: BV ids are internal Bilibili identifiers with no reliable source for a model, so every model could only invent them. Verification caught non-existent ids but not "exists yet entirely unrelated" ones, and most candidates died at the existence step.

pre7 changed the flow: the model only produces search keywords, the app runs the Bilibili search, then the model judges which results are on topic. The model never touches an id, so hallucination disappears at the source, and the cost drops.

### Release mechanics (pre1 / pre2)

- **Version display and update checking share one source**: OTA replaces only the renderer, never the shell, so the shell version stays pinned to whatever package was installed. The app now reports the effective renderer version.
- **Hand-written release notes**: `release-notes/<version>.md` is the single source; if it is missing the CI fails rather than publishing an empty release.
- **Previews pin their own tag**: GitHub `releases/latest` points only at non-prerelease releases, so a preview pulling its manifest from latest would forever receive the previous stable one.

### Closing three items (pre10)

- **Settings two-column balance**: measured on a real window, the left column was 1855px and the right 1597px, a 13.9% gap. Moving "Playlist transfer" to the right column brought it to 0.8%. The check itself was also replaced: static estimation reported 5.97% and stayed green while the real gap was 13.9%, so the test now uses heights measured in Electron.
- **WorkBuddy credentials in backups**: exports carried only `aiConfig`, while the access token lives in `userData/workbuddy.json` encrypted by safeStorage, so a new machine ended up with a 401.
- **Unconfigured hint no longer flickers**: the panel flashed one message before settings loaded and swapped to another afterwards; they are now merged into one and rendered only once settings arrive.

### Verification

vitest **983 tests green**, tsc 0 errors, eslint 0 errors. Column heights were re-measured in Electron, not estimated.

---

## v1.4.13 Release Notes (2026-10-31)

**Theme**: WorkBuddy integration, the AI settings panel rebuild, and closing work on the native confirm dialog plus system media controls. Promoted after fourteen preview rounds (pre1~pre14).

**WorkBuddy integration (pre4 to pre11)**

- Two silent failures were involved. The desktop build stores `accessToken` as an encrypted envelope (AES-256-GCM), not a string, so a string-only reader gets `undefined` and sends `Bearer [object Object]`. And `/v3/config` does not validate the token (anonymous requests also return 200, with models set to null), so a successful config fetch does not prove the token is valid.
- Decryption borrows the desktop app's own native module to obtain the at-rest key. A failed GCM check is always treated as unreadable; half a token is never sent.

**AI settings panel rebuild (pre11 to pre13)**

- Flat three-row layout, then a second-level menu, then three tabs. pre8 found the real cause of settings not persisting: the main process handler rebuilt the object from only five fields, dropping `recommendMode`, `source` and `wbModel` before anything reached disk, so renderer-side fixes could not help.
- pre13 found the real cause of unreadable panel text on light themes: seven CSS variables were referenced across the project but never defined, so declarations silently failed and fell back to inherited values. They are now defined on `:root`, with a guard test.

**Native confirm dialog (pre14)**

- The Chinese-lyrics AI-enhance confirmation used `window.confirm`, a Chromium-drawn web dialog that does not match the product UI. It now goes through the main process `dialog.showMessageBox`, modal to the host window, which is the native system dialog on Windows.
- The main process narrows `response === 0` into a boolean, so the renderer call site stays structurally identical to the old `window.confirm`. Payload validation lives in the main process: invalid input returns false rather than throwing.
- A new `platform.nativeDialog` capability falls back to `window.confirm` on Web, mobile, or an older preload, with identical text.

**System media controls (pre14)**

- All eight `navigator.mediaSession.setActionHandler` actions are now registered (play, pause, stop, previoustrack, nexttrack, seekbackward, seekforward, seekto). The project previously set only metadata and playbackState and had never registered an action handler, so buttons on a system panel would have done nothing. Callbacks read the latest state through refs to avoid stale closures, and are unbound when no track is loaded.
- One unavoidable conflict had to be resolved: the single Chromium feature `HardwareMediaKeyHandling` governs two things. Disabling it lets hardware media keys reach the OS global hotkey path so `globalShortcut` can receive them; leaving it enabled is what lets Chromium bridge `navigator.mediaSession` to Windows SMTC. The two are mutually exclusive. v1.4.9 disabled it unconditionally to fix media keys, which also disabled SMTC.
- Resolution: make `appendSwitch` conditional on the `globalMediaKeys` setting. Because `appendSwitch` only works before app ready while settings live in renderer localStorage, the main process mirrors the switch intent to `userData/media-keys-preference.json` to decide the path on next launch. A mismatched request returns `requires-restart` with an honest prompt, and the toggle is not reverted (reverting would deadlock: enable, restart required, revert, enable again). The default path is media-session, so SMTC works out of the box; the cost is one restart when global media keys are first enabled.
- Android was already complete on review, but two real defects were fixed: `MediaMetadataCompat` lacked `METADATA_KEY_DURATION`, so the lock-screen progress bar could not render; and `MediaSessionPlugin` read seconds with `getDouble` only, while integers sent from JS may deserialize as Long, where `getDouble` silently returns the default and both position and duration became zero.
- HarmonyOS is assessed as **not integrated**: `avSession` has zero hits across the repository, and HarmonyOS has no separate ArkTS business layer, running the same React frontend. `electronPlatform` does not provide `mediaNotify`, so `useMediaSessionRemote` is a silent no-op there. A gap list and a three-step integration plan are left in the repository.

**Known limitations**

- Whether SMTC actually appears in the Windows volume flyout has not been verified on real hardware.
- HarmonyOS remains unintegrated; the plan exists but is not implemented.
- The WorkBuddy credit endpoint field names are unconfirmed against a real response sample.

## v1.4.12 Release Notes (2026-10-25)

**Theme**: AI listening profile and recommendation groundwork. Promoted after two preview rounds.

- Existing recent-play history kept only 50 entries with no statistics, so it could not support a profile. A new `bilimusic_play_stats` store indexes by track id and records plays, accumulated seconds, completions, and first/last timestamps, capped at 500 tracks.
- Accumulation only counts forward increments between 0 and 2 seconds, so seeking, rewinding, and stalls cannot inflate listening time. Completion is decided by a maximum progress ratio of at least 90 percent rather than by whether `ended` fired.
- Aggregation happens locally and only a summary is sent to the LLM: track count, total plays, hours, completion rate, top tracks, top artists, and a four-bucket time-of-day distribution. Per-track detail and full playlists are never sent.
- Recommendation mode has three settings and defaults to `click`: a button appears and nothing is requested until it is pressed, so no API cost accrues by default.

**Known limitation**: the time-of-day distribution buckets each record by its last-played timestamp, so it describes where the most recent play fell rather than an exact distribution of every play.

## v1.4.11 Release Notes (2026-10-24)

**Theme**: root fix for MV export cover framing, released ahead of the AI work.

- The report described covers whose aspect ratio did not match the reserved 1:1 slot leaving gaps above and below. On inspection, 16:9 covers already filled the slot correctly; the real defect was that portrait covers overflowed it.
- Root cause: the previous fix changed only `object-fit`. The image's `height: 100%` cannot resolve inside a container whose height derives from `aspect-ratio`, so the image fell back to its intrinsic ratio and pushed the container taller. Landscape covers were constrained by width and happened to look fine; portrait covers overflowed (3:4, 2:3, and 9:16, the last leaving a 26.7px strip of background).
- Fix: decouple container size from image ratio. The container uses `position: relative; aspect-ratio: 1; width: 100%`, and the image uses `position: absolute; inset: 0; object-fit: cover` so it no longer participates in height calculation. Flex centering was removed, since a flex child's `height: 100%` was the source of the overflow.
- Verified by per-pixel scanning of seven cover ratios in an offscreen Electron stage: two failed before the fix, seven of seven pass after it.

## v1.4.10 Release Notes (2026-10-20)

**Theme**: exported MV visuals follow the audio visualizer.

- With the audio visualizer enabled, exported MVs show forty spectrum bars beneath the cover, matching the app's color gradient and motion. Both single and batch export follow the setting; the clean export omits them entirely.
- A shared `visualizerDraw` module means bar count, width, gap, corner radius, and color sampling are implemented once for both the player and the export stage.
- Because the export stage is a stepped static render, it cannot host a live AnalyserNode. The main process decodes audio to mono PCM via ffmpeg and builds a spectrum timeline with 2048-point FFT and a Blackman window: one frame every thirtieth of a second, forty buckets per frame, base64-encoded into the payload.
- Smoothing coefficients were rescaled from 60Hz to 30Hz; reusing the 60Hz values would make the bars rise and fall faster and jitterier than in the player.
- Failure degrades only: if analysis fails, the video exports without bars and everything else proceeds.

## Roadmap

- [ ] Full download manager (task list, pause / resume)
- [ ] Multiple lyric sources with fallback
- [ ] Mini player window
- [ ] Listening history statistics
- [ ] Continued HarmonyOS PC refinements

## Related

- [Build and Release](Build-and-Release) · [Development](Development)
