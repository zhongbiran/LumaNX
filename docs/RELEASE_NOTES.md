# LumaNX 0.4.8

This fork build bundles nxnative `7fa0cf6` and includes the DLC preparation, shader progress, and macOS Dock fixes from the merged repair branch. It is available for retesting the GPU address fault and access revocation in The Legend of Zelda: Ocarina of Time (`0400486024DEC000`). nxnative fixed related Metal 4 resource lifetime bugs in [#1810](https://github.com/seedds/nxnative/issues/1810). The original M1 Pro failure still needs a retest.

Install **LumaNX-0.4.8-arm64.dmg** on Apple Silicon with macOS 26 or newer. Quit the existing app and active tasks first. Open the new app, select the bundled engine, and prepare Ocarina of Time again so it uses the new runtime and shader artifacts. Load the original save and repeat the route that failed. The first lines of the new game log identify the shader chain.

The app uses ad-hoc signing and is distributed without notarization.

## 中文说明

此 fork 版本内置 nxnative `7fa0cf6`，包含合并后的 DLC 准备、着色器进度和 macOS Dock 修复，用于复测《塞尔达传说 时之笛》（`0400486024DEC000`）运行中的 GPU 地址错误和权限撤销。nxnative [#1810](https://github.com/seedds/nxnative/issues/1810) 已修复一类 Metal 4 资源生命周期问题，原 M1 Pro 上的故障仍需复测。

**LumaNX-0.4.8-arm64.dmg** 需要 Apple Silicon 和 macOS 26 或更新版本。退出旧版和正在运行的任务后安装新版，在设置中选择内置引擎，再对《时之笛》执行一次**准备游戏**。用原存档走一遍之前崩溃的路线。新游戏日志的开头会记录着色器链。

安装包使用临时签名，尚未公证。
