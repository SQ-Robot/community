<div align="center">

<img src="https://raw.githubusercontent.com/SQ-Robot/.github/main/assets/brand/banner.png" alt="SQ Robot — Gaming Community Infrastructure" width="100%">

<br>

<img src="https://raw.githubusercontent.com/SQ-Robot/.github/main/assets/brand/badge-status.svg" alt="Status: active development">
<img src="https://raw.githubusercontent.com/SQ-Robot/.github/main/assets/brand/badge-focus.svg" alt="Focus: Squad">

</div>

# SQ Robot Community

**面向游戏社区的公益技术服务与开放协作平台。**

[官方网站](https://sqrobot.cc) · [GitHub 组织](https://github.com/SQ-Robot) · [加入我们](JOIN_US.md) · [Issues](https://github.com/SQ-Robot/community/issues)

## 项目介绍

SQ Robot 是一个长期建设的游戏社区基础设施项目，目前主要面向《战术小队》（Squad）服务器及玩家社区。

项目希望通过统一技术基础设施，降低游戏社区的管理、玩家服务和安全治理成本，让社区管理者能够更加专注于社区自身的发展。

SQ Robot 不是各游戏社区的管理者。各社区拥有独立的成员、管理权限、运营规则及品牌；平台提供统一技术基础设施，同时尊重社区自主决策。

## 产品体系

### 01 — Player Services / 玩家服务

- 玩家战绩与数据查询
- 社区机器人
- 指令帮助与检索
- 游戏服务器信息服务

现有图片式指令帮助页面继续作为主界面；纯文本能力是图片生成失败时的备用能力，同时用于后续多端适配，不替换现有图片帮助页面。

### 02 — Safety Governance / 安全治理

- 事件接收与数据质量治理
- 风险识别与规则检测
- 身份及会话归因
- 证据、告警与审计
- 故障恢复及一致性保障

新一代安全核心正在进行研发与隔离验证。检测能力取决于实际可获取的数据，不承诺尚未验证的作弊检测能力。

### 03 — Community Platform / 社区平台

- 统一账户与身份
- 社区组织及成员管理
- 签到、积分与等级
- 成就、称号与荣誉
- 社区商店与品牌门户

以上能力按产品路线逐步建设，未完成模块不视为已上线服务。

### 04 — Engineering Infrastructure / 工程基础设施

- 模块化服务
- 插件接入与更新
- 多社区数据隔离
- GitHub 研发协作
- 自动化测试及独立验收
- 版本发布与回滚治理

## 当前状态 / Status

| 方向 | 状态 | 说明 |
| --- | --- | --- |
| 玩家服务 | 实际使用中 | 战绩查询及机器人服务已投入实际使用。 |
| 安全治理 | 隔离验证中 | 新核心研发与隔离验证，不宣称生产完成。 |
| 社区平台 | 规划中 | 账户、组织及运营能力分阶段建设。 |
| 工程基础设施 | 持续建设 | GitHub 协作、独立测试及代码审核机制已建立。 |

### 已验证的工程成果

- 社区指令基础组件完成首批审核、合并与权威回流。
- 独立干净环境测试 **172 项通过**（截至 2026-11-29）；不将本地测试通过宣称为远程 CI 通过。
- VOL-008 统一接入适配层已发布为 READY，尚未完成生产接入。

## 平台能力 / Capabilities

<img src="https://raw.githubusercontent.com/SQ-Robot/.github/main/assets/brand/capabilities.svg" alt="SQ Robot platform capabilities" width="100%">

## 核心原则 / Principles

- **Community Autonomy** — 尊重社区自治，社区独立运营。
- **Security First** — 安全、隐私及数据隔离优先。
- **Modular Architecture** — 模块化设计，支持长期演进。
- **Continuous Delivery** — 分阶段建设、独立验收、持续更新。
- **Public Benefit** — 坚持公益导向，为游戏社区创造长期价值。

进一步说明见 [docs/COMMUNITY_PRINCIPLES.md](docs/COMMUNITY_PRINCIPLES.md)。

## 路线图 / Roadmap

<img src="https://raw.githubusercontent.com/SQ-Robot/.github/main/assets/brand/roadmap.svg" alt="SQ Robot roadmap" width="100%">

阶段顺序不代表固定日期；实际发布以测试及验收结果为准。详见 [ROADMAP.md](ROADMAP.md)。

## 公开文档 / Public docs

- [项目概览](docs/PROJECT_OVERVIEW.md)
- [社区原则](docs/COMMUNITY_PRINCIPLES.md)
- [贡献者指南](docs/CONTRIBUTOR_GUIDE.md)
- [贡献规则](CONTRIBUTING.md)
- [行为准则](CODE_OF_CONDUCT.md)
- [安全政策](SECURITY.md)
- [志愿者招募](JOIN_US.md)
- [品牌素材与宣传文案](docs/brand/README.md)

## 加入我们 / Join us

我们正在招募 Python 后端、Web 前端、软件测试/QA、UI/UX 设计与技术文档方向的志愿者。公益项目，无薪协作，不设强制工作时间；欢迎大学生、初级开发者及技术爱好者，允许 AI 辅助开发。

[查看招募详情](JOIN_US.md) · [提交参与意向](https://github.com/SQ-Robot/community/issues/new?template=volunteer_interest.yml)

## 安全与隐私 / Security & privacy

请勿在公开 Issues、Pull Requests 或其他交流渠道提交生产环境凭据、访问令牌、游戏服务器敏感配置、玩家个人信息或未经授权的日志。安全问题请通过 [SECURITY.md](SECURITY.md) 的私密渠道反馈。

## 项目边界

本仓库主要用于公开项目介绍、社区交流及文档协作。部分业务代码及安全核心采用非公开研发模式；本仓库公开不代表整个 SQ Robot 项目均为开源软件。当前尚未发布开源许可证，请勿假设 OSI 许可或再分发代码。

---

**SQ Robot — Built for communities. Engineered for trust.**

为游戏社区提供值得信赖的技术基础设施。
