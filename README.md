# mpv-visual-bookmark

**简体中文** | [English](./README_EN.md)

mpv 原生帧缩略图视觉书签网格脚本（纯 Lua 实现，支持 Windows / macOS / Linux，使用 ASS + `overlay-add` 多图并发渲染）。

![书签网格主界面](./assets/grid.jpg)

| 关键词搜索高亮 | 新增书签 Toast 提示 | uosc 进度条右键打书签 & 章节同步 |
| :---: | :---: | :---: |
| ![搜索高亮](./assets/search.jpg) | ![Toast 提示](./assets/toast.jpg) | ![进度条右键打书签](./assets/timeline-bookmark.jpg) |

## 主要特性
- **原生缩略图卡片网格**：支持 `auto` / `2x2` / `3x3` / `4x3` / `5x4` 布局切换（`auto` 自动按窗口分辨率与 HiDPI 缩放适配五档密度），自动持久化记忆布局与“阅后即删”开关状态（`~~/files/visual_bookmark_state.json`）。
- **播放态与闲置态自适应**：打开网格时自动禁用 `uosc` 闲置指示器与底部控件避免穿模，关闭后完整恢复；高分屏/HiDPI 自适应缩放提示框与按钮。
- **uosc 进度条右键一键打/删书签**：支持绑定 `uosc` 进度条右键在任意时间点快速添加或移除书签，并自动同步为进度条章节标记（配合 `mpv-stream-cache` 自动帧精确补截缩略图）。
- **分组、搜索与备注**：支持自动/自定义分组、关键词高亮搜索、时间戳检索、内联备注编辑与进度条章节同步。
- **灵活补图与低耦合协作**：当前帧使用 mpv 原生截图，本地非当前帧与卡片缩略图转码由 `ffmpeg` 完成；若同时安装 [`mpv-stream-cache`](https://github.com/PiliPili-Squad/mpv-stream-cache) 则自动低耦合探测并支持网络流零额外流量帧精确补图。
- **向后兼容与导出**：完整兼容既有 `mpvBookmark.log` 行格式，支持导出 FFMETADATA 章节文件与截图合集。

## 运行环境要求
- **mpv（推荐 LuaJIT 编译版，兼容非 LuaJIT）**：内置 `bit` / `bit32` / 纯算术三层哈希回退，兼容各类 Linux/macOS/Windows 构建（推荐使用 LuaJIT 以获得更高性能与 Windows FFI 零子进程目录创建）。
- **`ffmpeg`（必需）**：用于缩放缩略图、本地非当前帧截帧，以及将 JPG 转为 `overlay-add` 所需的 BGRA 位图。需确保 `ffmpeg` 在系统 `PATH` 中，或在 `visual_bookmark.conf` 中配置 `ffmpeg_path`。
- **可选扩展**：`uosc`（用于进度条右键打书签）、[`mpv-stream-cache`](https://github.com/PiliPili-Squad/mpv-stream-cache)（用于网络流非当前帧零流量补图）。

## 安装方法
1. 将 `scripts/visual_bookmark/` 复制到 mpv 配置目录的 `scripts/`（Windows 为 `portable_config/scripts/`，macOS/Linux 为 `~/.config/mpv/scripts/`）。
2. 将 `script-opts/visual_bookmark.conf` 复制到对应 `script-opts/` 目录。
3. 在 `input.conf` 中添加快捷键绑定：
   ```conf
   h       script-message-to visual_bookmark open-list
   g       script-message-to visual_bookmark bookmark-save
   CTRL+g  script-message-to visual_bookmark bookmark-fileonly
   ```
4. （可选）如果使用 `uosc`，可在 `script-opts/uosc.conf` 绑定进度条右键打书签：
   ```conf
   timeline_mbtn_right=script-message-to visual_bookmark bookmark-toggle-at {time}
   ```

> **字体提示**：配置默认字体为 `Noto Sans CJK SC Medium`，未安装时系统会自动 fallback 到默认中文字体（不会乱码）；如需自定义观感，可在 `visual_bookmark.conf` 中修改 `font=`（如 Windows 改为 `Microsoft YaHei`、macOS 改为 `PingFang SC`）。

## 网格内快捷键
| 按键 | 功能 |
| :--- | :--- |
| `方向键` / `PGUP` / `PGDWN` / `鼠标滚轮` | 移动选中卡片 / 翻页 |
| `Enter` / `左键双击` | 跳转到选中书签（`左键单击` 选中卡片） |
| `CTRL+左键` / `SHIFT+左键` / `CTRL+a` | 多选 / 范围选择 / 全选书签 |
| `TAB` | 切换顶部标签（当前文件 / 全部 / 分组） |
| `[` / `]` / 点击右上角布局按钮 | 切换网格布局密度（自动记忆） |
| `s` | 切换排序方式 |
| `d` / 点击顶部“阅后即删”按钮 | 切换“阅后即删”模式（自动记忆） |
| `/` / `CTRL+f` | 打开关键词 / 时间戳搜索 |
| `F2` | 编辑当前书签备注 |
| `g` / `G` | 切换或分配书签分组 |
| `e` / `E` | 导出 FFMETADATA 章节 / 导出截图合集 |
| `DEL` | 删除选中书签 |
| `CTRL+z` | 撤销最近一次删除（会话内无损恢复书签与缩略图） |
| `ESC` / `右键` / 再次按打开快捷键（如 `h`） | 关闭书签网格（输入态下按对应字母键正常打字） |

<details>
<summary><b>展开查看 <code>script-opts/visual_bookmark.conf</code> 常用配置项</b></summary>

| 配置项 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `log_path` / `log_file` | `~~/files` / `mpvBookmark.log` | 书签日志目录与文件名 |
| `cache_dir` / `cache_max_mb` | `~~/_cache/bookmarks` / `100` | 缩略图缓存目录与总容量上限（MB，`0` 不限制） |
| `thumb_width` | `640` | 缩略图冷存 JPG 宽度（像素） |
| `export_dir` / `ffmpeg_path` | `~~/exports` / `ffmpeg` | 导出目录与 `ffmpeg` 可执行文件路径 |
| `groups` / `auto_group` | 留空 / `yes` | 固定自定义分组标签（逗号分隔）及自动识别“剧集/电影” |
| `dedup_threshold_sec` / `resume_offset` | `2` / `-1` | 同位置防重复保存容差（秒）与跳转提前偏移（秒） |
| `close_on_jump` / `delete_on_jump` | `yes` / `no` | 跳转后是否自动关闭网格 / 是否阅后即删 |
| `mark_bookmark_as_chapter` / `toggle_threshold_sec` | `yes` / `5` | 同步进度条章节标记与右键进度条删除容差（秒） |
| `capture_network_backfill` | `no` | 无 `mpv-stream-cache` 时是否允许对网络流后台拉流补图 |
| `grid_layout` / `font` / `osd_messages` | `auto` / `Noto Sans CJK SC Medium` / `yes` | 初始默认布局、界面字体与 OSD 提示开关 |

</details>

## 与 uosc 章节显示的协作说明
默认配置 `mark_bookmark_as_chapter=yes` 会将书签以 `[书签] <标签>` 写入 mpv 的 `chapter-list`，以便在进度条上直观显示书签刻度。

如果视频本身包含原生章节且你使用的是未修改的 `uosc`，进度条悬停章节名、顶栏当前章节与章节剩余时间也会将 `[书签]` 条目当作普通章节展示。如需避免干扰，可二选一：
- **零改代码**：在 `script-opts/visual_bookmark.conf` 中关闭 `mark_bookmark_as_chapter=no`（仅关闭进度条刻度同步，不影响书签网格与跳转）。
- **保留进度条刻度并过滤 `uosc` 章节标题（可选）**：在 `scripts/uosc/elements/Timeline.lua` 与 `TopBar.lua` 查找当前/下一章节时跳过 `c.title:find('^%[书签%]')`：

<details>
<summary><b>展开查看 uosc 可选过滤片段（Timeline.lua / TopBar.lua）</b></summary>

1. `uosc/elements/Timeline.lua`（进度条悬停章节名）：
```lua
local chapter = hovered_chapter
if not chapter then
	local _
	_, chapter = itable_find(state.chapters, function(c)
		return hovered_seconds >= c.time and not (c.title and c.title:find('^%[书签%]'))
	end, #state.chapters, 1)
end
```

2. `uosc/elements/TopBar.lua`（顶栏当前章节与下一章节剩余时间）：
```lua
-- TopBar:select_current_chapter()
_, current_chapter = itable_find(state.chapters, function(c)
	return state.time >= c.time and not (c.title and c.title:find('^%[书签%]'))
end, #state.chapters, 1)

-- TopBar:render() 中查找 next_chapter
local next_chapter = nil
if self.current_chapter.index < #state.chapters then
	local _
	_, next_chapter = itable_find(state.chapters, function(c)
		return not (c.title and c.title:find('^%[书签%]'))
	end, self.current_chapter.index + 1, #state.chapters)
end
```

</details>

## 致谢与协议
- 日志格式参考并兼容 [Eisa01/mpv-scripts](https://github.com/Eisa01/mpv-scripts) 的 `SimpleBookmark`。
- 本项目采用 [MIT License](./LICENSE) 开源。
