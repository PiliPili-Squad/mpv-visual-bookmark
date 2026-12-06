# mpv-visual-bookmark

**简体中文** | [English](./README_EN.md)

mpv 原生帧缩略图视觉书签网格脚本（纯 Lua 实现，支持 Windows / macOS / Linux，使用 ASS + `overlay-add` 多图并发渲染）。

![书签网格主界面](./assets/grid.jpg)

| 关键词搜索高亮 | 新增书签 Toast 提示 | uosc 进度条右键打书签 & 章节同步 |
| :---: | :---: | :---: |
| ![搜索高亮](./assets/search.jpg) | ![Toast 提示](./assets/toast.jpg) | ![进度条右键打书签](./assets/timeline-bookmark.jpg) |

## 主要特性
- **原生缩略图卡片网格**：支持 `auto` / `2x2` / `3x3` / `4x3` / `5x4` 布局切换，自动持久化记忆上次手动切换的布局（`~~/files/visual_bookmark_state.json`）。
- **播放态与闲置态自适应**：打开网格时自动禁用 `uosc` 闲置指示器与底部控件避免穿模，关闭后完整恢复；高分屏/HiDPI 自适应缩放提示框与按钮。
- **uosc 进度条右键一键打/删书签**：支持绑定 `uosc` 进度条右键在任意时间点快速添加或移除书签，并自动同步为进度条章节标记（配合 `mpv-stream-cache` 自动帧精确补截缩略图）。
- **分组、搜索与备注**：支持自动/自定义分组、关键词高亮搜索、时间戳检索、内联备注编辑与进度条章节同步。
- **零强依赖**：当前帧使用 mpv 原生截图，本地非当前帧可选 `ffmpeg` 补图；若同时安装 [`mpv-stream-cache`](https://github.com/PiliPili-Squad/mpv-stream-cache) 则自动低耦合探测并支持网络流零额外流量补图。
- **向后兼容与导出**：完整兼容既有 `mpvBookmark.log` 行格式，支持导出 FFMETADATA 章节文件与截图合集。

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
| `方向键` / `鼠标滚轮` | 移动选中卡片 / 翻页 |
| `Enter` / `左键点击` | 跳转到选中书签 |
| `[` / `]` | 切换顶部标签（当前文件 / 全部 / 分组） |
| `s` | 切换排序方式 |
| `l` / 点击右上角布局按钮 | 切换网格布局密度（自动记忆） |
| `/` | 打开关键词 / 时间戳搜索 |
| `F2` | 编辑当前书签备注 |
| `g` | 切换或分配书签分组 |
| `e` / `E` | 导出 FFMETADATA 章节 / 导出截图合集 |
| `DEL` | 删除选中书签 |
| `ESC` | 关闭书签网格 |

## 致谢与协议
- 日志格式参考并兼容 [Eisa01/mpv-scripts](https://github.com/Eisa01/mpv-scripts) 的 `SimpleBookmark`。
- 本项目采用 [MIT License](./LICENSE) 开源。
