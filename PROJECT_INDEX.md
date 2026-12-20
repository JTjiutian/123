# 项目索引

- 版本：V1.7
- 更新日期：2026-12-19
- 用途：帮助新聊天和不同 Agent 判断项目归属、找到权威资料入口。
- 维护原则：本索引是导航页；各项目的具体事实和进度以对应项目文件为准。

## 1. 工作区级共识与协议

- [README.md](README.md)：工作区入口与启动指引。
- [WORKSPACE_PROTOCOL.md](WORKSPACE_PROTOCOL.md)：项目资料读取、维护、写入权限和安全规则。
- [AGENT_COLLABORATION.md](AGENT_COLLABORATION.md)：战略主 Agent、执行主 Agent、用户决策权及跨平台协作边界。
- [ABOUT_ME.md](ABOUT_ME.md)：用户个人画像，提供用户背景、思考方式和沟通偏好等上下文；属于工作区级用户资料，不是独立项目。
- [AI_RESOURCE_EFFICIENCY.md](AI_RESOURCE_EFFICIENCY.md)：模型、工具、上下文与 Agent 资源使用原则。

## 2. 已登记项目

| 项目代号 | 项目名称 | 当前状态 | 项目目录 | 首要入口 |
|---|---|---|---|---|
| DSH | 个人 AI 工作平台 / DSH | 进行中；正式基线 DSH `0.3.0-rc.4` / Prompt Inject `0.1.9-rc.4`，宿主与 Prompt Inject 迁移验收完成；长期重点仍为跨模型项目协作底座 | `projects/DSH/` | [项目基准](projects/DSH/PROJECT.md) · [当前状态](projects/DSH/STATUS.md) |
| BREAKWALL | 破墙计划：Lead Agent 与多 Agent 协作方法 | 进行中；用户已确认修改 Lead V0.5，进入实际使用观察期 | `projects/BREAKWALL/` | [项目目标](projects/BREAKWALL/PROJECT.md) · [当前状态](projects/BREAKWALL/STATUS.md) |
| MEDIA_AGENT | 媒体库整理 Agent 建设与管理 | 进行中；v1.2 + S3 工作区流程整改已完成，真实文件系统发布/删除待授权任务验证 | `projects/MEDIA_AGENT/` | [项目目标](projects/MEDIA_AGENT/PROJECT.md) · [当前状态](projects/MEDIA_AGENT/STATUS.md) |

DSH 项目内部资料：

- [PROJECT.md](projects/DSH/PROJECT.md)：目标、角色、环境基准、边界和优先级。
- [STATUS.md](projects/DSH/STATUS.md)：当前阶段、已完成事项、进行中工作、阻塞和下一步。
- [DECISIONS.md](projects/DSH/DECISIONS.md)：已采纳的项目决定及原因。
- [TECHNICAL_ASSETS.md](projects/DSH/TECHNICAL_ASSETS.md)：已有技术资产、验收索引和不得重复实施的事项。
- [AGENT_READ_TEST.md](projects/DSH/AGENT_READ_TEST.md)：第一轮跨入口资料读取测试任务书。
- [READ_TEST_01_REPORT.md](projects/DSH/READ_TEST_01_REPORT.md)：第一轮跨入口资料读取比对报告。
- [DSH RC4 与 Prompt Inject 正式迁移记录](projects/DSH/reports/2026-12-20-dsh-rc4-prompt-inject-migration.md)：正式升级、Prompt Inject 迁移、重启验收、回滚准备与证据边界。

破墙计划项目资料：

- [PROJECT.md](projects/BREAKWALL/PROJECT.md)：项目目标、范围、原则和边界。
- [STATUS.md](projects/BREAKWALL/STATUS.md)：Lead 当前版本、部署证据、真实任务观察样本和待观察事项。
- [DECISIONS.md](projects/BREAKWALL/DECISIONS.md)：阶段基线与提示词设计决定。
- [TECHNICAL_ASSETS.md](projects/BREAKWALL/TECHNICAL_ASSETS.md)：原生能力、插件组合、版本、验收证据与维护风险。
- [PROMPT_LEAD_V0.5.md](projects/BREAKWALL/PROMPT_LEAD_V0.5.md)：用户确认修改 DSH 系统提示词后归档的当前版本正文；运行态逐字一致性尚未独立核验。
- [PROMPT_LEAD_V0.4.md](projects/BREAKWALL/PROMPT_LEAD_V0.4.md)：前一版本与回退参考。
- [PROMPT_LEAD_V0.3.md](projects/BREAKWALL/PROMPT_LEAD_V0.3.md)：历史版本与回退参考。


