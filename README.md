# AI Project Hub

这是跨模型、跨 Agent、跨聊天的项目资料与协作入口。目标是让不同 AI 围绕同一份权威项目状态分工协作，减少重复调查、上下文搬运和交接损耗。本仓库沉淀项目状态与有持续价值的成果，不追求收集全部聊天记录。

## 新 AI / 新聊天启动指引（重要）

如果用户提供了本仓库链接、名称，要求依据本仓库开展工作，或当前任务明确属于这里登记的持续项目，即使没有交接档案、没有历史聊天记录，也必须先从本仓库恢复工作区上下文，不得因为缺少交接文档而跳过读取。

**最低启动读取顺序：** `README.md` → `WORKSPACE_PROTOCOL.md` → `AI_RESOURCE_EFFICIENCY.md` → `PROJECT_INDEX.md` → 本次任务所属项目的相关资料。读取后再开始调查、委派或实施；不得只凭 README 摘要或模型记忆代替原文。

### 公开 GitHub 仓库读取原则

当前 123 是公开 GitHub 仓库。拿到仓库入口后，应直接通过 GitHub 文件页 URL 或 Raw URL 读取正文；必要时可使用 GitHub API。读取公开仓库不以额外插件或专用连接器为前提。某个连接器采用搜索、导入快照等方式，不代表 GitHub 源站存在读取障碍。若某次读取未成功，应记录具体文件 URL、实际调用方式和错误，并尝试另一种 GitHub 官方入口；不得把一次工具未执行或单次请求失败泛化为跨平台结构性限制。

如果 AI 尚未获得仓库链接 / 名称，应向用户索取入口；对于已经提供的公开 GitHub 仓库链接，应直接通过 GitHub 文件页或 Raw URL 读取，不把额外连接器作为前提。不得假装已经读取，也不得声称能自动发现一个未提供的私人项目库。

## 全局协作入口

- [工作区使用与跨聊天协作协议](WORKSPACE_PROTOCOL.md)：所有项目和 Agent 通用的读取、项目识别、写回、权限、安全及交接规则。
- [AI 资源使用效率原则](AI_RESOURCE_EFFICIENCY.md)：工作流路由、工程配置、Agent 提示词与上下文三层协同优化，以及主 Agent 的执行纪律。
- [项目索引](PROJECT_INDEX.md)：当前登记的项目、项目目录和资料入口。

## 接手持续项目的读取顺序

1. 阅读本页，了解仓库定位。
2. 阅读 [WORKSPACE_PROTOCOL.md](WORKSPACE_PROTOCOL.md)，了解跨聊天协作规则。
3. 阅读 [AI_RESOURCE_EFFICIENCY.md](AI_RESOURCE_EFFICIENCY.md)，了解三层资源效率优化责任和主 Agent 执行纪律。
4. 阅读 [PROJECT_INDEX.md](PROJECT_INDEX.md)，定位本次任务所属项目。
5. 阅读目标项目的基准、状态、决策、技术资产和相关专项记录。
6. 核对现有成果与未完成事项，再执行任务。

普通的一次性问题不必机械读取所有项目资料。一个聊天可以处理多个项目，但必须分别识别归属和资料写回位置。项目归属不明确且会影响正式写入时，不得擅自归类。

## 当前规则

1. **项目资料是连续性基础。** 新聊天应读取对应项目资料；聊天记录和模型摘要只用于定位，不能代替项目原始资料。
2. **以项目档案为状态基准。** 聊天中的临时建议不能自动覆盖已确认事实或决定；存在冲突时先指出来源并核实。
3. **区分证据等级。** 明确标注已实测、已确认、历史记录、推断和待核实；不得把推断当事实。
4. **保留已有成果。** 新任务先检查项目状态、技术资产和验收记录，避免重复实施已完成工作。
5. **只沉淀有持续价值的信息。** 项目目标写入 `PROJECT.md`，进度写入 `STATUS.md`，已采纳决定写入 `DECISIONS.md`，验证过的技术成果写入 `TECHNICAL_ASSETS.md`；详细材料按需单独归档。
6. **权限分离。** 读取权限不等于写入授权。当前试点由主 Agent 负责正式写入，其他 Agent 默认提交结果或修改建议；本机配置、软件、服务、数据或外部账户操作仍须单独明确授权。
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

### 破墙计划：Lead Agent 与多 Agent 协作方法

- [项目目标与边界](projects/BREAKWALL/PROJECT.md)
- [当前状态与观察事项](projects/BREAKWALL/STATUS.md)
- [重要决策](projects/BREAKWALL/DECISIONS.md)
- [技术资产与插件台账](projects/BREAKWALL/TECHNICAL_ASSETS.md)
- [Lead 提示词 V0.3 正文](projects/BREAKWALL/PROMPT_LEAD_V0.3.md)

其他项目只有在达到持续管理需要时才登记；未登记不代表不存在，也不代表应归入 DSH。具体判断标准见 [工作区协议](WORKSPACE_PROTOCOL.md)。

## 主 Agent 与协作方式

ChatGPT 当前担任主 Agent：负责战略与架构、任务拆解、模型/工具分工、跨 Agent 结果整合、质量审核和项目文档维护。用户负责目标、方向判断、必要授权和最终决策。其他模型/Agent 按具体任务承担研究、执行或独立审查。

此分工是当前工作约定，不意味着必须绑定某个具体平台。项目协作底座应尽可能平台无关。
