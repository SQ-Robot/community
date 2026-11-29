# Contributing / 贡献指南

感谢你帮助 SQ Robot 社区。本仓库用于公开文档、社区反馈和经授权的公开贡献。

## 范围 / Scope

本公开仓库不包含生产基础设施、反作弊引擎、凭据、真实玩家数据或私有服务器信息。请先阅读 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)、[SECURITY.md](SECURITY.md)、[JOIN_US.md](JOIN_US.md) 和 [docs/CONTRIBUTOR_GUIDE.md](docs/CONTRIBUTOR_GUIDE.md)。

## 开始之前 / Before you start

1. 检查已有 Issue，避免重复报告。
2. 代码贡献请使用 fork 或负责人分配的分支，保持改动小而聚焦。
3. 使用合成数据；不要提交 `.env`、日志、数据库、截图、令牌、真实玩家标识或服务器地址。
4. 发现凭据、个人数据或安全问题时，停止公开讨论，按 [SECURITY.md](SECURITY.md) 的私密流程反馈。

## Pull Request

- 说明改动范围、动机与不包含的内容。
- 不引入未获批准的新运行时依赖，不做无关重构。
- 记录实际执行的命令、退出码及 pass/fail/skip 数量。
- 明确 CI 状态：通过、失败、未运行或 `startup_failure`；不得把本地测试通过宣称为远程 CI 通过。
- 不自行合并 PR，不直接推送 `main`，不对共享分支 force-push。
- `CODEOWNERS` 目前是建议性文件；除非实际启用了分支保护，不要把它当作强制门禁。

## 审核与验收

维护者会审核范围、安全性、证据与公开安全。若 PR 暴露私有信息、越界进入私有基础设施或无法验证，可能被关闭。任务验收不等于生产部署。

## AI 辅助开发

允许使用 AI 辅助编程。提交者仍需理解改动、验证行为、遵守安全边界，并对最终内容负责。不得将生产凭据、玩家数据或私有源码粘贴到外部工具。

## 沟通

- 功能建议与非安全缺陷：使用 Issue 模板。
- 安全与隐私问题：使用 [SECURITY.md](SECURITY.md) 的私密渠道。
- 志愿者申请：使用 [Volunteer interest 模板](https://github.com/SQ-Robot/community/issues/new?template=volunteer_interest.yml)。
