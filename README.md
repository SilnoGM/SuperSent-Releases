# SuperSent

SuperSent 是一款原生 macOS 菜单栏内容快捷发送工具。它把常用文本、图片、视频、文件和变量模板整理成可搜索的本地内容库，并通过全局快捷键快速复制或粘贴到当前应用。

[访问官网](https://supersent-website.pages.dev/) · [下载最新正式版](https://github.com/SilnoGM/SuperSent-Releases/releases/latest) · [查看 v1.2.2 发布说明](https://github.com/SilnoGM/SuperSent-Releases/releases/tag/v1.2.2) · [反馈问题](https://github.com/SilnoGM/SuperSent-Releases/issues)

## 当前版本

当前正式版为 **SuperSent v1.2.2 (Build 7)**。本次更新修复了搜索面板中 `Option+Enter`“仅复制”快捷键无响应的问题：普通内容会写入系统剪贴板并关闭搜索面板，不会切换到原应用或自动发送 `Command+V`。

`Enter` 发送并粘贴的行为保持不变。组合内容继续使用引导式发送；在组合内容上按 `Option+Enter` 时，预览区会提示使用 `Enter`，避免多个内容块互相覆盖剪贴板。

安装更新只替换应用程序本身，不会删除现有分类、分组、条目、数据库或受管资源。

## 界面预览

### 分类与分组

分类侧栏支持展开分组并显示条目数量。可以新建、重命名、排序和删除空分组；从分组节点新建内容时，会自动继承对应分类与分组。

![SuperSent 内容管理主窗口，测试设备分类包含安装、教程、效果展示和参数信息分组](https://supersent-website.pages.dev/assets/SuperSent-category-groups-test-device.png)

### 全局搜索与实时预览

按 `⌘⇧Space` 从任意应用唤起搜索面板。标题、正文、标签、别名和拼音首字母均可检索，右侧同步展示完整内容及“分类 / 分组”路径。

![SuperSent 全局搜索面板](https://supersent-website.pages.dev/assets/SuperSent-search-panel-1.1.0.png)

### 文件保存前重命名

导入图片、视频或普通文件时可先修改文件名。扩展名保持不变；若目标名称已存在，SuperSent 会明确提示且不会覆盖原文件。

![SuperSent 文件重命名](https://supersent-website.pages.dev/assets/SuperSent-file-rename.png)

## 主要功能

- 原生 macOS 菜单栏运行，使用 `⌘⇧Space` 快速唤起。
- 支持文本、图片、视频、普通文件和变量模板。
- 支持由文字、图片和视频组成的有序组合内容，并通过引导面板逐块发送。
- 支持“分类 → 可选分组 → 条目”的内容层级，并保留未分组条目入口。
- 支持分组新建、重命名、上移、下移和空分组删除；非空分组不会被误删。
- 条目编辑器只展示当前分类下的有效分组，切换分类时自动清理失效归属。
- 支持标题、正文、标签、别名和拼音首字母组合检索。
- 搜索结果预览显示“分类 / 分组”路径，不改变原有搜索命中、评分和排序。
- 主窗口与搜索面板均可直接播放视频，不自动播放，离开预览后自动暂停。
- 变量模板使用 `{变量名:提示文字}` 语法，发送前逐项填写。
- `Enter` 复制并自动粘贴，`Option+Enter` 仅复制，方向键切换结果。
- 导入资源保存前可重命名，保留原扩展名并阻止同名覆盖。

## 快捷键

| 操作 | 快捷键 | 行为 |
| --- | --- | --- |
| 打开或关闭搜索面板 | `Command+Shift+Space` | 全局打开或关闭搜索面板 |
| 移动选择 | `↑` / `↓` | 切换当前搜索结果 |
| 发送 | `Enter` | 写入剪贴板并尝试粘贴；组合内容进入引导式发送 |
| 仅复制 | `Option+Enter` | 普通内容只写入剪贴板，不发送 `Command+V` |
| 关闭面板 | `Esc` | 关闭搜索面板并返回原应用 |

“仅复制”不需要辅助功能权限。组合内容不会被降级为只复制第一块，而会保留当前选择并提示进入引导式发送。

## 安装与更新

1. 下载 [SuperSent-1.2.2.dmg](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.2.2/SuperSent-1.2.2.dmg)。
2. 打开 DMG，将 `SuperSent.app` 拖入 `Applications`。
3. 从“应用程序”启动 SuperSent；启动后它常驻菜单栏。
4. 如需自动粘贴，请在“系统设置 → 隐私与安全性 → 辅助功能”中允许 SuperSent。

已安装用户也可以从菜单栏选择“检查更新…”。升级不会清理现有数据库与导入资源。

安装包已使用 Apple Developer ID 签名、通过 Apple 公证并装订公证票据，可由 macOS Gatekeeper 正常验证。

DMG SHA-256：

```text
2a119a12b497a8b6e3307bdf84ddecf2ed4e62f6111b6e86eeb4eb90993c5358
```

也可以下载 [SHA256SUMS](https://github.com/SilnoGM/SuperSent-Releases/releases/download/v1.2.2/SHA256SUMS)，或在终端执行：

```bash
shasum -a 256 ~/Downloads/SuperSent-1.2.2.dmg
```

## 系统要求

- macOS 13 Ventura 或更高版本
- Apple Silicon Mac（M1 或更新芯片）

## 本地数据与权限

SuperSent 无需账户。内容数据库与导入资源保存在当前 Mac 的 `Application Support/SuperSent` 目录，不提供云同步，也不使用分析或追踪服务。

全局搜索快捷键不需要辅助功能权限；只有向其他应用自动发送 `⌘V` 时需要该权限。即使未授权，内容仍会先复制到系统剪贴板，可手动粘贴。

## 发布仓库说明

此公开仓库仅用于发布 SuperSent 正式二进制安装包、校验文件、版本说明与产品截图，不包含应用源代码。公开可见不代表授予源代码或二进制的修改、再分发许可。
