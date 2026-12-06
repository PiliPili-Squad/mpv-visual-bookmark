# mpv-visual-bookmark

[简体中文](./README.md) | **English**

A native frame-thumbnail visual bookmark grid for mpv (pure Lua, cross-platform for Windows / macOS / Linux, rendered with ASS + concurrent `overlay-add` bitmaps).

![Bookmark Grid](./assets/grid.jpg)

| Highlighted Search | Bookmark Saved Toast | uosc Timeline Right-Click & Chapters |
| :---: | :---: | :---: |
| ![Search](./assets/search.jpg) | ![Toast](./assets/toast.jpg) | ![Timeline Bookmark](./assets/timeline-bookmark.jpg) |

## Features
- **Native Thumbnail Card Grid**: Supports `auto` / `2x2` / `3x3` / `4x3` / `5x4` layouts and automatically remembers your last manually selected layout in `~~/files/visual_bookmark_state.json`.
- **Clean Idle & Playback Overlays**: Automatically disables `uosc` idle/indicator elements while open and restores them on close; HiDPI/4K-aware toast & button scaling.
- **uosc Timeline Right-Click Bookmarking**: Right-click anywhere on the `uosc` timeline to toggle bookmarks and automatically sync them as chapter markers (with frame-accurate thumbnail backfilling via `mpv-stream-cache`).
- **Groups, Search & Notes**: Auto/custom groups, highlighted keyword & timestamp search, inline note editing, and timeline chapter syncing.
- **Zero Hard Dependencies**: Uses native mpv screenshots for current frames and optional `ffmpeg` for local non-current frames; automatically detects [`mpv-stream-cache`](https://github.com/PiliPili-Squad/mpv-stream-cache) if installed for zero-traffic network thumbnail backfilling.
- **Backward Compatible & Exportable**: Fully compatible with `mpvBookmark.log` format; exports FFMETADATA chapter files and screenshot collections.

## Installation
1. Copy `scripts/visual_bookmark/` into your mpv `scripts/` directory (`portable_config/scripts/` on Windows, `~/.config/mpv/scripts/` on macOS/Linux).
2. Copy `script-opts/visual_bookmark.conf` into `script-opts/`.
3. Add keybindings to `input.conf`:
   ```conf
   h       script-message-to visual_bookmark open-list
   g       script-message-to visual_bookmark bookmark-save
   CTRL+g  script-message-to visual_bookmark bookmark-fileonly
   ```
4. *(Optional)* For `uosc`, right-click timeline bookmark toggle in `script-opts/uosc.conf`:
   ```conf
   timeline_mbtn_right=script-message-to visual_bookmark bookmark-toggle-at {time}
   ```

> **Font Note**: Defaults to `Noto Sans CJK SC Medium` and falls back automatically to your OS system font if not installed. You can customize `font=` in `visual_bookmark.conf` (e.g., `Microsoft YaHei`, `PingFang SC`, or `sans-serif`).

## In-Grid Keybindings
| Key | Action |
| :--- | :--- |
| `Arrow Keys` / `Wheel` | Navigate cards / change page |
| `Enter` / `Left Click` | Jump to selected bookmark |
| `[` / `]` | Switch tabs (Current File / All / Groups) |
| `s` | Toggle sort order |
| `l` / Layout button | Cycle grid layout density (persisted) |
| `/` | Search by keyword or timestamp |
| `F2` | Edit bookmark note |
| `g` | Assign or change group |
| `e` / `E` | Export FFMETADATA chapters / screenshot pack |
| `DEL` | Delete selected bookmark |
| `ESC` | Close bookmark grid |

## Credits & License
- Log format inspired by and compatible with `SimpleBookmark` from [Eisa01/mpv-scripts](https://github.com/Eisa01/mpv-scripts).
- Licensed under the [MIT License](./LICENSE).
