# LN-2026-11-22 · 交付与流程复盘

## 交付

- 修复游戏封面相对路径解析：catalog/import 侧可能给出 `games/<TitleID>/cover.jpg`，SwiftUI 现在基于当前游戏库解析；绝对路径继续兼容。修改：`Sources/LumaNX/Views.swift`。
- 解包目录 artwork 的合成导入验证在隔离 Worker worktree 中完成，5/5 通过；其余 Worker diff 已审阅后丢弃，没有合入临时 extraction 方案。
- 生成本地测试候选包：`release/local-preview/LumaNX-0.4.4-arm64.dmg`，SHA256 `2548d4ea4c7d9aa60c0c96657f540cc0ed9b32b6df20d9b206d44c18a55c6b96`。DMG checksum 和 App 深层签名均通过。未提升版本或发布正式 GitHub Release。
- 用户级 work team 启动器 `~/.codex/agent-team/scripts/run-role.py` 现每 30 秒显示角色、模型、elapsed/limit、PID 和日志路径；完成时报告 CLI 回传的 token 用量，已返回 plan/quota 文案时明确标记。Python `py_compile` 通过。服务端没有提供的实时 token 消耗不能推测。
- 按用户要求写入持久记忆：delegation 必须有可见进度/模型/额度信息；代码改动后主动完成适当验证与打包，清楚交付可测试物；部分完成要给完整状态与下一步。

## 验收

- Cover fixture：隔离 worktree 的 `python3 -m unittest tests.test_artwork` 5/5 通过。
- Swift：生产构建通过；复用构建后 `swift test --skip-build` 80/80 通过。并发首次测试曾报告 1 项失败，重跑无构建后全绿。
- NUP tests 未执行成功：系统 Python 缺 `compression.zstd` 和 `backports.zstd`。
- DMG：`hdiutil verify` checksum VALID；`codesign --verify --deep --strict` 成功；Info.plist 图标为 `LumaNX.icns`。
- 未在用户设备实测 Switch 2 封面显示。

## Switch 1 启动诊断

用户提供的 Ocarina of Time NUP v131072 日志显示：日志在约 483 秒管线预热后进入游戏，帧数到约 5306 出现连续 `MTL4CommandQueueErrorDomain Code=1`，随后 `GPU access revoked`，host 明确报告 GPU 不再执行进程任务并退出。分类为「运行后 GPU hang」，非启动器未拉起。对应 nxnative 上游 Issue #1788/#1830；暂不声称修复，需将应用捆绑 revision 与其修复构建核对并做设备复测。

## 团队可靠性观测

- Explorer：Pi DeepSeek 免费路由，90 秒时限超时，无有用输出。
- MiniMax Worker：MiniMax-M3.1-Flash，20 分钟超时。CLI 事后返回约 5.03M token（4.77M cache read），未提前显示用量/plan quota 告警，造成信息不对等；留下部分 diff，其中一部分与真实运行路径不符。主会话逐段审查并复用可验证的解包目录 artwork 实现，避免保留修改源哈希的错误方案。
- 主执行会话完成 SwiftUI 相对 cover 路径修复、测试、candidate packaging。用户级 launcher 不支持 Planner 角色入口，也不显示运行进度；已补进度和回传 usage/quota 记录能力。
- 仍无法读取用户指出的 MiniMax 会话 `mvs_b67e9831a55f45a990893dfb2e580fe4` 内容；没有假称续做。

## 遗留

- 请用户安装 candidate DMG 后验证 Switch 2 列表封面；如“exec icon”指除游戏列表/详情封面以外的界面元素，请指出实际位置。
- Switch 1 的 GPU hang 需要更换/核验 nxnative revision，且须在用户设备重现验证。
- MiniMax 对话交接内容需有可读摘要才能继续未完成任务。

## 用户复测与流程修订（2026-11-22）

