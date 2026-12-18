# MEDIA_AGENT 工作区结构与运行文件索引

- 版本：V1.0
- 依据：2026-12-19 本机只读目录盘点及 S3 工作区整改报告
- 适用范围：帮助新 Agent 定位媒体库工作区的权威运行文件；不是本机运行配置副本
- 隐私：仅保留相对路径和脱敏后的 Profile 关系；不包含用户名、凭据、真实媒体清单或 ACL 备份内容

## 1. 工作区根目录

本机工作区根目录：

`H:\AI\工作区\媒体库`

本文件只记录根目录下结构稳定、对 Agent 管理有持续价值的资产。临时样本、中间产物和历史业务文件不保证长期存在，不应被当作运行必需文件。

## 2. 当前权威运行文件

| 层级 | 相对路径 | 职责 / 当前状态 |
|---|---|---|
| 启动纪律 | `AGENTS.md` | 工作区启动、配置读取和任务边界 |
| 核心 Prompt | `agent/媒体库整理评估Agent_核心提示词.md` | 当前角色、职责、权限与行为决策；S3 后核心文本 |
| Preset 包 | `agent/media-assessor-preset/package.json` | DSH 本地 Preset 包元数据；版本 1.2.0 |
| Preset 声明 | `agent/media-assessor-preset/cordis.patch.yml` | Persona prefix、Preset 注册及插件配置；prefix 与核心 Prompt 同步 |
| Skill 入口 | `.dsh/skills/media-library-assessment/SKILL.md` | 任务路由、约束和 References 加载入口；当前 v1.3 / A016 + S3 |
| 编码方法 | `.dsh/skills/media-library-assessment/references/codec-quality-method.md` | 编码参数、质量评价和 E0–E3 权威定义 |
| 媒体发现 | `.dsh/skills/media-library-assessment/references/media-discovery.md` | 媒体发现和清单方法 |
| 资源调度 | `.dsh/skills/media-library-assessment/references/resource-scheduler.md` | 本机资源、进程 I/O、写入完整性级别等方法 |
| 源健康 | `.dsh/skills/media-library-assessment/references/source-health.md` | 源文件健康检查 |
| 工作流 | `.dsh/skills/media-library-assessment/references/workflow-and-test-plan.md` | 工作流、批次授权、发布、旁车和回滚流程 |
| 工作区策略 | `config/workspace-policy.json` | 工作区级默认权限、输出和保护策略 |
| 媒体源策略 | `config/media-source.json` | 逐任务媒体路径和逐文件发布目标策略 |
| 工具链 | `config/toolchain.json` | 当前有效媒体工具路径与能力登记；S3 未修改 |

## 3. DSH 加载与注册关系

1. DSH 将工作区根目录的 `AGENTS.md` 作为工作区指令来源。
2. 当前媒体库 Preset 包由桌面 Profile 以本地 `link:` 方式注册。
3. Profile 的 `node_modules/@local/dsh-media-library-assessor-preset` 是 Junction，指向本工作区的 `agent/media-assessor-preset/`；注册使用工作区源目录，不存在另一套独立 Preset 部署副本。
4. Preset 的 `persona.prefix` 内嵌核心 Prompt 正文。S3 整改报告记录两者逐字一致，归一化 SHA-256 为 `28F347FF1B9AD9CDC2C28D3DEC0CCEDEE07768EC094D93347F0FFFE9C3544160`。
5. Skill 从工作区 `.dsh/skills/` 直接发现；References 由 Skill 按任务需要从同目录加载，无独立部署副本。
6. Profile 注册关系和当前会话加载证据不等同于 DSH UI 当前选中项的直接证据；UI 选中 Preset ID、缓存和历史会话残留仍属于未完全核实事项。

Profile 的用户目录路径在本公开档案中以环境变量形式表示：

`%USERPROFILE%/.dsh/profiles/desktop/`

不要将本机实际用户名或完整个人目录写入公开仓库。

## 4. 顶层目录用途

