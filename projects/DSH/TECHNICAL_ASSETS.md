# DSH 已有技术资产与验收索引

- 初始整理日期：2026-12-10
- 最近增补：2026-12-20
- 本文用于防止后续 Agent 将已完成工作误判为待办。具体实施细节以原始测试报告、配置和提交记录为准；本页不替代原始证据。

## 1. Ollama 与本地模型

### Ollama 环境

- Ollama：已于 2026-12-10 从 0.34.0 升级至 0.40.21；执行报告记录升级成功、原有模型零损失、升级后推理正常，安装路径保持原路径。
- 模型存储路径：`H:\AI\models`；本次模型清理后确认 `OLLAMA_MODELS` 未变。
- 2026-12-10 清理：删除 `shaw/dmeta-embedding-zh:latest`（Embedding/文本向量模型，约 408 MB）。执行 `ollama rm` 返回成功、退出码 0；删除后 `ollama list` 仅列出以下两个聊天模型，且两者 manifest 均仍在：
  - `qwen3.5:9b-q4_K_M`（模型 ID 前缀 `56671c2ab938`，约 6.6 GB）
  - `qwen2.5:7b`（模型 ID 前缀 `845dbda0ea48`，约 4.7 GB）
- 删除只针对上述 Embedding 模型；未修改 Ollama 配置或存储路径，未影响两个保留模型。

### Qwen3.5 9B 接入 DSH

- 模型：`qwen3.5:9b-q4_K_M`。
- Provider：`ollama-local`（显示名称 `Ollama Local`）。
- API 兼容协议：OpenAI Chat Completions。
- Base URL：`http://127.0.0.1:11434/v1`。
- Model ID：`qwen3.5:9b-q4_K_M`。
- DSH 凭据：首次请求出现 `No API key for provider: ollama-local`；随后通过 DSH 设置界面为该 Provider 填入占位值 `ollama` 并保存，普通对话与联网推理随即成功。该值用于满足 DSH Provider 凭据要求；Ollama 本地服务本身不校验此占位值。
- 配置来源与变更说明：因当时豆包无法接管 DSH 主桌面，首次 Provider 定义由豆包直接写入 `C:\Users\Dong\.dsh\profiles\desktop\cordis.patch.yml`，并在写入前创建备份 `cordis.patch.yml.bak-20261210-before-ollama-local`。豆包使用 DSH 自带的 js-yaml 解析校验，并报告新增 Provider 结构与既有 `zhipu` provider 同构。随后 API Key 占位值由用户在 DSH 设置界面填写保存。此过程偏离了原任务“只通过界面添加”的操作路径；本机文件变更由执行报告记录，未在本次归档中独立读取本机文件复核。
- 直连预检（豆包执行报告）：`GET /v1/models` 返回 Qwen3.5 9B、Qwen2.5 7B 和当时尚未删除的 DMeta Embedding 模型；`POST /v1/chat/completions` 返回正常中文回答。该预检证明当时 Ollama API 可用，不单独证明 DSH 已成功接入。
- DSH 实际验收（2026-12-10，用户确认成功）：
  1. DSH 设置/模型选择中成功使用该 Provider；
  2. 普通对话成功；
  3. 现有「推理联网」Agent 实际完成联网工具调用，工具结果返回后模型继续推理并回答。
- 验收结论：**本次测试覆盖的 DSH → Ollama → 联网工具执行 → 模型续答链路可用。** 这不等于多工具连续调用、复杂 Agent 工作流或长上下文稳定性已全面验收。
- 性能观察：用户在一次让模型整理网站内容的任务中，看到 **DSH 界面内置 TPS 显示约为 80 tokens/s**。这是 DSH UI 的运行时显示和单次实际使用观察，不是豆包测得的端到端平均速度，也不是标准化基准测试；不要据此推导所有任务的持续吞吐。
- 当前判断：Qwen3.5 9B 已可作为 DSH 中手动选择的本地聊天/联网推理模型使用。暂不需要为接入而新增插件或修改现有 Agent 工具权限。

