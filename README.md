# anki-tui

用 Rust（ratatui）写的终端 Anki 客户端，底层直接用 Anki 官方调度器。

中文 | [English](README.en.md)

## 特点

- **牌组层级与每日数量**，直接取官方 `deck_due_tree()`
- **学习会话**用 Anki 原本的队列、选项、间隔和 revlog
- **新增 / 编辑 / 删除** 笔记，多字段笔记类型不会被压扁
- **浏览与搜索**卡片，可挂起 / 取消挂起
- **牌组选项** —— 每日新卡数、每日复习数
- **统计** —— 整体概览与复习活动
- **AnkiWeb 同步**（集合与媒体）走官方后端
- 同步模式下，影子 `collection.anki2` 是唯一权威数据源
- 学习时看媒体：**音频用 mpv**，**图片用 Kitty graphics 协议**

## 依赖

`cargo run` 只装 Rust crate，下面这些系统工具得自己装。

### 构建

- Rust 工具链（`cargo`）

### 运行时（必需）

**Python 3 + [`anki`](https://pypi.org/project/anki/)** —— 提供官方集合、调度器和 AnkiWeb 同步。缺了它，登录与 F2–F5 会报 `No module named 'anki'`。

Homebrew 的 Python 受 PEP 668 管理，升级后 `pip install --user` 经常失败。改用项目内 venv：

```bash
python3 -m venv .venv
.venv/bin/pip install -U pip anki

# 验证（anki-tui 会自动优先使用 ./.venv/bin/python3）
.venv/bin/python -c 'from anki.collection import Collection'
```

也可以手动指定：`ANKI_TUI_PYTHON=/path/to/python`。

`anki` 包版本尽量跟 Anki Desktop 对齐；Homebrew 升级默认 Python 后，venv 要重建。

### 运行时（媒体，可选）

| 工具 | 用途 | 说明 |
|------|----------|------|
| **[mpv](https://mpv.io/)** | 播放音频（`[sound:…]`） | 想听卡片音频就得装，例如 `brew install mpv` |
| **Nerd Font**（如 JetBrainsMono NF） | 有音频的卡片上那个 `󰐊` 图标 | 可选；没有的话会显示成方块 |
| **[yazi](https://yazi-rs.github.io/)** | 新增 / 编辑时选图片（`Ctrl+o` / `Alt+o`） | 可选；没装则插入图片会报错 |
| **[Kitty](https://sw.kovidgoyal.net/kitty/)**（或支持 Kitty 协议的终端） | 内联图片（`<img src="…">`） | 需要 [Kitty graphics protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/)，WezTerm 也可以。普通终端只能看到 `[img]` 占位符 |

没有 mpv 也能学习，只是音频被跳过；没有 Kitty 协议，图片只显示为 `[img]`。

## 运行

```bash
python3 -m venv .venv                 # 一次
.venv/bin/pip install anki            # 每个 venv / 每次 Python 升级
cargo run --release
```

建议在 **Kitty**（或 WezTerm）里跑，图片才能渲染。

数据目录（全平台）：`~/.local/share/anki-tui/`（设了 `$XDG_DATA_HOME` 则为 `$XDG_DATA_HOME/anki-tui`）

- `anki/collection.anki2` —— 官方模式下的权威集合
- `anki/collection.media/` —— 媒体文件
- `anki/collection.media.db2` —— 官方媒体索引
- `collection.db` —— 独立 `rs-fsrs` 退回方案，仅在官方模式初始化前使用

官方模式一旦初始化，如果 Python 的 `anki` 包缺失，程序会拒绝退回 `collection.db`。展示或修改另一份集合，等于静默偏离 Desktop 的数据。

## 快捷键

应用内按 `?` 看完整帮助。

| 界面 | 按键 |
|--------|------|
| 牌组列表 | `Enter` 学习 · `a` 新增 · `b` 浏览 · `y` 同步 · `s` 统计 · `o` 选项 · `n`/`r`/`d` 牌组增删改 · `q` 退出 |
| 学习 | `Space` 显示答案 · `1`–`4` 评分 · `m` 重听音频 · `Esc` 返回 |
| 新增/编辑 | `Tab` 切字段 · 编辑时 `Enter` 换行 · `Ctrl+o`/`Alt+o` 插图（yazi） · `Ctrl+s` 保存 · `Shift+D` 删除 · 新增时 `Enter` 保存 · `Esc` 取消 |
| 浏览 | `/` 搜索 · `Enter` 编辑 · `s` 挂起 |

## AnkiWeb 同步

在牌组浏览界面按 `y`。

| 按键 | 动作 |
|-----|------|
| F1 | 官方 Anki 同步登录，然后同步已初始化的集合 |
| **F5** | **常规双向同步**（集合 + 媒体） |
| **F6** | 仅媒体 |
| F2 | 完整下载 —— 替换本地集合，然后同步媒体 |
| F3 | 完整上传 —— 替换 AnkiWeb 集合，然后同步媒体 |
| F4 | 退出登录 |

Anki 目前只提供账号 / 密码的同步认证，没有浏览器 OAuth 接管。密码发给官方登录端点，本地只保存返回的 host key。

### 从旧版 anki-tui 安全迁移

旧版本会把同步过的笔记压成两个字段。**不要**带着旧的影子集合按 F3。

1. 先打开 Anki Desktop，确认笔记和模板都还正常。
2. 在 Desktop 里做一次单向 **上传到 AnkiWeb**，让确认无误的 Desktop 集合成为权威。
3. 启动这个版本，按 `y`，再用 `F1` 登录。
4. 按 `F2`，用一份干净的官方下载替掉旧的 TUI 影子集合。

只有成功打开的完整下载才会创建 `anki/.official-backend-v1` 标记。标记不存在时，自动同步和 F3 都会被封。检测到无标记的旧影子集合时，应用仍能进到牌组界面，但会封住数据操作，直到按 `y` 完成一次 F2 下载——避免误改那份无关的退回集合。

### 工作原理

- 应用数据目录下（`…/anki-tui/anki/`）存一份影子 `collection.anki2`，由 Anki 官方后端直接打开。
- 牌组操作、浏览、笔记编辑、调度、复习历史都改这份集合，中间没有有损导入导出。
- 登录后，已初始化的官方集合会在启动时和正常退出前自动同步。退出时的同步会实时显示集合 / 媒体进度，完成后关闭 TUI。
- **F5** 调的是与 Anki Desktop 相同的常规集合同步 API，后面接官方媒体同步。
- 同步动作在后台跑，进度和失败原因仍能看到。
- 如果 Anki 要求单向同步，F5 会提示改选 F2/F3，而不是自己猜方向。
- 媒体文件在 `…/anki-tui/anki/collection.media/`，索引是同目录的 `collection.media.db2`。

### 显示上限

调度、存储和展开后的卡片模板全走官方后端。学习界面会保留模板顺序、真彩色文本 / 背景、对齐、粗体 / 斜体 / 下划线 / 删除线、分隔线、多图、成组音频按钮。但终端终究做不了只属于浏览器的细节：精确字体与像素尺寸、圆角、CSS 动画、MathJax、任意卡片 JavaScript。
