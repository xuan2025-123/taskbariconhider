# TaskbarIconHider — 任务栏图标收纳工具

一个轻量的 Windows 任务栏图标收纳工具（单文件 EXE）。

## 最新版下载（按编程语言分类）

下表为本仓库各产品的最新版下载直链。每个发布页都保留了历史版本，点击「发布页」可下载旧版。

### 无源码单文件（图标注入版）

| 工具 | 最新版 | 下载 | 发布页 |
|---|---|---|---|
| TaskbarIconHider v1.1.0 | v1.1.0 | [TaskbarIconHider_v1.1.0_icon.exe](https://github.com/xuanhhx/taskbariconhider/releases/download/v1.1.0/TaskbarIconHider_v1.1.0_icon.exe) | [releases](https://github.com/xuanhhx/taskbariconhider/releases) |

> 全仓库、全语言的最新版汇总见 [weo 仓库 README](https://github.com/xuanhhx/weo#最新版下载按编程语言分类)。

## 说明

该工具为无源码的第三方可执行文件，本仓库收录其图标资产与图标注入脚本：

| 文件 | 说明 |
|---|---|
| `taskbariconhider.ico` | 自绘图标（窗口 + 任务栏 + 隐藏斜线，7 尺寸） |
| `taskbariconhider_preview.png` | 图标预览 |
| `ico_taskbariconhider.py` | 图标生成脚本 |
| `taskbariconhider_icon_pack.py` | 图标注入脚本：注入图标并修复窗口/托盘图标加载 |

可执行文件请从本仓库的 [Releases](../../releases) 页面下载。

## 版本

- **v1.0.0**：原版（36 KB，系统默认图标）
- **v1.1.0**：注入自绘图标版（399 KB）
