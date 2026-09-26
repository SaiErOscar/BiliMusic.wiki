[⬅ Back to Home](Home) · [中文：数据与持久化](数据与持久化)

# Data and Persistence

## Storage Layers

| Layer | Location | Contents |
| --- | --- | --- |
| localStorage | Renderer | Player state, queue, playlists, favorites, lyric cache, settings, download history |
| Electron userData | Main process | Downloaded files, OTA patches, caches |
| WebDAV | Cloud | Cross-device sync of playlists and favorites |
| Filesystem markers | Download folders | `.bilimusic-audio` / `.bilimusic-video` hidden markers |

## Player State

State and progress share one key, `bilimusic_player_state`:

- Main state (current track, queue, mode) written by `PlayerContext` on change
- Progress throttled to every 5 seconds to avoid high-frequency IO
- On startup the key is read to restore the full context (track, queue position, progress)

## Playlist Data

- Playlists stored as JSON in localStorage, with import / export
- Ordering (sidebar order, track order) saved with the playlist
- Bilibili favorite folders can be exported as local playlists; after export they decouple from the online folder

## Favorites Two-Way Sync

"Bilibili folder ↔ local cache" runs bidirectionally:

- **Triggers**: every 5 minutes after startup; on open/switch; instantly on local change
- **Fallback**: when the API fails, the local cache is shown instead — no interruption
- **Ordering**: items sorted by favorited time, newest first
- **aid resolution**: favorite actions resolve bvid → aid automatically when aid is missing

## WebDAV Sync

- Synced objects: playlists and favorites
- **Tombstones**: deletions record the removed item's ID + timestamp; sync prefers the newer record, so deleted items never "resurrect" from the peer
- Conflicts resolved by last-modified time

## Download History

Each completed download records: title, artist, file path, source video link, timestamp. The downloads page lists them with links back to the source.

## Lyric Cache

- Matched lyrics cached per track to avoid repeated requests
- Per-track time offset (±0.2s steps) persisted and applied when exporting `.lrc`

## Related

- [Features](Features) · [Multi-Platform](Multi-Platform)