### 2026-12-12 Ollama 运行状态与局域网预检快照

- 本节是 2026-12-12 豆包只读预检时点的环境快照，不覆盖 2026-12-10 已完成的本机 Ollama / DSH 接入验收。
- Ollama CLI 版本记录为 0.40.21；预检时 Ollama 守护进程未运行，TCP 11434 无监听。
- 模型目录 `H:\\AI\\models` 存在，`qwen3.5:9b-q4_K_M` 与 `qwen2.5:7b` 的 manifests 仍在。
- `OLLAMA_HOST` 未设置；`OLLAMA_MODELS=H:\\AI\\models`；`OLLAMA_ORIGINS=*`。
- Windows 网络类别为 Public；防火墙各配置文件保持启用，未发现 11434 入站端口规则或 ollama.exe 程序放行规则。
- 该预检全程只读：未启动 Ollama、未修改环境变量或网络类别、未创建防火墙规则、未配置路由器端口转发，也未改动模型目录。
- 当前决定使用 DSH Remote，因此以上局域网直连准备项保持不变；不将“预检时服务未运行”误解为模型已删除，也不推翻 2026-12-10 的 DSH 本机接入验收。

### 证据边界与后续注意

- 本地模型在 Ollama 中存在、可独立推理，与已接入 DSH 是不同验收层级；当前 Qwen3.5 9B 已完成 DSH 普通对话和一次联网工具调用验收。
- 模型支持工具调用，不代表它自身携带网页搜索、文件或 Shell 工具；工具由 DSH/Agent 提供并执行，模型负责识别工具、生成调用参数并根据返回结果继续推理。
- 本轮只确认现有「推理联网」Agent 的一次联网工具调用成功；未全面验证所有工具、复杂多步调用、长上下文、长时间运行或压力条件。
- `qwen2.5:7b` 仍保留在 Ollama 中，但本轮没有重新测试它，也没有将其接入 DSH。
- 不要重复执行 Ollama 升级、删除已删除的 DMeta 模型或仅为确认 Qwen3.5 存在而重做基础推理，除非环境发生变化或出现故障。

## 2. DSH Remote

- 插件版本：`ds-harness-remote 0.6.9`（历史档案版本值，本轮未重新核验安装版本）。
- 实际调用测试：用户于 2026-12-12 确认测试成功，桌面端本地 Ollama 模型可通过 Remote 调用。
- 会话归属：手机本机引擎会话仍保留在手机端；Remote 会话保留在电脑端。两者不是同一会话，也不应混淆。
- 验收边界：本次确认的是已测试范围内的桌面本地模型 Remote 调用链路可用；不扩展为所有模型、Agent、工具或复杂工作流均已全面验收。
- 连接依赖：Remote 断线时，手机端无法继续通过 Remote 使用桌面模型，这是该调用方式的正常依赖条件，不单独记为缺陷。
- 当前方案：DSH GO 需要使用桌面端 Ollama 时，采用 Remote；暂不启用 Ollama 局域网监听或手机端 LAN 直连。

## 3. OpenCode ACP

- OpenCode 版本记录：`2.4.5`（2026-12-08 档案值）。
- ACP 接入：已完成。
- 多个 ACP Agent：已注册。
- ACP 服务端口记录：`127.0.0.1:13189`（历史档案值）。
- 已有「推理联网」Agent。
- 关键概念：已有 DSH 作为 ACP Client 调用外部 Agent 的接入成果。DSH ACP Client 与 DSH ACP Server 是不同方向；不能因为前者已完成就声称后者也已具备。
- 后续调查接口时，应继承现有 ACP 成果，只核查真正未知的新能力，不从零重复审计 ACP 接入。

## 4. dsh-preset-tool-guard