| 相对路径 | 用途 | 是否为当前运行规则来源 |
|---|---|---|
| `.dsh/skills/` | Skill 与 References | 是 |
| `agent/` | 核心 Prompt 与 Preset 源 | 是 |
| `config/` | 三份生效 JSON 及配置模板 | 生效 JSON 是 |
| `tools/` | FFmpeg、MediaInfo、MKVToolNix、Bento4 第三方工具包 | 工具执行来源；不是规则来源 |
| `reports/` | 架构、部署、任务和验收报告；包含 ACL 恢复历史材料 | 否，属于证据/记录 |
| `manifests/` | 任务清单、评估摘要和执行结果 | 否，属于任务证据 |
| `work/` | metadata、preflight、samples、validation 等中间结果 | 否，动态任务产物 |
| `templates/` | 报告模板、批次授权 JSON 模板 | 模板不自动构成授权 |
| `test-plan/` | 测试矩阵和验收清单 | 否，测试资料 |
| `test-area/` | 虚拟测试输入与 scratch 区 | 否 |
| `a013_encode_out/`、`work/logs/` | 盘点时为空 | 否 |
| `_v1.2_backup_before_edit/` | A016 前版本备份 | 否，不参与运行 |
| `_stage3_backup_before_edit_20261219/` | S3 修改前的 15 个文件备份 | 否，不参与运行 |
| `A017_output/` | A017 中间输出及报告所引用的产物位置 | 否；两个最终 MKV 盘点时未找到，去向待核实 |

## 5. 当前关键版本与核验值

以下信息来自 2026-12-19 本机整改报告；后续修改后必须重新核验，不可把本表当作永久不变的文件哈希。

| 对象 | 当前记录 |
|---|---|
| 架构 | 单一媒体库 Agent，v1.2 分层架构 |
| Preset ID / 显示名 | `media-library-assessor` / 媒体库整理 Agent |
| Preset 包版本 | 1.2.0 |
| Skill | v1.3 / A016 + S3 |
| References | 5 份 |
| Prompt / Preset prefix | 逐字一致；归一化 SHA-256：`28F347FF1B9AD9CDC2C28D3DEC0CCEDEE07768EC094D93347F0FFFE9C3544160` |
| `workspace-policy.json` SHA-256 | `44F76FDF476D6A3F70F8C41D597EE381BEB6902BF8AB50A55940E36F277B71AC` |
| `media-source.json` SHA-256 | `30DE36BE680A70BF3B737820589CC7467F2BA16C0C151B7881FE99A0E3B53A18` |
| `toolchain.json` SHA-256 | `61D7D2EB69DDD3C2BD35B3387546AF4B9E5090B8EAC29F4BAF2CDCAC9FE3B3E3`（S3 未修改） |

## 6. 旧版本、模板和历史文档

- `config/toolchain-profile.template.json` 是模板，不是生效工具链配置。
- `_v1.2_backup_before_edit/` 和 `_stage3_backup_before_edit_20261219/` 是备份，不参与 DSH 加载。
- `README_DSH部署与使用.md` 已按当前工作区更新。
- `给DSH执行Agent的部署任务.md` 和 `reports/DSH_deployment_report.md` 保留为历史材料，文件顶部已标明不再作为当前部署依据。
- `reports/acl-recovery/` 保存本机 ACL 恢复相关历史资料；不应复制到公开仓库。
- `tools/` 是第三方工具包，不应在规则审查中误当作 Agent Prompt 或 Skill 内容。
- `.keep`、samples、validation、preflight、work 等目录中的文件可能因任务和历史清理发生变化；缺失不自动代表当前运行结构损坏。

## 7. 运行维护原则

1. 新 Agent 先读取项目档案，再按本文件定位本机权威运行文件；不能只靠本文件摘要代替读取原文。
2. 每次正式任务开始前读取三份生效 JSON；不得因读取配置而扫描媒体。
3. 修改核心 Prompt 后同步 Preset prefix，并校验一致性。
4. Skill 和 References 以工作区当前内容为准；不假设存在额外部署副本。
5. 修改后更新本档案中的日期、版本和相关哈希。
6. GitHub 123 是项目连续性档案，不是本机运行配置的镜像；只同步脱敏后的稳定结构和可复核的项目事实。
