# 豆包桌面客户端 GCU / Computer Use 故障事件

- 事件日期：2026-12-09
- 记录类型：独立技术事件（非项目）
- 事件归属：豆包桌面客户端自身运行环境及 GCU / Computer Use
- 技术排查状态：已结案
- 根因状态：未定位
- 来源：用户提供的《豆包桌面客户端 GCU / Computer Use 故障排查结案报告》V1.0
- 记录性质：根据结案报告整理的脱敏摘要；不是新的测试报告

## 1. 事件范围与归属

本次故障发生在豆包桌面客户端自身的 GCU / Computer Use 运行环境，不属于 DSH 项目，也不是 DSH 的 GCU 运行环境。

排查最初由 Edge 扩展未出现在用户真实浏览器中引起。调查发现，豆包 GUI 最初运行在独立 RDP / PIP 登录会话（Session 2），而用户真实 Edge 位于 Session 1，且豆包使用虚拟盘镜像。用户随后在真实 Edge 中自行安装扩展，原始扩展安装任务已解决。

该会话隔离发现可以解释最初的扩展安装位置问题，但不能直接解释后续 GCU 原生接口故障。两者应分别看待。

## 2. GCU 故障现象

核心持续故障：

`gcu.listWindows('msedge')` 和 `gcu.listWindows('MSEdge')` 均返回：

```text
OPERATION_FAILED
bad conversion
details: { category: 7, code: 0, message: "bad conversion" }
```

GCU 并非整体不可用。排查期间确认部分接口和能力仍然可用，详见下文。

## 3. 关键排查与验证结果

以下为结案报告中有持续复用价值的关键结果。细节以原始结案报告为准。

| 检查项 | 实际结果 | 证据边界 |
|---|---|---|
| 豆包 GUI 与真实 Edge 的会话环境 | 最初分别位于 Session 2 与 Session 1 | 解释最初扩展安装位置差异，不证明 GCU 故障根因 |
| 原始 Edge 扩展安装任务 | 用户在真实 Edge 中自行安装后解决 | 与后续 `listWindows` 故障分开记录 |
| GCU Runtime 重启 | 豆包主进程与 GCU Runtime 均重建；新 Runtime PID 为 28708 | 重建 Runtime 后，`listWindows` 仍失败 |
| `listApps()` | 重启后成功，返回 185 条应用记录 | 证明 GCU 并非整体不可用 |
| `getApp('MSEdge')` | 成功返回 AppImpl；窗口 ID 66216；获得 AX 树只读观察结果 | 未验证点击、输入、快捷键等交互动作 |
| AxService 就绪假设 | 观察到 AxService 启动后等待约 21 秒，再调用 `listWindows` 仍失败 | 冷启动或未就绪不能充分解释故障；不能证明 AxService 完全无关 |
| Windows Session | 检查时 Doubao 主进程、GCU Runtime 和目标 Edge 均为 Session 1 | 相同 Session 不等于已证明 Window Station / Desktop 完全相同 |
| ExecutionContext / 子 Agent | 新 ExecutionContext 创建成功，但子 Agent CU 调用被策略层拒绝：`Computer Use is only available to MainAgent` | 请求未进入 NativeTransport，不能用于判断原生 GCU 通道 |
| 参数大小写对照 | `msedge` 与 `MSEdge` 返回相同错误对象 | 大小写不是已观察到的触发差异；不能证明参数契约完全无关 |
| JS 封装源码 | `listWindows` 参数经简单字符串检查后传入原生调用；异常栈在 NativeTransport 的 `unwrap` 阶段，早于 JS `readWindows` | 只能定位到调用 / 响应路径的可见边界，不能据此认定 NativeTransport 是根因 |
| 本地二进制字符串 | `aha_cua.dll` 中发现一处 `bad conversion` 字符串 | 没有证据证明该字符串与 `cu.listWindows` 直接关联 |

最终参数对照测试期间，GCU Runtime PID 保持为 28708，错误仍为 `OPERATION_FAILED / bad conversion`，details 为 `category: 7, code: 0`。

## 4. 已确认结论

1. 原始 Edge 扩展安装位置问题已解决；它与后续 GCU 接口故障不是同一个结论。
2. 豆包 GCU 部分功能可用：`listApps()`、`getApp('MSEdge')`、当前窗口绑定和 AX 树只读观察均已验证。
3. `listWindows` 在多次调用、Runtime 重建、AxService 等待、同 Session 检查及参数大小写对照后仍持续失败。
4. 子 Agent 不具备 Computer Use 调用权限；该权限拒绝不能作为原生调用故障的证据。
5. JS 层 `readWindows` 不是本次异常的直接抛出位置；可见调用栈显示异常在 NativeTransport 的 `unwrap` 阶段发生。

## 5. 未解决事项与根因边界

**根因未定位。**

现有证据支持将故障范围描述为：`cu.listWindows` 对应的原生调用 / 响应路径异常。现有材料不足以进一步确定失败发生在原生 Handler、内部数据转换、原生响应封装还是 NativeTransport 响应转换。

目前缺少 GCU 原生 Handler 源码、原生符号表 / PDB、协议 IDL，以及足以定位失败步骤的原生日志。因此不得将问题武断归因于某个 DLL、AxService 或 Windows API。

以下能力也没有验证：点击、输入、快捷键等实际交互动作；不能据 `getApp` 成功推断这些动作可用，也不能认定 `getApp` 能完整替代 `listWindows`。

## 6. 结案与重新评估条件

- 技术排查：已结案，停止常规重复排查。
- 根因：未定位。
- 当前不建议继续重复调用、重启、切换桌面或扩大无目标的二进制字符串搜索。
- 只有获得 GCU 原生源码、符号信息、官方诊断日志或后续版本修复信息等新证据时，才重新评估。

## 7. 安全与来源说明

本记录为面向公开仓库的脱敏摘要，不包含密钥、令牌、账号凭证、私人浏览内容或完整原始日志。PID、时间和错误码仅保留用于理解关键验证结果。

原始结案报告由用户在 2026-12-09 提供，版本 V1.0。此摘要不替代原始报告；若后续需要复核完整调用栈、时间线或逐项操作记录，应回到原始报告核对。