- 用户再次复测后确认，Ocarina of Time 仍因 Metal GPU hang 退出，Dock 显示 `exec`。本机最新日志多次记录 GPU 地址错误或 command-buffer hang，随后 GPU access revoked。上游 nxnative 的 #1326 仍开放且有 2026-11-22 新复现；未发现可验证的根因修复。此项仍未修复。
- 之前实现的 `DM_GAME_ICON` 代码已经在安装版 Worker 和源码宿主中，但当前 Ocarina runtime 的 `dmhost` 是旧版本，Dock 图标因此仍为 `exec`。已通过 `/Applications/LumaNX.app` Worker 启动 Ocarina 重新准备以更新旧宿主。任务 `c445acbc-b158-4a69-b2ae-801832a5f578` 在约 35 分钟后取消，停在 Metal 着色器编译阶段；任务记录为 `cancelled`，旧运行版本和存档保留。该阶段预计约 65 分钟，且无可复用着色器缓存。取消后 Worker PID 已退出；未验证所有 OS 后台服务状态以外的图标效果，因此 Dock 图标修复仍未验收。
- 本轮中断诊断读取了 OpenAI 官方 `openai-docs`、项目 `code-team` 和 `superpowers:systematic-debugging`。使用网页搜索，未调用 GitHub 插件或 MiniMax CLI；桌面自动化接口两次超时。此前派遣了 Explorer、Planner、两位 Coder 和一次只读复核，其中 Explorer 使用了普通内置角色，绕过 `team-explorer`。此安排不符合用户要求的角色路由，并放大了上下文和模型调用量。
- 用量面板截图显示 348 次 Luna 请求、46.7M token（面板金额 $0.57），66 次 Sol 请求、8.41M token（$1.46），2 次 Astra 请求、255K token（$1.06）。54.3M 是缓存命中。无法从截图把订阅五小时额度的 40% 精确归到某个模型。
- 更新了 `/Users/biranzhong/.codex/AGENTS.md` 和 Agent Team 的全局规则，要求短回答、限额回退、原生角色名派遣、单进程构建监控，以及实质任务的 Graduate 总结。简单问答不启动额外 agent。
- 防止重演：仅改 Dock 图标时先确认运行宿主更新是否能独立于着色器构建；若不能，先检查着色器缓存和构建耗时，再启动全量游戏准备。长任务开始前告知阶段与估时，取消后检查父子进程均退出。GPU hang 单列为 nxnative 未解决问题，不把 Dock 修复或准备成功当作 GPU 修复。

## 本轮跟进

- 取消构建的状态文件显示 `cancelled`，结束时间与开始时间相差约 35 分钟；当前没有对应 Worker PID。旧 runtime 未被替换，Dock 游戏图标仍未验证。
- 规则已补充：先检查缓存和预估；小 UI 改动不默认触发全量游戏着色器构建；长任务开始前告知进度和估时，并确认取消后子进程退出。
- 回答风格规则已改为先结论、短句、日常用语，最多三项重点；简单问答不附总结或流程。

## Dock 图标修复与问题跟踪（2026-11-22）