媒体库整理 Agent 项目资料：

- [PROJECT.md](projects/MEDIA_AGENT/PROJECT.md)：目标、职责、路径和权限边界。
- [STATUS.md](projects/MEDIA_AGENT/STATUS.md)：A016/A017 进展、当前成熟度和下一阶段条件。
- [DECISIONS.md](projects/MEDIA_AGENT/DECISIONS.md)：单 Agent 架构、只读评估、v1.2 冻结和下载工具退役决定。
- [TECHNICAL_ASSETS.md](projects/MEDIA_AGENT/TECHNICAL_ASSETS.md)：当前工具链、历史技术方法、S3 整改与验证证据边界。
- [WORKSPACE_STRUCTURE.md](projects/MEDIA_AGENT/WORKSPACE_STRUCTURE.md)：脱敏后的本机工作区目录结构、运行文件职责和 DSH 加载/注册关系。
- [S3 工作区流程整改记录](projects/MEDIA_AGENT/reports/2026-12-19-s3-workflow-remediation.md)：批次授权、逐文件发布、命名恢复、旁车保护和纯逻辑验收记录。
- [v1.2 架构与重启验收记录](projects/MEDIA_AGENT/reports/2026-12-18-v1.2-architecture-validation.md)：A016 架构与 A017 重启验收证据及限制。
- [下载工具退役归档](projects/MEDIA_AGENT/records/2026-12-18-download-tools-retirement.md)：QuarkPlusPlus + Kuake CLI 的完整历史复盘，已退役，不属于当前活动工具链。

## 3. 尚未登记的并行工作

截至本索引更新时，本仓库已正式登记 DSH、破墙计划与媒体库整理 Agent 建设与管理。其他聊天中可能正在处理独立问题、短期任务或尚未归档的工作；未登记不等于不存在，也不代表它们属于 DSH 或破墙计划。

对新任务应先判断其实际归属：

- 若它是 DSH 平台自身的技术、配置或协作底座工作，归入 DSH。
- 若它属于 Lead 行为方法、多 Agent 协作方式、提示词和相关插件组合的持续研究，归入破墙计划。
- 若它属于另一个已有项目，使用该项目自己的目录和状态。
- 若它只是一次性小问题，且没有跨聊天连续性或长期复用价值，不必立即新建项目。
- 若它开始跨多个聊天推进，形成独立交付物、决策或持续待办，再按 `WORKSPACE_PROTOCOL.md` 登记为独立项目。

不要仅因为多个任务使用同一个模型、Agent、软件或聊天窗口，就把它们合并成同一项目。

## 4. 新项目登记规范

新项目建立后，在本索引新增一行，至少写明：

1. 稳定的项目代号和名称；
2. 当前状态（进行中、暂停、已完成或归档）；
3. 项目目录；
4. 项目基准与状态文件入口。

项目状态细节只在对应项目的 `STATUS.md` 维护。本索引只保留导航所需信息，避免复制多份进度造成不一致。

## 5. 使用提醒

新聊天或新 Agent 接手持续项目时，基础读取顺序为根目录 `README.md` → `WORKSPACE_PROTOCOL.md` → 本索引 → 目标项目的 `PROJECT.md` 与 `STATUS.md`。再按任务需要读取 `DECISIONS.md`、`TECHNICAL_ASSETS.md` 和专项报告；涉及 Agent 角色/协作/授权时再读 `AGENT_COLLABORATION.md`，涉及模型、工具、Token、额度或资源调度时再读 `AI_RESOURCE_EFFICIENCY.md`。不要求机械读取所有全局文档。若项目未登记、目录不存在或资料不足，应明确报告缺口；不得凭空补造项目历史。