- 版本：`0.1.2`
- 状态：正式验收结项。
- 已知验收结论：reasoning-web 的工具范围被限制为 `web_search`、`web_fetch`、`ask_user_question`；测试报告记录 dry-run/过滤相关验证。
- 详细验收时间、完整测试矩阵及日志应以原始验收报告为准；本页不补写未在当前档案中恢复的细节。

## 5. 已记录的插件与组件版本

以下为 2026-12-08 项目交接档案记录，不代表今天重新核验：

| 组件 | 版本 |
|---|---|
| DSH Desktop | 0.2.2-rc.5 |
| ds-harness-remote | 0.6.9 |
| dsh-ntr | 0.6.0 |
| dsh-preset-tool-guard | 0.1.2 |
| dsh-session-purge | 0.5.10 |
| dshmarket | 1.86.1 |
| @local/dsh-chat-preset | 1.0.1 |
| @local/dsh-standard-plus-preset | 1.0.0 |

## 6. ACP Prompt / Preset 的历史调查结论

历史审计记录称：当前相关会话走 OpenCode ACP，ACP Preset 使用 `complete:true`，由 ACP Agent 管理完整 system prompt；因此 DSH 原生 Persona 不会自动影响该 ACP Agent。OpenCode Agent 可独立配置 system prompt 或 Markdown 提示词。

**证据等级：历史审计结论，需在相关配置再次变更时复核。** 不应将其扩展成“所有 DSH 会话都不受原生 Persona 影响”。

## 7. 明确不应重复的工作

- 不要重新从零调查 DSH Remote 基础测试。
- 不要重新从零实施 OpenCode ACP 接入。
- 不要重新注册已有 ACP Agent。
- 不要重新做 `dsh-preset-tool-guard 0.1.2` 的正式验收，除非代码/配置发生变化或发现回归。
- 不要把 DSH ACP Client 与 ACP Server 混为一谈。
- 不要把历史档案值写成当前已重新实测值。
- 不要重复 Ollama 0.40.21 升级、DMeta Embedding 模型删除或 Qwen3.5 9B 的基础接入步骤；当前接入已完成最小验收。

## 8. 原始证据补录清单

以下资料的完整原文/日志尚未全部写入本库，后续应从原始聊天、报告或配置中补录，而不是凭摘要猜测：

- DSH 基准档案 V1.0 完整文本。
- DSH 项目交接档案 V1.0 完整文本。
- Remote 基础测试的具体步骤与返回。
- ACP 接入和各 Agent 注册的配置/验收证据。
- `dsh-preset-tool-guard 0.1.2` 完整验收报告（包括完整测试矩阵、时间与日志）。

## 9. DSH 原生 Agent：推理联网与日常聊天

- 记录日期：2026-12-11
- 关系：两个独立的 DSH 原生 preset；「日常聊天」以当前生效的「推理联网」为基底派生。它们不是同一个 Agent 的模式切换，也不是 ACP Agent。
- 名称与内部 ID：
  - 「推理联网」→ `reasoning-web`
  - 「日常聊天」→ `daily-chat`
- 使用约定：日常对话中用户说「推理联网」或「日常聊天」，通常是在指对应 Agent；涉及配置、日志、脚本、白名单或精确定位时，使用内部 ID，避免显示名与 ID 混淆。

### reasoning-web（推理联网）

- 原生 DSH preset，内部 ID：`reasoning-web`。
- 通过 `dsh-preset-tool-guard 0.1.2` 的 allowlist 限制工具范围；已验证白名单为 `web_search`、`web_fetch`、`ask_user_question`。
- 既有提示词和工具配置作为本次派生 Agent 的基底；本次核对证明创建 daily-chat 前后原版未变。

### daily-chat（日常聊天）

