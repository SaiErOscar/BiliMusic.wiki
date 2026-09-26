[⬅ Back to Home](Home) · [中文：功能总览](功能总览)

# Features

BiliMusic's features follow one main thread: **discover → play → keep**. Find music in Bilibili's massive catalog, listen to it like a proper player, and keep what you love via playlists, favorites and downloads.

## Search & Discovery

- Bilibili video and user search
- Discover page, recommendations and music charts
- Browse a creator's space like an artist page
- Results rendered as album / track lists, each with play, play-next, queue and add-to-playlist actions

## Player

- Bottom bar: play/pause, previous/next, loop/shuffle, seek, volume, queue, download
- Immersive now-playing page: large artwork with dynamic background, spinning disc, lyrics panel, fullscreen
- Playback state persists across restarts
- Quality settings (standard / high / lossless), audio URL caching with automatic 403 retry

## Lyrics

- **Title cleaning**: strips noise words ("official MV", "full version", "cover", etc.) and extracts candidate song names from brackets and quotes
- **QQ Music lyric matching**: scored by title similarity, artist, album and duration
- Manual search to pick the right lyric version
- Per-track time offset (±0.2s steps), preserved when exporting `.lrc` alongside downloads

## Login

- **QR login** via the Bilibili app (recommended)
- **Account / SMS login**: opens Bilibili's official login window, which handles the GeeTest captcha natively; cookies are captured automatically on success

## Downloads

- Audio (m4a / flac) and video (MP4, merged with ffmpeg)
- Filename modes: original title / cleaned song name / custom input
- "Write file tags (artist)" and "Download lyrics (.lrc)" are independent toggles
- Streaming writes keep memory flat on large files; live progress feedback
- Download history with links back to the source video
- Empty target folders are automatically tagged as audio-only or video-only folders

## Batch Downloads

- One-click download of an entire playlist or Bilibili favorite folder
- **Background-capable**: hide the dialog and downloads keep running; restore progress anytime; cancel terminates
- Custom destination folder and filename templates (`{title}` `{artist}` `{index}`)
- Live counters: current/total, succeeded/failed, progress bar

## Playlists

- Create with name and description from the sidebar; add tracks from anywhere
- Detail page: play all, delete playlist, remove single or multiple tracks
- JSON import / export; rename and edit description
- Drag to reorder in the sidebar and within a playlist; sort by filename or added time
- Export any Bilibili favorite folder as a local playlist

## Bilibili Favorites

- Fetch favorite folders after login; import into local library
- **Two-way sync** with local cache: every 5 minutes after startup, on open/switch, and instantly on change; falls back to cache when the API fails
- Favorite a track to a Bilibili folder (bvid is resolved to aid automatically); one-click unfavorite
- Batch download folder contents; items sorted by favorited time, newest first

## Desktop Lyrics

- Always-on-top independent lyric window: draggable, lockable, adjustable opacity
- Appearance panel: font size, weight, family, text color, control color, opacity
- **Global color picker** (Windows): eyedropper into a fullscreen crosshair, pick any pixel on screen, preview before confirming
- **Auto colors**: text color extracted from the current cover with brightness correction; control color sampled from pixels around the window every 5 seconds. Both toggles independent; turning off restores the previous manual colors
- First appearance is bottom-center of the screen

## Settings & Sync

- Light / dark / system theme; sidebar expanded / collapsed / auto
- Playback quality, download quality, download format and folder
- **WebDAV two-way sync** of playlists and favorites, with tombstones so deleted items don't come back
- **OTA renderer hot-update**: asar patch + SHA-512 verification + heartbeat rollback, no reinstall needed

## Related

- [Architecture](Architecture) · [Data and Persistence](Data-and-Persistence) · [Multi-Platform](Multi-Platform)
