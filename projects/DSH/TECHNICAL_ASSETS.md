# DSH 已有技术资产与验收索引

- 整理日期：2026-12-09
- 本文用于防止后续 Agent 将已完成工作误判为待办。具体实施细节以原始测试报告、配置和提交记录为准；本页不替代原始证据。

## 1. DSH Remote

- 插件版本：`ds-harness-remote 0.6.9`
- 状态：基础测试已完成。
- 边界：测试通过不等于完整双端模型流已验证。不得把“Remote 已测”扩大解释为手机端已能完整调用本机模型/Agent 的全部能力。

## 2. OpenCode ACP

- OpenCode 版本记录：`2.4.5`（2026-12-08 档案值）。
- ACP 接入：已完成。
- 多个 ACP Agent：已注册。
- ACP 服务端口记录：`127.0.0.1:13189`（历史档案值）。
- 已有「推理联网」Agent。
- 关键概念：已有 DSH 作为 ACP Client 调用外部 Agent 的接入成果。DSH ACP Client 与 DSH ACP Server 是不同方向；不能因为前者已完成就声称后者也已具备。
- 后续调查接口时，应继承现有 ACP 成果，只核查真正未知的新能力，不从零重复审计 ACP 接入。

## 3. dsh-preset-tool-guard

- 版本：`0.1.2`
- 状态：正式验收结项。
- 已知验收结论：reasoning-web 的工具范围被限制为 `web_search`、`web_fetch`、`ask_user_question`；测试报告记录 dry-run/过滤相关验证。
- 详细验收时间、完整测试矩阵及日志应以原始验收报告为准；本页不补写未在当前档案中恢复的细节。

## 4. 已记录的插件与组件版本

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

## 5. ACP Prompt / Preset 的历史调查结论

历史审计记录称：当前相关会话走 OpenCode ACP，ACP Preset 使用 `complete:true`，由 ACP Agent 管理完整 system prompt；因此 DSH 原生 Persona 不会自动影响该 ACP Agent。OpenCode Agent 可独立配置 system prompt 或 Markdown 提示词。

**证据等级：历史审计结论，需在相关配置再次变更时复核。** 不应将其扩展成“所有 DSH 会话都不受原生 Persona 影响”。

## 6. 明确不应重复的工作

- 不要重新从零调查 DSH Remote 基础测试。
- 不要重新从零实施 OpenCode ACP 接入。
- 不要重新注册已有 ACP Agent。
- 不要重新做 `dsh-preset-tool-guard 0.1.2` 的正式验收，除非代码/配置发生变化或发现回归。
- 不要把 DSH ACP Client 与 ACP Server 混为一谈。
- 不要把历史档案值写成当前已重新实测值。

## 7. 原始证据补录清单

以下资料的完整原文/日志尚未全部写入本库，后续应从原始聊天、报告或配置中补录，而不是凭摘要猜测：

- DSH 基准档案 V1.0 完整文本。
- DSH 项目交接档案 V1.0 完整文本。
- Remote 基础测试的具体步骤与返回。
- ACP 接入和各 Agent 注册的配置/验收证据。
- `dsh-preset-tool-guard 0.1.2` 完整验收报告（包括完整测试矩阵、时间与日志）。