- 内部 ID：`daily-chat`；显示名：「日常聊天」；preset order：9。
- 配置位置：DSH desktop profile 的 `cordis.patch.yml`，独立新增 `preset-daily-chat` 条目；tool-guard 中独立新增 `allowlists.daily-chat`。
- 创建日期：2026-12-11。创建前备份文件名：`cordis.patch.yml.bak-20261211-201800-before-daily-chat`。
- 派生基底：创建时本机当前生效的 `reasoning-web`，不是 `standard-plus`。
- 提示词策略：只替换 persona 前缀/交互策略，使默认行为转为自然日常对话；普通交流不默认进入研究流程、不强制套报告结构、不无必要联网。保留主动思考、质疑和按需深度研究；用户明确要求查询、核实或研究，或问题涉及实时/重要事实时，仍可联网。
- 配置继承：`persona`、`time-context`、`tool-web`（`fetch: true`、搜索超时 60 秒）、`tool-ask-user`、compaction 组及其阈值均与 reasoning-web 一致。工具白名单同为 `web_search`、`web_fetch`、`ask_user_question`。没有新增文件读写、命令执行、子 Agent 等工具。
- 静态验收（豆包执行报告，2026-12-11）：YAML 解析和 DSH 官方 patch 校验脚本通过；新 preset 与白名单结构有效。
- 原版隔离核验（只读）：对创建前备份与当前配置进行 js-yaml 结构化比较，`reasoning-web.config` 深比较为全等、字段差异 0；原始 preset 文本块 62 行逐字符全等；reasoning-web 白名单完全不变。比较曾出现的 False 是截取范围包含新增 daily-chat 条目造成的假阳性，不是原版被修改。
- 默认项：执行报告称 `selectedDefault` 仍为 `reasoning-web`，默认模型仍为 `google / gemini-3.5-flash`；本次没有修改默认 Agent 或其他 Agent。
- 运行时状态：创建时未重启 DSH，因此当时新 preset 尚未加载；后续用户进行了实际对话测试，并反馈「没啥问题」。未提供逐条对话记录或运行日志，故记录为**用户反馈的初步运行验收通过**，不等同于独立复核全部工具调用和日志。
- 验收范围：日常交流自然度与按需研究能力已获用户初步认可；联网搜索/网页读取的完整运行时回归证据、tool-guard 对 daily-chat 的运行时日志证据未归档。若后续出现工具调用问题，再针对性复核，不预先重复审计。
- 安全边界：本次仅新增 preset 和对应白名单，不修改原版 reasoning-web，不修改默认 Agent，不改其他 Agent/插件/全局配置；未安装或卸载插件，未执行 DSH 重启，未写入本机以外的配置。

## 10. System Prompt 组装与上下文作用域

- 调查日期：2026-12-14。
- 调查方式：对本机 DSH 插件包、宿主 bundle 和相关源码进行只读检查；通过 `dsh-context 0.93.0` 查看会话请求重建视图。该视图不是 HTTP 抓包。
- `dsh-context` 是观察/展示工具，不是 System Prompt 注入源。它显示的 system prompt 来源标记较粗，不能仅凭其展示结果判断每段文本由哪个插件注入。
- DSH 的 System Prompt 由平台模板及多个插件/组件贡献的 section 组装，不应将整段内容视为单一 preset persona，也不应将所有上下文都归因于模型服务端。
- `dsh-harness-dev-context` 由 DSH Web App bundle 全局挂载；源码检查确认其向 System Prompt 添加 `harness:source`、`app:web-surface` 等内容，并提供对应 runtime context。检查到的插件实现没有 preset 级启用/禁用配置，也没有可用于按 Agent 关闭它的现成配置项。
- 源码中的作用域合并机制支持 scoped layer 以同名 section/context 覆盖 global layer；但本次没有实现或运行验证 shadow 插件，因此这只是源码机制结论，不代表按 Agent 屏蔽已在当前环境中可用。
- 本次调查未确认实际 HTTP request body 是否与本地重建视图逐字一致，也未确认模型服务端是否另行添加隐藏提示词。
- 证据边界：以上结论限于本次检查到的本机 DSH 版本、插件包和 bundle；升级或宿主实现变化后应重新核验。未将字符数统计、单次会话快照或未经验证的优化方案作为稳定技术资产。



