# SuperSent

SuperSent 是一款面向 macOS 与 Windows 的本地内容快捷发送工具。它把常用文本、图片、视频、文件和变量模板整理成可搜索的内容库，并通过全局快捷键快速复制或粘贴到当前应用。

[访问官网](https://supersent-website.pages.dev/) · [下载最新正式版](https://github.com/SilnoGM/SuperSent-Releases/releases/latest) · [查看 v1.3.0 发布说明](https://github.com/SilnoGM/SuperSent-Releases/releases/tag/v1.3.0) · [反馈问题](https://github.com/SilnoGM/SuperSent-Releases/issues)

## 当前版本

当前正式版为 **SuperSent v1.3.0**：macOS Build 9，Windows Build 2。

SuperSent v1.3.0 是首个 macOS 与 Windows 使用同一产品版本号的双平台候选版本。两个客户端共享内容管理与快捷搜索理念，但使用独立的本地数据目录、构建号、安装资产和应用内更新 feed。

## 下载与安装

### macOS

1. 下载 [SuperSent-1.3.0.dmg](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.3.0/SuperSent-1.3.0.dmg)。
2. 打开 DMG，将 `SuperSent.app` 拖入 `Applications`。
3. 从“应用程序”启动；如需自动粘贴，再按系统提示授予辅助功能权限。

macOS 安装包已使用 Apple Developer ID 签名、通过 Apple 公证并装订公证票据。

DMG SHA-256：

```text
f57362a7eafe7f88a902e6d020dc8dda592224eeecd7ec9531e63192a90334ad
```

### Windows

- 推荐安装：[SuperSent-1.3.0-windows-x64-Setup.exe](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.3.0/SuperSent-1.3.0-windows-x64-Setup.exe)
- 便携包：[SuperSent-1.3.0-windows-x64-Portable.zip](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.3.0/SuperSent-1.3.0-windows-x64-Portable.zip)

Windows 安装包当前未进行代码签名。首次运行时，Windows 可能显示 SmartScreen 或“未知发布者”提示；请只从本仓库下载，并在运行前核对 SHA-256。SHA-256 可以证明下载文件与发布文件一致，但不能证明发布者身份。

Setup SHA-256：

```text
eb701703305ba16c075e7ee0d13b4deedaf3ff38a2b90e1349da67f5fbd4bb89
```

Portable SHA-256：

```text
582143cc16d2024723eb56fc3416bd896d39853693db70162787164f877b2dad
```

完整校验列表见 [SHA256SUMS](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.3.0/SHA256SUMS)。Windows 用户也可以执行：

```powershell
Get-FileHash "$HOME\Downloads\SuperSent-1.3.0-windows-x64-Setup.exe" -Algorithm SHA256
```

## 主要功能

- 支持文本、图片、视频、普通文件、变量模板和组合内容。
- 支持“分类 → 可选分组 → 条目”的内容层级与全局搜索。
- 支持标题、正文、标签、别名、多关键词 AND、中文拼音与首字母检索。
- `Enter` 复制并尝试自动粘贴，平台对应的仅复制快捷键不会向前台应用发送粘贴操作。
- 用户数据与导入资源仅保存在本机，不要求账户或云端同步。

## 更新与平台隔离

- macOS 使用签名 Sparkle appcast，只接收 macOS 更新说明和 Apple 安装资产。
- Windows 使用 Velopack `win-x64` channel，只接收 Windows 更新说明和 Windows x64 资产。
- 两个平台共享同一个产品版本号，但各自维护独立内部 Build，不读取、迁移或关联另一系统的数据。

## 系统要求

- macOS 13 Ventura 或更高版本，Apple Silicon Mac（M1 或更新芯片）
- Windows 10 20H2（Build 19042）或更高版本，x64 系统

## 本地数据与权限

SuperSent 无需账户，也不使用分析或追踪服务。macOS 数据保存在 `~/Library/Application Support/SuperSent`；Windows 首次启动时由用户选择独立数据目录，配置只记录在当前 Windows 用户的 `%APPDATA%\SuperSent` 下。两个系统的数据彼此独立，不进行自动迁移。

全局搜索快捷键本身不要求读取另一平台的数据。只有向其他应用自动粘贴时，系统可能要求相应的自动化或辅助功能权限；即使未授权，内容仍会先复制到系统剪贴板，可手动粘贴。

## 发布仓库说明

此公开仓库仅用于发布 SuperSent 正式二进制安装包、更新资产、校验文件、版本说明与产品截图，不包含应用源代码。公开可见不代表授予源代码或二进制的修改、再分发许可。
