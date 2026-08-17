# SuperSent

SuperSent 是一款原生 macOS 菜单栏内容快捷发送工具。它把常用文本、图片、视频、文件和变量模板整理成可搜索的本地内容库，并通过全局快捷键快速复制或粘贴到当前应用。

[下载最新正式版](https://github.com/SilnoGM/SuperSent-Releases/releases/latest) · [查看 1.0.1 发布说明](https://github.com/SilnoGM/SuperSent-Releases/releases/tag/v1.0.1) · [反馈问题](https://github.com/SilnoGM/SuperSent-Releases/issues)

## 当前版本

SuperSent 1.0.1 修复了全新安装、空内容库以及删除最后一条内容后无法新建条目的问题。现有本地内容无需迁移，可直接覆盖安装升级。

## 界面预览

### 内容管理主窗口

按分类管理常用内容，在同一窗口中完成检索、新建、编辑、标签与别名维护，并查看使用次数。

![SuperSent 内容管理主窗口](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.0.1/SuperSent-main-window.png)

### 全局搜索与实时预览

按 `⌘⇧Space` 从任意应用唤起搜索面板。标题、正文、标签、别名和拼音缩写均可检索，右侧同步展示完整预览。

![SuperSent 全局搜索面板](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.0.1/SuperSent-search-panel.png)

### 文件保存前重命名

导入图片、视频或普通文件时可先修改文件名。扩展名保持不变；若目标名称已存在，SuperSent 会明确提示且不会覆盖原文件。

![SuperSent 文件重命名](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.0.1/SuperSent-file-rename.png)

## 主要功能

- 原生菜单栏运行，使用 `⌘⇧Space` 快速唤起。
- 支持文本、图片、视频、普通文件和变量模板。
- 支持标题、正文、标签、别名和拼音首字母组合检索。
- 主窗口与搜索面板均可直接播放视频，不自动播放，离开预览后自动暂停。
- 变量模板使用 `{变量名:提示文字}` 语法，发送前逐项填写。
- `Enter` 复制并自动粘贴，`Option + Enter` 仅复制，方向键切换结果。
- 导入资源保存前可重命名，保留原扩展名并阻止同名覆盖。
- 按分类、标签、别名和使用次数组织本地内容。

## 安装

1. 从 [Releases](https://github.com/SilnoGM/SuperSent-Releases/releases/latest) 下载 `SuperSent-1.0.1.dmg`。
2. 打开 DMG，将 `SuperSent.app` 拖入 `Applications`。
3. 从“应用程序”启动 SuperSent；启动后它常驻菜单栏。
4. 如需自动粘贴，请在“系统设置 → 隐私与安全性 → 辅助功能”中允许 SuperSent。

安装包已使用 Apple Developer ID 签名、通过 Apple 公证并装订公证票据，可由 macOS Gatekeeper 正常验证。

## 系统要求

- macOS 13 Ventura 或更高版本
- Apple Silicon Mac（M1 或更新芯片）

## 本地数据与权限

SuperSent 1.0.1 无需账户。内容数据库与导入资源保存在当前 Mac 的 Application Support 目录，不提供云同步。全局搜索快捷键不需要辅助功能权限；只有向其他应用自动发送 `⌘V` 时需要该权限。即使未授权，内容仍会先复制到系统剪贴板，可手动粘贴。

## 发行说明

此公开仓库仅用于 SuperSent 正式二进制安装包、校验文件、版本说明与截图展示，不包含应用源代码。公开可见不代表授予源代码或二进制的修改、再分发许可。