## 11. DSH RC4 与 Prompt Inject 正式迁移

- 迁移日期：2026-12-20。
- 正式 DSH Desktop：由 `0.2.2-rc.5` 更新至 `0.3.0-rc.4`。
- 活动 `desktop` Profile：Prompt Inject 由 `0.1.8` 更新至 `0.1.9-rc.4`。
- 验收范围与结果：Prompt Inject 插件加载、模板保存与重启恢复、实际会话注入对照和设置页显示/交互全部通过。启用模板时测试文本注入一次，禁用时零次；设置页的模板列表、选择、启用/禁用、保存和重新进入后的状态恢复通过。用户确认整体验收完成。
- 迁移范围仅包括 DSH 宿主与 Prompt Inject；其他插件未换版，不属于本次迁移验收范围。E3 涉及的两个子代理插件未部署。
- 安装与锁文件：RC4 安装器退出码为 0；正式 Profile 离线锁文件生成与冻结锁安装完成，报告记录在线下载数为 0。离线锁文件结果与 E2 预演一致，仅替换 Prompt Inject 对应的 10 行。
- **隔离缓存生成（E1b）：** 使用只包含一个 GitHub 依赖的最小锁文件运行 `pnpm fetch --ignore-scripts`。该命令针对锁定 commit 归档发起一次 GET，验证归档与原锁文件 integrity 一致，然后写入隔离 store。没有安装插件、执行生命周期脚本，也没有触碰正式 Profile 或正式共享 store。
- **正式共享缓存补齐：** 本地 Python 脚本 `seed-offline-cache.py` 逐个校验缓存文件 SHA-512，只复制正式 store 中缺失的文件，再直接操作 pnpm SQLite `index.db`，将隔离 store 中目标 GitHub 依赖的 `not-built` 条目追加到正式库 `package_index` 表。原有 `built` 键保留，且脚本核对了其值没有变化。
- **事务与回滚边界：** 脚本使用 `BEGIN IMMEDIATE` 开启 SQLite 事务；插入缺失条目并核对原 `built` 键后，由 Python `sqlite3` 上下文管理器提交。事务内异常会回滚数据库写入。正式 `index.db` 修改前没有单独备份；缓存文件复制发生在 SQLite 事务之外，若文件已复制而数据库事务随后回滚，文件不会被事务撤销，可能留下未被索引引用的内容。此次迁移已成功完成。
- 脚本环境：Python `3.13.15`；脚本 SHA-256：`D08FBABC7A8E806AF86EAABDEA34D36C825DE217B9A2B9130E08498E130BD09E`。脚本本机留存于用户 Documents 下的 Codex 工作目录（`work/dsh-migration-media/seed-offline-cache.py`）；公开仓库不保存其源码或包含用户名的绝对路径。
- 该步骤属于本次迁移的自定义 SQLite 缓存操作，不是 pnpm 官方 CLI 提供的标准索引修复命令。当前记录依据用户对脚本的说明，未独立审计源码；未来若要复用，必须先重新审查脚本、pnpm 版本、store 版本和数据库格式。
- 配置状态：验收时将全局默认恢复为「不注入」，保留原有 Lead 分配；用户后续自测的模板和模式分配没有被清理操作改动。
- 回滚：旧版安装介质、RC4 安装介质、候选插件包和正式回滚备份在本机留存；完整恢复演练尚未执行。该演练未作为本次迁移验收的阻断条件。
- 清理状态：5 个实验目录和 5 份中间文件已从工作区移出，集中存放在本机归档 `DSH-RC4-test-archive-20261220-192918`；工作区内迁移报告、验收记录、锁文件差异、新旧安装介质和正式回滚备份继续保留。历史 QA 事故现场保持原位。
- 详细记录：[DSH RC4 与 Prompt Inject 正式迁移记录](reports/2026-12-20-dsh-rc4-prompt-inject-migration.md)。
