# LumaNX 0.5.3

This fork build merges upstream LumaNX through `be557235` (including all 0.5.1–0.5.2 features and nxnative `9f59267`) while preserving all local customizations:

- **macOS Dock game icon and title.** Launches games through a per-game `.app` bundle with `DM_GAME_ICON`, supporting both custom covers (`cover-custom.jpg`) and library covers (`cover.jpg`), and refreshes `dmhost` in place without rebuilding shaders when possible.
- **Relative cover path & worker pipe reliability.** Preserves relative cover path resolution in the SwiftUI library views and the worker exit flush window.
- **Upstream 0.5.2 + nxnative `9f59267`.** Includes custom game covers (#84), reliable task pause/cancel after Python launcher `exec` (#85), installer DMG size optimization (#83), independent NUP installs, storage report, cache GC, and the latest tested nxnative snapshot (`9f59267`).

## Installation

Download **LumaNX-0.5.3-arm64.dmg** on Apple Silicon with macOS 26 or later. Quit LumaNX and any active tasks before replacing the app.

The app uses ad-hoc signing and is distributed without notarization. Preparing games requires full Xcode with Metal. IPA export also requires the iOS platform and XcodeGen.

---

## 中文说明

此 fork 版本合并了上游 LumaNX 至 `be557235`（包含 0.5.1–0.5.2 全部功能及最新实测 nxnative `9f59267`），并完整保留本地自定义功能：

- **macOS Dock 游戏图标与游戏名。** 通过独立 `.app` 封装与 `DM_GAME_ICON` 在 Dock 中显示游戏名称和封面，优先支持上游新增的自定义封面（`cover-custom.jpg`）并兼容默认封面（`cover.jpg`），支持在不重编译着色器的情况下原地刷新 `dmhost`。
- **相对封面路径与 Worker 退出管道稳定。** 保留游戏库视图中的相对封面路径解析以及 Worker 退出前的管道缓冲等待。
- **上游 0.5.2 及最新引擎同步（nxnative `9f59267`）。** 包含右键自定义游戏封面（#84）、修复任务暂停与取消失效（#85）、安装包体积优化超 60%（#83）、独立 NUP 安装、存储空间统计与缓存清理等全部上游更新。

下载 **LumaNX-0.5.3-arm64.dmg**（需要 Apple Silicon 和 macOS 26 或更新版本）。替换前请退出旧版璃游和正在执行的任务。

安装包使用临时签名，尚未公证。准备游戏需要完整 Xcode 与 Metal，导出 IPA 另需 iOS 平台和 XcodeGen。
