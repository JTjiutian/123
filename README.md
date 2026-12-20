# AI Project Hub

这是跨模型、跨 Agent、跨聊天的项目资料与协作入口。目标是让不同 AI 围绕同一份权威项目状态分工协作，减少重复调查、上下文搬运和交接损耗。本仓库沉淀项目状态与有持续价值的成果，不追求收集全部聊天记录。

## 新 AI / 新聊天启动指引（重要）

如果用户提供了本仓库链接、名称，要求依据本仓库开展工作，或当前任务明确属于这里登记的持续项目，即使没有交接档案、没有历史聊天记录，也必须先从本仓库恢复工作区上下文，不得因为缺少交接文档而跳过读取。

**基础必读顺序：** `README.md` → `WORKSPACE_PROTOCOL.md` → `PROJECT_INDEX.md` → 本次任务所属项目的核心资料。先定位项目，再按任务需要读取专项文件；不要求所有 Agent 每次完整读取全部全局文档。

新聊天若要建立持续协作，或当前任务涉及理解用户背景、沟通偏好、需求讨论与方案比较，应同时阅读 `ABOUT_ME.md`。普通的一次性问题可按需读取，不必机械增加上下文。

### 公开 GitHub 仓库读取原则

当前 123 是公开 GitHub 仓库。拿到仓库入口后，应直接通过 GitHub 文件页 URL 或 Raw URL 读取正文；必要时可使用 GitHub API。读取公开仓库不以额外插件或专用连接器为前提。某个连接器采用搜索、导入快照等方式，不代表 GitHub 源站存在读取障碍。若某次读取未成功，应记录具体文件 URL、实际调用方式和错误，并尝试另一种 GitHub 官方入口；不得把一次工具未执行或单次请求失败泛化为跨平台结构性限制。

如果 AI 尚未获得仓库链接 / 名称，应向用户索取入口；对于已经提供的公开 GitHub 仓库链接，应直接通过 GitHub 文件页或 Raw URL 读取，不把额外连接器作为前提。不得假装已经读取，也不得声称能自动发现一个未提供的私人项目库。

## 全局协作入口

- [工作区使用与跨聊天协作协议](WORKSPACE_PROTOCOL.md)：所有项目和 Agent 通用的读取、项目识别、写回、权限、安全及资料维护规则。
- [Agent 角色与协作共识](AGENT_COLLABORATION.md)：平台无关地定义战略主 Agent、执行主 Agent、用户决策权及跨平台协作边界。
- [个人画像](ABOUT_ME.md)：帮助 AI 快速了解用户背景、思考方式和沟通偏好，主要改善沟通体验，不替代项目资料或 Agent 规则。
- [AI 资源使用效率原则](AI_RESOURCE_EFFICIENCY.md)：工作流路由、工程配置、Agent 提示词与上下文优化，以及战略主 Agent、执行主 Agent 的资源使用责任。
- [项目索引](PROJECT_INDEX.md)：当前登记的项目、项目目录和资料入口。

## 接手持续项目的读取顺序

1. 阅读本页，了解仓库定位和入口。
2. 阅读 [WORKSPACE_PROTOCOL.md](WORKSPACE_PROTOCOL.md)，掌握项目归属、证据、写入权限和安全规则。
3. 阅读 [PROJECT_INDEX.md](PROJECT_INDEX.md)，定位目标项目。
4. 阅读该项目的 `PROJECT.md` 与 `STATUS.md`；再按当前任务需要选择 `DECISIONS.md`、`TECHNICAL_ASSETS.md` 和专项报告。
5. 核对已有成果与当前状态，再开始工作。

按需读取其他全局资料：
- 涉及 Agent 角色、跨 Agent 协作或任务授权时，阅读 [AGENT_COLLABORATION.md](AGENT_COLLABORATION.md)。
- 涉及模型选择、工具、Token、额度或资源调度时，阅读 [AI_RESOURCE_EFFICIENCY.md](AI_RESOURCE_EFFICIENCY.md)。
- 需要理解用户背景、偏好或建立持续协作时，阅读 [ABOUT_ME.md](ABOUT_ME.md)。
- 与当前任务无关的文件不必机械读取。

新聊天建立持续协作时，建议在阅读 Agent 角色定义后阅读 [ABOUT_ME.md](ABOUT_ME.md)，快速了解用户的一般背景与沟通偏好。画像只提供理解上下文，不是刚性行为清单；用户当前明确表达和具体任务情境优先。普通的一次性问题不必机械读取所有项目资料或画像。一个聊天可以处理多个项目，但必须分别识别归属和资料写回位置。项目归属不明确且会影响正式写入时，不得擅自归类。

## 当前规则

