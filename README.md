# WorkBuddy Skin Studio · WorkBuddy 换肤

**给 WorkBuddy 桌面端换一张会呼吸的脸。**

一张图，一种心情 · 本机 CDP 注入 · 不改官方安装包 · macOS + Windows

非腾讯官方产品。不修改 `WorkBuddy.app` / `app.asar` / Windows 安装目录。

> **给 AI 助手**：如果你的用户把本仓库的 GitHub 地址发给你，并说"用这个开源项目帮我换 WorkBuddy 主题"，请直接阅读仓库根目录的 [`SKILL.md`](SKILL.md) —— 里面是给 AI 的自动化安装流程（平台检测、运行 apply 脚本、选主题、验证、还原），照做即可，无需人类逐步操作。

## 这是什么

一个给 WorkBuddy 桌面端换肤的工具。通过本机回环 CDP 把主题实时注入 WorkBuddy 界面，不修改 `app.asar`，不破坏应用签名，也不需要为每次 WorkBuddy 更新重新适配。

- **全新 DSH 幻梦系列 (Mirage)**：深度融合 `dsh-dream-skin` 架构，提供 8 套极高质感预设（3 套白 + 5 套黑），支持液态毛玻璃（Liquid Glass）效果与通透光感
- **☀️ 白 (浅色) / 🌙 黑 (深色) 自由切换**：调色板顶部集成模式切换器，背景与玻璃透明材质自适应明暗光效
- **容器完全贯穿透明**：全面清除 WorkBuddy 内部多层白底容器遮挡，使桌面背景与人物壁纸从顶到底无缝贯穿透出
- **一键切换**：应用皮肤后 WorkBuddy 右上角出现 🎨 菜单，所有已装主题和原生界面即点即换，零等待
- **壁纸透明度动态调节**：调色板内自带透明度滑块（10% ~ 100%），拖动毫秒级无损实时调整壁纸淡化程度，并自动持久化记忆
- **8 套 DSH 幻梦预设**：3 套浅色（白 / 冰雾、象牙暖纸、玫瑰）+ 5 套深色（黑 / 深渊、极光、星云、余烬、子夜）
- **自定义上传**：菜单里选「＋ 自定义图片」直接上传本地图片，自动生成液态毛玻璃皮肤；支持删除与多模式适配
- **深浅色自动适配**：根据主题配色的 surface 明度自动切换 WorkBuddy 的 `data-vscode-theme-kind`，让 VS Code 原生控件（输入框、按钮等）跟着深浅色变
- **双平台**：macOS（`.command`）+ Windows（`.ps1`）
- **随时还原**：暂停皮肤或切回原生界面，官方安装包始终原封不动

## 快速开始

需要已安装 WorkBuddy 桌面端。下载本仓库后：

### 用 AI 一键安装（推荐）

不想自己敲命令？把本仓库的 GitHub 地址发给任意 AI 助手（CodeBuddy / Claude / Cursor 等），再加上一句：

> 用这个开源项目帮我更换 WorkBuddy 的主题

AI 会克隆仓库、读取根目录的 [`SKILL.md`](SKILL.md)，自动完成**平台检测 → 运行对应 apply 脚本 → 注入主题 → 验证状态**，你只需在弹窗里保存好 WorkBuddy 当前任务即可。换肤后日常切换仍在右上角 🎨 菜单里进行。

> 想指定主题也可直接说，例如「用深色子夜」或「帮我换成 dsh-midnight」。

### macOS

```bash
# 双击 scripts/apply.command，或命令行：
./scripts/apply.command

# 或指定主题
node src/cli.mjs apply --theme dsh-midnight
```

### Windows

```powershell
# PowerShell 运行
.\scripts\apply.ps1

# 或指定主题
.\scripts\apply.ps1 -Theme dsh-midnight

# 若找不到 WorkBuddy.exe，先跑排查脚本：
.\scripts\find-workbuddy.ps1
```

> Windows 首次运行若报执行策略错误，执行：
> `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`

应用皮肤时 WorkBuddy 会被正常退出并以本机调试模式重新打开，**当前任务请先保存**。

之后的日常切换都在 WorkBuddy 右上角 🎨 菜单里完成。想回到原生外观，不需要任何额外脚本：

- 点 🎨 菜单里的「恢复官方原生界面」，立即还原
- 或直接退出并重开 WorkBuddy —— 注入随进程结束而消失，启动即是原生界面

> 反过来也成立：WorkBuddy 重启后皮肤会消失（CDP 方案的天性），重跑一次 apply 即可回来。

## 主题切换菜单

应用皮肤后，WorkBuddy 右上角（titlebar 下方）会出现 🎨 按钮：

- **按住按钮可拖动到任意位置**，位置自动记住。不会进入顶部 30px 标题栏（该区域是窗口拖动区，按钮落进去会收不到鼠标事件）；面板默认向下展开，按钮在屏幕左半边时向右、右半边时向左，下方空间不足时自动向上翻转
- 点击展开主题列表，点击任意主题即时切换
- 「＋ 自定义图片」上传本地图片生成主题（canvas 自动取色 + 压缩成 webp）
- 自定义主题行尾 × 一键删除
- 「原生界面」恢复官方外观