- Dock 根因：独立游戏进程先设置 `NSApp.applicationIconImage`，之后才切换为 `NSApplicationActivationPolicyRegular`；激活 Dock app 时图标被系统重置为 exec。现调整为激活后再设置封面，并把宿主能力标记升为 `game-icon-v2`。
- 旧 runtime 更新：Worker 仅在游戏版本、shader chain 和引擎源码 allowlist 均匹配时重建 dmhost；签名成功后原子替换宿主并更新 manifest。着色器与游戏 modules 保持不变；更新失败会保留旧宿主并继续启动游戏。Ocarina 当前 runtime 的 SHA256 为 `e800963e43635df3bb1d8bf0d43dd1c14a96b409519c77e915aa07ef0975631f`，manifest 标记 `game-icon-v2`，codesign 验证通过。
- 实机观察：打开 Ocarina 后 macOS Dock 实际显示 Zelda 游戏封面图标，截图留在 `/tmp/lumanx-dock-screen-v2.png`。只更新了 dmhost，没有重建 shaders/modules。
- Switch2 封面路径改为相对当前游戏库解析；自动化测试覆盖路径解析，但本轮未在 `/Applications/LumaNX.app` UI 再次确认 Bananza 等游戏封面。
- Skyward Sword HD (`01002DA013484000`) 派生配置不再把 `refine_after_rewrite` 作为必需能力；配置测试通过，但完整 v0 构建和实际启动尚未执行，故问题未宣告解决。
- Ocarina (`0400486024DEC000`, v131072) GPU 错误仍未修复。已有日志/崩溃画面显示 Metal GPU 停止执行并由 macOS 终止游戏；这是 nxnative 运行问题，不是 Dock 修复的验收项。上游已有相似 GPU hang 报告 #3198、#3164，仍需对照实际修复版本及设备复测。
- 本轮测试：`tests/test_worker.py` 32/32、`tests/test_engine_sync.py` 16/16、`tests/test_derived_profiles.py` 15/15；`git diff --check` 通过。
- 代码提交：`ec3c7c531cf9969e0cde48317ee0795646259760`。GitHub 插件可以查询，但创建 issue 均返回 403（integration 无写权限）；本机未安装 `gh` CLI，所以 issue 尚未进入远程仓库。四份完整 issue 草稿在 `doc/codeplan/LN-2026-11-22-issue-drafts.md`。
- 未执行完整游戏构建，也未生成新版 app 发布包。Ocarina runtime 的 dmhost 已单独更新并实测 Dock 图标；源码改动仍需随之后的应用构建交付。
- 工具记录：Skills 为 `code-team`、`superpowers:systematic-debugging`、`superpowers:test-driven-development`；GitHub 插件用于查重和尝试建 issue。Graduate 使用 Pi 路由 `agent/deepseek-v3.2(free)`，90 秒超时未返回总结；未使用 MiniMax CLI 或实现类子 agent。精确 token 量及本轮总耗时未统计。

## Dock 游戏名称（2026-11-22）

- 直接执行 `dmhost` 时，macOS 把进程显示名识别为 `dmhost`。改为每个游戏在私有目录生成独立 `.app`，`CFBundleDisplayName` 和 `CFBundleName` 使用游戏库名称，应用内的可执行文件链接到该游戏现有 `dmhost`。封面仍从该游戏受管的 `cover.jpg` 传入；Switch 1、Switch 2 共用此启动逻辑。
- 在 macOS 最小程序上实测后，`NSRunningApplication.localizedName` 返回 `The Legend of Zelda: Skyward Sword HD`。Worker 测试覆盖该游戏及 Bananza：33/33 通过；引擎同步 16/16，派生配置 15/15；`git diff --check` 通过。没有重跑完整游戏或生成新版 app。
- 本地代码提交 `30141756c54fb9d37dc1d3a88e6d336754efb54c`。GitHub 插件已将代码提交到用户 fork 分支 `fix/game-dock-name`，远端提交 `83097816ac02def3dac935dd849b97bf29d4d50c`。用户 fork 内 PR [#2](https://github.com/zhongbiran/LumaNX/pull/2) 已打开，GitHub 返回 `mergeable: true`。向上游 `Xc1Ym/LumaNX` 创建 PR 被 GitHub 集成以 403 拒绝，因此没有上游 PR。
- Ocarina 的 GPU 崩溃仍未修；Skyward v1.0.0 完整准备和 Switch 2 安装版封面复验也未做。只做 macOS 最小程序名称测试，没有在真实 Switch 游戏里验证新 wrapper。之前已在实际 Ocarina runtime 验证封面 Dock 图标。
- 本轮 Skills：`code-team`、`superpowers:systematic-debugging`、`superpowers:test-driven-development`；插件：GitHub。Graduate 角色用 Pi 的 `agent/deepseek-v3.2(free)` 路由尝试 60 秒，超时无总结。没有用 MiniMax 或实现类子 agent；token 数和总耗时未知。
- 继续尝试把前述问题登记到 GitHub：用户 fork 的 Issues 功能已关闭，创建返回 410；上游仓库的 GitHub 集成没有 issue 写权限，返回 403。没有 issue 被创建；草稿仍在 `doc/codeplan/LN-2026-11-22-issue-drafts.md`。
