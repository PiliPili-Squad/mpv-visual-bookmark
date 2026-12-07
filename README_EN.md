# mpv-visual-bookmark

[简体中文](./README.md) | **English**

A native frame-thumbnail visual bookmark grid for mpv (pure Lua, cross-platform for Windows / macOS / Linux, rendered with ASS + concurrent `overlay-add` bitmaps).

![Bookmark Grid](./assets/grid.jpg)

| Highlighted Search | Bookmark Saved Toast | uosc Timeline Right-Click & Chapters |
| :---: | :---: | :---: |
| ![Search](./assets/search.jpg) | ![Toast](./assets/toast.jpg) | ![Timeline Bookmark](./assets/timeline-bookmark.jpg) |

## Features
- **Native Thumbnail Card Grid**: Supports `auto` / `2x2` / `3x3` / `4x3` / `5x4` layouts (`auto` adapts across all 5 densities by window resolution & HiDPI scale) and automatically persists your layout and delete-on-jump toggle in `~~/files/visual_bookmark_state.json`.
- **Clean Idle & Playback Overlays**: Automatically disables `uosc` idle/indicator elements while open and restores them on close; HiDPI/4K-aware toast & button scaling.
- **uosc Timeline Right-Click Bookmarking**: Right-click anywhere on the `uosc` timeline to toggle bookmarks and automatically sync them as chapter markers (with frame-accurate thumbnail backfilling via `mpv-stream-cache`).
- **Groups, Search & Notes**: Auto/custom groups, highlighted keyword & timestamp search, inline note editing, and timeline chapter syncing.
- **Flexible Thumbnailing & Low-Coupling Integration**: Uses native mpv screenshots for current frames and `ffmpeg` for local backfilling & BGRA rendering; automatically detects [`mpv-stream-cache`](https://github.com/PiliPili-Squad/mpv-stream-cache) if installed for zero-traffic, frame-accurate network thumbnail backfilling.
- **Backward Compatible & Exportable**: Fully compatible with `mpvBookmark.log` format; exports FFMETADATA chapter files and screenshot collections.

## Requirements
- **mpv (LuaJIT recommended, non-LuaJIT supported)**: Includes automatic `bit` / `bit32` / pure-Lua arithmetic hash fallbacks for cross-build compatibility (LuaJIT is recommended for best performance and zero-subprocess Windows directory creation via FFI).
- **`ffmpeg` (Required)**: Used to resize thumbnails, capture non-current local frames, and convert JPGs to BGRA bitmaps for `overlay-add`. Ensure `ffmpeg` is in `PATH` or set `ffmpeg_path` in `visual_bookmark.conf`.
- **Optional**: `uosc` (for right-click timeline bookmarking) and [`mpv-stream-cache`](https://github.com/PiliPili-Squad/mpv-stream-cache) (for zero-traffic network thumbnail backfilling).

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
| `Arrow Keys` / `PGUP` / `PGDWN` / `Wheel` | Navigate cards / change page |
| `Enter` / `Double Click` | Jump to selected bookmark (`Left Click` selects a card) |
| `CTRL+Click` / `SHIFT+Click` / `CTRL+a` | Multi-select / range-select / select all |
| `TAB` | Switch tabs (Current File / All / Groups) |
| `[` / `]` / Layout button | Cycle grid layout density (persisted) |
| `s` | Toggle sort order |
| `d` / Delete-on-jump button | Toggle delete-on-jump mode (persisted) |
| `/` / `CTRL+f` | Search by keyword or timestamp |
| `F2` | Edit bookmark note |
| `g` / `G` | Assign or change group |
| `e` / `E` | Export FFMETADATA chapters / screenshot pack |
| `DEL` | Delete selected bookmark |
| `CTRL+z` | Undo last deletion (lossless in-session restore with thumbnails) |
| `ESC` / `Right Click` / Toggle key (e.g. `h`) | Close bookmark grid (letters still type normally in input mode) |

<details>
<summary><b>Expand <code>script-opts/visual_bookmark.conf</code> Common Options</b></summary>

| Option | Default | Description |
| :--- | :--- | :--- |
| `log_path` / `log_file` | `~~/files` / `mpvBookmark.log` | Bookmark log directory and filename |
| `cache_dir` / `cache_max_mb` | `~~/_cache/bookmarks` / `100` | Thumbnail cache directory and total size cap in MB (`0` = unlimited) |
| `thumb_width` | `640` | Cached JPG thumbnail width in pixels |
| `export_dir` / `ffmpeg_path` | `~~/exports` / `ffmpeg` | Export output directory and `ffmpeg` binary path |
| `groups` / `auto_group` | empty / `yes` | Custom tab groups (comma-separated) and auto TV/Movie grouping |
| `dedup_threshold_sec` / `resume_offset` | `2` / `-1` | Nearby bookmark dedup window (sec) and jump offset (sec) |
| `close_on_jump` / `delete_on_jump` | `yes` / `no` | Auto-close grid on jump / auto-delete bookmark after jump |
| `mark_bookmark_as_chapter` / `toggle_threshold_sec` | `yes` / `5` | Sync bookmarks as timeline chapters and right-click delete tolerance (sec) |
| `capture_network_backfill` | `no` | Allow direct background network backfill when `mpv-stream-cache` is absent |
| `grid_layout` / `font` / `osd_messages` | `auto` / `Noto Sans CJK SC Medium` / `yes` | Initial layout, UI font, and OSD toast toggle |

</details>

## Credits & License
- Log format inspired by and compatible with `SimpleBookmark` from [Eisa01/mpv-scripts](https://github.com/Eisa01/mpv-scripts).
- Licensed under the [MIT License](./LICENSE).
