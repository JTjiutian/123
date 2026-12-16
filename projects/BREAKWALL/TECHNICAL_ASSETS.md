# 破墙计划技术资产与插件台账

- 更新日期：2026-12-16
- 用途：记录当前项目实际使用的原生能力、第三方插件、版本、职责、证据和维护风险。
- 证据边界：版本和配置状态来自用户提供的部署/验收报告及当前项目档案；本次 V0.4 手动部署状态由用户确认，未直接读取 DSH 本机配置或核验新会话运行态。

## 1. 当前组合关系

```text
DSH Desktop / Profile
  ├─ DSH 原生 preset / subagent 能力
  │    ├─ lead
  │    ├─ worker
  │    └─ reader
  ├─ dsh-subagent-preset-select@1.9.0
  │    └─ 提供原生 Lead / Worker / Reader preset 选择
  └─ dsh-prompt-inject@0.1.8
       ├─ 使用 DSH 原生 systemPrompt.section 扩展点
       ├─ 通过 presetSelections 按 preset ID 选择模板
       └─ 仅 lead → 破墙计划-Lead（当前内容 V0.4；手动部署由用户确认）
```

`dsh-preset-tool-guard@0.1.2` 是当前 DSH 环境中的相关插件，但现有证据只确认其对 `reasoning-web` 的工具范围控制；没有证据证明它是 Lead 提示词注入链路的直接依赖。

## 2. 插件 / 组件清单

| 名称 | 类型 / 来源 | 版本 | 本项目用途 | 状态与证据 |
|---|---|---:|---|---|
| DSH 原生 preset / subagent | DSH 原生能力 | DSH Desktop 0.2.2-rc.5（历史环境基准） | Lead、Worker、Reader 角色与子 Agent 体系 | preset ID `lead`、`worker`、`reader` 已通过 `agentPresets/list` 实测确认 |
| `dsh-subagent-preset-select` | 第三方 DSH 插件 | 1.9.0 | 提供原生角色 preset 选择能力 | 已安装；版本与职责来自用户提供的当前状态记录 |
| `dsh-prompt-inject` | 第三方 DSH 插件；[上游仓库](https://github.com/379385796-sys/dsh-prompt-inject) | 0.1.8 | 将独立模板按 preset 注入 system prompt | 隔离验收通过；正式 Profile 已安装；用户目视确认设置页正常 |
| `dsh-preset-tool-guard` | 第三方 DSH 插件 | 0.1.2 | 当前环境中控制 `reasoning-web` 工具范围 | 已正式验收；不是已证实的 Lead 提示词注入直接依赖 |

## 3. Lead 提示词交付物

- 当前提示词正文：[PROMPT_LEAD_V0.4_CANDIDATE.md](PROMPT_LEAD_V0.4_CANDIDATE.md)。文件名保留 CANDIDATE 是版本归档时的名称；用户已确认将其正文手动粘贴并保存到 Lead 模板，按用户报告记录为当前内容。新会话运行态尚未独立核验。
- 回退基线：[PROMPT_LEAD_V0.3.md](PROMPT_LEAD_V0.3.md)。该版本于 2026-12-15 部署，保留为历史版本和回退参考。
- 两份文件只保存 Lead 专属提示词正文及版本状态，不包含 DSH 运行时框架指令、模型固定身份信息或工具说明；完整 system prompt 由运行环境和多个组件共同组装。

## 4. dsh-prompt-inject@0.1.8 验收摘要

### 隔离环境验收（2026-12-15）

- 安装包 SHA-256：`d4f0f7ef8374ee2e71e30daf58d44305ef4ae655dd828d9ba6664acb0114a6ef`。
- 隔离环境内加载成功。
- Lead 最终 system prompt 中测试 marker 恰好出现一次。
- Worker / Reader marker 均为 0。
- 首轮前切换 preset 可跟随当前 preset；首轮后切换被 `agent-preset/locked` 拒绝。
- 冷启动后模板与 Lead 映射保留。
- 卸载成功，原生预设未受影响；卸载后 patch 配置残留被 Loader 忽略，运行时 namespace 与 marker 消失。
- 正式 Profile 对照哈希未改变。
- 设置页 GUI 视觉检查最初未完成；后续用户目视确认正式设置页正常显示。

### 正式 Profile 安装与 V0.3 部署（2026-12-15）

- 正式 Profile：`C:\Users\Dong\.dsh\profiles\desktop`。
- 安装版本：`dsh-prompt-inject@0.1.8`。
- 安装前备份目录：`C:\Users\Dong\.dsh\profiles\desktop\_backup-20261215-023750-before-prompt-inject`。
- 安装包：`H:\AI\工作区\默认\_prompt-inject-qa\dsh-prompt-inject-0.1.8.tgz`。
- 安装包 SHA-256 与隔离验收包一致。
- 安装阶段 `cordis.patch.yml` 与安装前备份逐字节一致；未修改原生 preset 声明。
- 全局 `activeTemplate` 为空，未启用全局默认模板；通过 `presetSelections` 仅将 `lead` 绑定到 Lead 模板，其余已列 preset 映射为 `none`。
- 正式运行态 `settings/describe` 未直接取得；隔离环境同版本证据可作参考，不能冒充正式 Profile 运行态 RPC 实测。

## 5. 重要维护风险

### 5.1 本地 file: dependency

正式 Profile 的 dependency 记录使用本机 TGZ 的 `file:` 路径：

`H:\AI\工作区\默认\_prompt-inject-qa\dsh-prompt-inject-0.1.8.tgz`

若迁移或清理该目录，本地依赖路径可能失效。后续迁移时应先检查并处理 dependency 引用；可评估改为固定 npm 版本引用，但当前没有执行此变更。

### 5.2 插件卸载后的配置残留

隔离验收发现，卸载插件不会自动清理 `cordis.patch.yml` 中由 configEditor 写入的 override 行。Loader 会忽略残留，因此卸载后无运行时效果；若要彻底清理，需人工删除对应配置块。清理前必须备份并核对范围。

### 5.3 多组件组合兼容性

DSH、preset 插件和提示词注入插件分别升级时，可能影响：
- 原生 preset ID 或选择机制；
- `systemPrompt.section` 扩展点；
- presetSelections 映射；
- Lead 与 Worker / Reader 的提示词隔离；
- 插件卸载、配置清理和冷启动行为。

升级后应按实际变更范围做针对性回归，不要默认单个插件加载成功就代表整条链路正常。

## 6. 不应重复的工作

- 不要在没有环境变化或回归迹象时，重新从零评估 `dsh-prompt-inject@0.1.8` 的隔离安装、marker 注入和卸载基础测试。
- 不要为了注入 Lead 提示词而重声明整套原生 Lead preset；此前评估认为维护成本高且容易丢失原生插件行。
- 不要把 `dsh-preset-tool-guard` 对 reasoning-web 的工具过滤验收误认为 Lead 注入验收。
- 不要把用户提供的部署报告描述成当前刚刚独立读取本机配置的结果。
