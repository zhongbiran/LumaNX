# 2026-12-13 上游合并交付

- 将 LumaNX 上游 `main` 的 `1416b557` 合入本地 `fix/dlc-shader-derivation`。合并前的提交 `6c684a90` 保存在 `codex/backup-dlc-shader-derivation-20261213`。处理了 7 个冲突，保留本地 Dock 游戏名、图标刷新和 Worker 结果交接，接入上游的新旧解包接口、派生后的地址区域检查和着色器进度。引擎快照为 `7fa0cf6`，已更新 Dock 补丁对应的清单哈希。
- Python 3.14 定向验证覆盖 165 项。首次运行通过 156 项，剩余 9 项涉及版本更新后的测试夹具和进度断言。修正后复测受影响的 26 项全部通过，打包引擎清单校验通过，相对上游的差异通过空白检查。未构建应用、未重编游戏着色器、未推送或发布。
- `0400486024DEC000` 日志中的着色器链为 `86808542fe5d`，未记录引擎提交。日志有 GPU 地址错误和多次 GPU 权限撤销。nxnative [#1810](https://github.com/seedds/nxnative/issues/1810) 的 Metal 4 纹理资源生命周期修复已在 M2 Max 和 M2 Air 的指定流程复测通过，另一个相关问题 [#2777](https://github.com/seedds/nxnative/issues/2777) 仍开放。本次未在原 M1 Pro 和存档上复测。重新准备游戏后，用原存档走一次触发故障的路线即可验证本机结果。
- 使用 Git、Python 和 Web，未使用 Skill、插件或 MiniMax。Graduate 配置指定的 Pi 可执行文件缺失，交付草稿由继承主会话模型的 Codex 默认角色整理，主要核对和提交由主会话完成。子代理详细模型版本、请求和 token 用量未知。
