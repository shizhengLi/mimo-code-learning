# 03. 一个流式响应如何变成可保存的会话消息？

[返回目录](../README.md) · [02. Agent Loop](02-agent-loop.md)

## 面试主问

终端已经显示「定位到导出字段」，随后服务端被重启。重开会话时，这段文字和半截工具调用分别会是什么状态？

## 60–90 秒口述答案

MiMo 把一条 Assistant 响应拆成多个 Part，例如文本、推理、工具调用和步骤边界。LLM 层把 SDK 的模型流交给处理器。文本到来时，处理器在第一个有效 delta 建立持久 Part，之后在内存累积文字，把每个 delta 发到事件总线，结束或有机会执行清理时再写完整 Part。所以 UI 看见的增量可能领先于数据库。工具调用则按 call ID 找到对应 Part，记录输入和结果，数据库事务保护身份和已结算状态。可执行清理的中断会收尾，进程直接退出留下的孤儿工具由后续的受限扫描修复。即使历史里还留有未完成的 Tool Part，构造下一次模型输入时也会给它配上中断错误，维持调用和结果的配对。

## 文本和工具为什么用两条写入路径

**文本走实时增量和完整状态。** `text-start` 在内存构造一个空 Part。第一段非空 `text-delta` 到来时，处理器先持久化 Part，再把文字拼到 `currentText.text`。每段增量调用的 `Session.updatePartDelta` 只发布 `PartDelta` 事件。处理器收到 `text-end` 再更新完整 Part。假设两段分别是「定位到」和「导出字段」，终端可以已经显示完整句子。如果进程在全文写入前被强制终止，数据库没有逐段保存这些文字的保证。 [文本事件](../MiMo-Code/packages/cli/src/session/processor.ts#L820-L882) · [发布增量](../MiMo-Code/packages/cli/src/session/session.ts#L1067-L1075) · [完整 Part 更新](../MiMo-Code/packages/cli/src/session/session.ts#L775-L791)

增量函数的实现只有一次事件发布。 [源码](../MiMo-Code/packages/cli/src/session/session.ts#L1067-L1075)

```ts
const updatePartDelta = Effect.fnUntraced(function* (input: {
  sessionID: SessionID
  messageID: MessageID
  partID: PartID
  field: string
  delta: string
}) {
  yield* bus.publish(MessageV2.Event.PartDelta, input)
})
```

**工具走有身份的状态更新。** `tool-input-start` 创建或找到 `pending` Part，并记录模型侧 call ID 到内部 Part ID 的对应。收到 `tool-call` 后，已解析参数进入 `running` 状态。结果和错误分别由 `completeToolCall` 与 `failToolCall` 写入。`running` 表示调用已进入处理流程，本地执行另有 `execution` 标记。事务检查会话、消息、Part 与调用的身份，并阻止迟到更新把 `completed` 或 `error` 改成另一种状态。 [工具事件](../MiMo-Code/packages/cli/src/session/processor.ts#L614-L718) · [结果与错误](../MiMo-Code/packages/cli/src/session/processor.ts#L437-L500) · [工具事务](../MiMo-Code/packages/cli/src/session/session.ts#L749-L773)

## 断流后的三个观察点

| 故障现场 | 源码行为 | 可以观察什么 |
| --- | --- | --- |
| 当前处理器还有机会执行清理 | `cleanup` 收尾当前文本，将仍为 `pending` 或 `running` 的工具清理为中断错误 | 完整 Part 更新或工具错误记录 |
| 进程退出，清理没有运行 | `sweepOrphanToolParts` 修复主会话孤儿。普通扫描要求主会话空闲，退出阶段的扫描使用已捕获的消息 ID | 历史里挂起的工具变成错误，仍在执行的子 Agent 工具不在扫描范围 |
| 构造模型输入时，历史还有未结算工具 | `toModelMessagesEffect` 按原 call ID 构造 `output-error` | 模型收到配对结果。原始数据库行的更新仍由前两条路径处理 |

[处理器清理](../MiMo-Code/packages/cli/src/session/processor.ts#L889-L957) · [孤儿扫描](../MiMo-Code/packages/cli/src/session/prompt.ts#L3700-L3764) · [模型输入投影](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1276-L1362)

## 面试官追问

**在途编辑工具被清理成 error，能认定文件没改吗？** 要独立确认工作区状态。工具可能写完文件后失去结果回传，数据库只能记录运行时掌握的结果。对于编辑，可以核对 Git diff 和目标文件。对于外部写入，可以查询操作记录。设计新的写接口时，也可以用业务幂等键确认同一操作是否生效。

**如果要求断电后一个字也不能丢，怎么改？** 先明确流式文本的可恢复要求，再比较每段写入、按批刷盘和使用事件日志。现有实现允许先发布增量，再写入完整文本。若引入批量写入，可以测首字延迟、数据库写放大和断电后可能丢失的已展示文字量，按恢复要求确定刷盘频率。

## 怎样验证

仓库测试先构造一个 `running` Tool Part，再调用孤儿扫描。空闲会话的用例断言它变成 `error`，错误文本为 `Tool execution aborted`，带有 `interrupted` 标记，并保留原有开始时间。紧接着的用例验证 busy 时保留在途工具。要验证实时事件与落盘的区别，可以在模型桩发出 `text-delta` 后暂缓发送 `text-end`，分别读取订阅事件与持久化 Part。 [孤儿扫描正反用例](../MiMo-Code/packages/cli/test/session/prompt-orphan-tool-parts.test.ts#L217-L263)
