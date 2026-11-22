# GitHub issue 草稿

目标仓库：`Xc1Ym/LumaNX`。创建权限当前不可用：GitHub 插件返回 403 `Resource not accessible by integration`；本机没有 `gh` CLI。以下正文尚未发布到 GitHub。

## 已修复：Dock 中游戏进程显示 exec 默认图标

### 问题

macOS 启动已管理游戏后，Dock 中独立游戏进程显示 `exec` 默认图标，没有显示游戏封面。即使应用传入了游戏图片，旧版 dmhost 仍可能显示默认图标。

### 处理方案

- 在宿主切换到 `NSApplicationActivationPolicyRegular` 后再设置 `NSApp.applicationIconImage`，避免 Dock 注册时重置图标。
- 增加 `game-icon-v2` 宿主特征标记。
- Worker 对已存在的兼容 runtime 只重建 dmhost；替换前核对游戏版本、shader chain 和引擎源码 allowlist，验证签名后原子替换并更新 runtime manifest。不重建游戏模块和 shader；失败时保留旧宿主并继续启动游戏。

### 验证结果

- Ocarina runtime 完成 host-only 更新，manifest 为 `game-icon-v2`，dmhost SHA256：`e800963e43635df3bb1d8bf0d43dd1c14a96b409519c77e915aa07ef0975631f`；代码签名验证通过。
- 实际启动后，macOS Dock 显示 Zelda 游戏封面。截图：`/tmp/lumanx-dock-screen-v2.png`。
- `tests/test_worker.py` 32/32，`tests/test_engine_sync.py` 16/16。
- 修复提交：`ec3c7c531cf9969e0cde48317ee0795646259760`。

状态建议：issue 创建后直接标记已完成并关闭。

## 待验收：Switch 2 游戏库封面缺失

### 问题

用户报告 Switch 2 游戏在 `/Applications/LumaNX.app` 中仍没有图标。封面路径可能是 `games/<TitleID>/cover.jpg` 这样的相对路径；若 SwiftUI 按进程工作目录解析，文件存在也无法加载。

### 处理方案

- 相对封面路径基于当前游戏库根目录 `store.libraryURL` 解析，绝对路径保持兼容。
- 核对 catalog/import 输出与 UI 使用同一游戏库根目录。
- 新版安装后用 Bananza 等 Switch 2 游戏验证列表卡片和详情图；覆盖相对路径、绝对路径和无封面三种情况。

### 当前验证结果

- 源码修复已在提交 `ec3c7c531cf9969e0cde48317ee0795646259760`。
- 本轮路径相关源码和 Worker 测试组通过（32/32、16/16、15/15）。但未在 `/Applications/LumaNX.app` 上复验 Switch 2 封面 UI，故保持待验收。

### 验收标准

安装版中多个 Switch 2 游戏的列表与详情均正确显示封面；缺少图片时仍显示合理占位图。

## 待端到端验证：Skyward Sword HD v1.0.0 派生配置失败

### 问题

游戏 `01002DA013484000`（The Legend of Zelda: Skyward Sword HD）只有 v1.0.0 本体。Worker 检查派生版本能力时，把引擎接口 `refine_after_rewrite` 当成必需函数；当前捆绑引擎并不提供该可选接口，导致版本派生能力被错误拒绝。nxnative 上游 #928 说明存在从注册配置派生 v1.0.0 的路径，但不等于 LumaNX Worker 全流程已通过。

### 处理方案

- 能力检查只要求派生流程实际依赖的接口，不把 `refine_after_rewrite` 作为准入条件。
- 对现有 v1.0.0 版本端到端验证版本匹配、配置派生、准备/构建及启动。
- 校验版本 ID，并确认现有 v1.0.1 适配路径无回归。

### 当前验证结果

- 代码已进入提交 `ec3c7c531cf9969e0cde48317ee0795646259760`。
- `tests/test_derived_profiles.py` 15/15 通过。
- 本轮未执行完整 v0 游戏构建和实际启动，故不能宣称问题已完全解决。

### 验收标准

从安装版为用户的 v1.0.0 游戏完成准备并成功启动，同时现有 v1.0.1 配置仍通过。

## 未修复：Ocarina of Time v131072 Metal GPU 崩溃

### 问题

游戏 `0400486024DEC000`（The Legend of Zelda: Ocarina of Time，v131072）运行后触发 macOS “The GPU stopped running” 弹窗。系统停止游戏 GPU 工作并退出。用户日志记录 Metal command queue/GPU 访问错误。该问题发生在游戏运行期间，与 Dock 图标修复和 launcher 准备结果分开跟踪。

### 上游线索

nxnative 有相似问题报告：[ #3198 ](https://github.com/seedds/nxnative/issues/3198)、[ #3164 ](https://github.com/seedds/nxnative/issues/3164)。尚未确认其修复是否覆盖本设备、游戏版本和当前捆绑 revision。

### 处理方案

- 记录精简诊断数据：nxnative revision、macOS/芯片、首个 Metal 错误、发生场景和退出码；避免附带用户私密数据。
- 对照上游修复提交及 release，确定当前捆绑版本是否已包含修复；必要时升级到已验证的 revision。
- 在相同设备及游戏版本下重跑相同场景；若仍失败，再整理最小复现与删减日志供上游调查。

### 当前验证结果

- 提交 `ec3c7c531cf9969e0cde48317ee0795646259760` 不包含 GPU 修复。
- 本轮没有重新运行到崩溃场景；根据用户提供的崩溃截图，此问题仍未解决。上游存在相似报告不能代替复测。

### 验收标准

同一设备及游戏版本下完成用户指定的复现流程，不再发生 GPU access revoked，并稳定运行。
