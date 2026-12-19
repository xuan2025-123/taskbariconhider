# TaskbarIconHider — 任务栏图标收纳工具

一个轻量的 Windows 任务栏图标收纳工具（单文件 EXE，零外部依赖）。

**作者：Xuanhhx** · 仓库：https://github.com/xuanhhx/taskbariconhider

## 功能

- 隐藏/恢复其它程序的任务栏图标（按 PID、进程名或窗口标题）
- 图形界面：窗口列表、隐藏/恢复选中或输入项、「持续保持隐藏」定时任务
- 命令行：`--list`、`--hide`、`--restore`、`--keep` 等
- **23 个 BCP 47 语言/地区变体**：zh-CN、zh-TW、en-US、en-GB、es-ES、es-419、
  pt-PT、pt-BR、fr-FR、fr-CA、de-DE、de-CH、ja-JP、ru-RU、ar-SA（RTL）、
  id-ID、ms-MY、ko-KR、it-IT、nl-NL、nl-BE、vi-VN、pl-PL
- 菜单栏「语言 / 关于」，跟随系统 / `--lang=TAG` / 配置与注册表持久化
- 版本资源含 22 组语言块，About 对话框含作者署名与可点击仓库链接

## 下载

| 版本 | 说明 | 直链 |
|---|---|---|
| v2.0.0 | **多语言增强版**（原生 C++ 重写，1.2MB） | [TaskbarIconHider_v2.0.0_multilang.exe](https://github.com/xuanhhx/taskbariconhider/releases/download/v2.0.0/TaskbarIconHider_v2.0.0_multilang.exe) |
| v1.1.0 | 注入自绘图标版（399 KB） | [TaskbarIconHider_v1.1.0_icon.exe](https://github.com/xuanhhx/taskbariconhider/releases/download/v1.1.0/TaskbarIconHider_v1.1.0_icon.exe) |
| v1.0.0 | 原版（36 KB，系统默认图标） | [TaskbarIconHider_v1.0.0_original.exe](https://github.com/xuanhhx/taskbariconhider/releases/download/v1.0.0/TaskbarIconHider_v1.0.0_original.exe) |

旧版本均可在 [Releases](../../releases) 页面下载。

## 图标资产

v1.x 为无源码第三方可执行文件，本仓库收录其图标资产与图标注入脚本：

| 文件 | 说明 |
|---|---|
| `taskbariconhider.ico` | 自绘图标（窗口 + 任务栏 + 隐藏斜线，7 尺寸） |
| `taskbariconhider_preview.png` | 图标预览 |
| `ico_taskbariconhider.py` | 图标生成脚本 |
| `taskbariconhider_icon_pack.py` | 图标注入脚本 |

v2.0.0 多语言版源码见总仓库 [weo/TaskbarIconHider](https://github.com/xuanhhx/weo/tree/main/TaskbarIconHider)。