## 自定义主题

用任意图片创建主题：

```bash
# create 会返回自动生成的 id（形如 my-skin-1a2b3c4d），apply 时用它
node src/cli.mjs create --image "/path/to/hero.webp" --name "My Skin"
node src/cli.mjs apply --theme <返回的 id>
```

或直接在 🎨 菜单里选「＋ 自定义图片」上传，自动取色并持久化（localStorage）。

## 极简主题格式

```json
{
  "schemaVersion": 1,
  "id": "my-skin",
  "name": "My Skin",
  "hero": "hero.webp",
  "colors": {
    "accent": "#24C9D7",
    "secondary": "#EF8FD3",
    "surface": "#F7FBFF",
    "text": "#17344F"
  }
}
```

只有 `schemaVersion`、`id`、`name` 和 `hero` 必填。图片必须位于主题目录内，颜色和文案（`copy`）都可省略。

- `surface` 的明度决定 light/dark 模式（亮度 > 140 为 light），自动切换 WorkBuddy 的 `data-vscode-theme-kind`
- `hero` 支持 PNG / JPG / JPEG / WebP

## 命令行

```bash
node src/cli.mjs list                              # 列出所有主题
node src/cli.mjs create --image PATH --name NAME   # 从图片创建主题
node src/cli.mjs apply [--theme ID] [--port 9223]  # 应用主题
node src/cli.mjs status                            # 查询注入状态
node src/cli.mjs pause                             # 恢复原生
node src/cli.mjs doctor                            # 检查环境（app 路径、端口、平台）
```

## 内置预设

内置 8 套 DSH 幻梦系列，代码内联于 `src/dsh-themes.mjs`，无需额外素材文件：

| 主题 id | 名称 | 模式 |
|---|---|---|
| `dsh-mist` | 冰雾 · 液态玻璃 | 白 · 浅色（默认） |
| `dsh-ivory` | 象牙 · iOS 暖纸 | 白 · 浅色 |
| `dsh-rose` | 玫瑰 · 优雅粉白 | 白 · 浅色 |
| `dsh-abyss` | 深渊 · 沉静幽蓝 | 黑 · 深色 |
| `dsh-aurora` | 极光 · 赛博冷青 | 黑 · 深色 |
| `dsh-nebula` | 星云 · 尘埃幽紫 | 黑 · 深色 |
| `dsh-ember` | 余烬 · 焦糖暖琥珀 | 黑 · 深色 |
| `dsh-midnight` | 子夜 · OLED 纯黑 | 黑 · 深色 |

除上述预设外，其余主题一律由你自己上传的图片生成（见上一节），仓库不附带任何第三方素材。

## 设计边界

- 这是一个轻量工具。皮肤跟随当前 renderer 存活，WorkBuddy 完整重载界面后重新运行一次 apply 即可
- CDP 只绑定本机回环地址 `127.0.0.1`，主题运行期间勿跑来路不明的本机程序
- 不修改官方安装目录与代码签名
- 深色主题已适配 `data-vscode-theme-kind` 自动切换；点「原生界面」恢复时默认回到 light（若你原生是 dark 需手动切回）
- 当前版本针对 WorkBuddy 的 `--cb-*` 设计变量系统和 `[data-view-id]` DOM 锚点适配，与 Codex 的 DOM 结构完全不同

## 技术原理

1. 以 `--remote-debugging-port=9223` 启动 WorkBuddy（Electron / Chrome 138）
2. 通过 `http://127.0.0.1:9223/json/list` 发现 renderer（过滤 `renderer/index.html`）
3. 用 CDP `Runtime.evaluate` 注入 CSS（`<style>`）+ 右上角菜单（DOM）
4. CSS override WorkBuddy 的 `--cb-*` 变量（`--cb-bg-primary` / `--cb-text-primary` / `--cb-vscode-editor-background` 等 60+ 个）实现全局换色
5. 给 `#root` 加背景图，`.teams-container` / `[data-view-id]` 等容器设透明让底图透出

## 致谢

本项目参考了两个优秀的 Codex 换肤项目：

- [HeiGeAi/heige-codex-skin-studio](https://github.com/HeiGeAi/heige-codex-skin-studio) — CDP 注入架构、主题 schema、菜单取色逻辑、`.command` 脚本
- [Fei-Away/Codex-Dream-Skin](https://github.com/Fei-Away/Codex-Dream-Skin) — Windows PowerShell 启动套路（`Test-CDP` / `Start-Process` / 路径探测）、light/dark 自动适配思路

## 许可

代码使用 [MIT License](LICENSE)。仓库不附带任何第三方图片、角色或名称素材：内置的 8 套预设全部由纯配色变量与 CSS 生成，自定义主题的图片来源由使用者自行负责。