1. **项目资料是连续性基础。** 新聊天应读取对应项目资料；聊天记录和模型摘要只用于定位，不能代替项目原始资料。
2. **以项目档案为状态基准。** 聊天中的临时建议不能自动覆盖已确认事实或决定；存在冲突时先指出来源并核实。
3. **区分证据等级。** 明确标注已实测、已确认、历史记录、推断和待核实；不得把推断当事实。
4. **保留已有成果。** 新任务先检查项目状态、技术资产和验收记录，避免重复实施已完成工作。
5. **只沉淀有持续价值的信息。** 项目目标写入 `PROJECT.md`，进度写入 `STATUS.md`，已采纳决定写入 `DECISIONS.md`，验证过的技术成果写入 `TECHNICAL_ASSETS.md`；详细材料按需单独归档。
6. **权限分离。** 读取权限不等于写入授权。战略主 Agent 负责统筹项目资料连续性与整体一致性；具体正式写入由用户指定资料维护责任 Agent 按任务范围执行。执行主 Agent 和专项 Agent 默认提交结果或修改建议，除非获得明确写入授权；本机配置、软件、服务、数据或外部账户操作仍须单独授权。
7. **注意公开仓库风险。** 当前仓库按公开内容处理，不得写入凭据、密钥、未脱敏私人聊天、个人敏感信息或未获授权公开的材料。

## 独立技术事件记录

- [豆包桌面客户端 GCU / Computer Use 故障事件（2026-12-09）](records/technical-events/2026-12-09-DOUBAO-GCU.md)：独立技术事件，排查已结案，根因未定位；不归入 DSH，也未建立 Doubao 项目。
- [Qwen3.5 9B 与 Microsoft Edge 网页翻译对照（2026-12-10）](records/translation/2026-12-10-QWEN35-MICROSOFT-COMPARISON.md)：保留阶段性质量差异、共同风险和接口/性能结论，不作为永久模型排名。

## 项目入口

### DSH：个人 AI 工作平台

- [项目目标与基准](projects/DSH/PROJECT.md)
- [当前状态](projects/DSH/STATUS.md)
- [重要决策](projects/DSH/DECISIONS.md)
- [已有技术资产](projects/DSH/TECHNICAL_ASSETS.md)
- [第一轮跨 Agent 资料读取测试任务书](projects/DSH/AGENT_READ_TEST.md)
- [第一轮跨 Agent 资料读取报告](projects/DSH/READ_TEST_01_REPORT.md)
- [DSH RC4 与 Prompt Inject 正式迁移记录（2026-12-20）](projects/DSH/reports/2026-12-20-dsh-rc4-prompt-inject-migration.md)

当前正式基线：DSH Desktop `0.3.0-rc.4`；Prompt Inject `0.1.9-rc.4`，核心功能、设置页交互及重启恢复验收均已完成。

### 破墙计划：Lead Agent 与多 Agent 协作方法

- [项目目标与边界](projects/BREAKWALL/PROJECT.md)
- [当前状态与观察事项](projects/BREAKWALL/STATUS.md)
- [重要决策](projects/BREAKWALL/DECISIONS.md)
- [技术资产与插件台账](projects/BREAKWALL/TECHNICAL_ASSETS.md)
- [Lead 提示词 V0.4 正文](projects/BREAKWALL/PROMPT_LEAD_V0.4.md)
- [Lead 提示词 V0.3 历史版本与回退参考](projects/BREAKWALL/PROMPT_LEAD_V0.3.md)

其他项目只有在达到持续管理需要时才登记；未登记不代表不存在，也不代表应归入 DSH。具体判断标准见 [工作区协议](WORKSPACE_PROTOCOL.md)。

## Agent 角色与协作方式

本工作区统一使用两个平台无关的角色名称：

- **战略主 Agent：** 负责理解用户目标、探索与整理需求、战略判断、任务组织、跨任务结果整合和整体连续性；也可以直接完成适合自身能力与授权范围的任务。
- **执行主 Agent：** 负责理解已交付任务、自主规划和组织执行、协调子 Agent、检查过程并交付可验证结果；不绑定具体模型或平台。

用户保留目标、方向、执行渠道选择、必要授权和最终决策权。不同平台通过各自的系统提示词、记忆、上下文与工具配置落实共同角色定义。角色名称不等同于厂商、模型或客户端；当前由谁承担某个角色属于可变的运行安排，不在全局角色定义中固化。详细规则见 [AGENT_COLLABORATION.md](AGENT_COLLABORATION.md)。


## 媒体库整理 Agent 建设与管理（MEDIA_AGENT）

- [项目目标与边界](projects/MEDIA_AGENT/PROJECT.md)
- [当前状态](projects/MEDIA_AGENT/STATUS.md)
- [已采纳决策](projects/MEDIA_AGENT/DECISIONS.md)
- [技术资产与验证索引](projects/MEDIA_AGENT/TECHNICAL_ASSETS.md)
- [工作区结构与运行文件索引](projects/MEDIA_AGENT/WORKSPACE_STRUCTURE.md)
- [S3 工作区流程整改记录（2026-12-19）](projects/MEDIA_AGENT/reports/2026-12-19-s3-workflow-remediation.md)
- [v1.2 架构与重启验收记录](projects/MEDIA_AGENT/reports/2026-12-18-v1.2-architecture-validation.md)
- [下载工具项目退役归档](projects/MEDIA_AGENT/records/2026-12-18-download-tools-retirement.md)

该项目维护媒体库整理 Agent 的方法、工作区结构、规则和验收证据。当前基线为 v1.2 单 Agent 架构及 S3 工作区流程整改；纯逻辑干运行已通过，真实文件系统发布/替换/删除行为仍需未来获授权任务验证。DSH 是当前运行环境，但项目不归并到 DSH 平台建设或 BREAKWALL。下载工具退役档案仅作为历史记录和经验来源，不代表恢复相关工具或创建下载 Agent。
