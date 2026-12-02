# 09. 上下文溢出了，生成摘要的请求也超限怎么办？

[返回目录](../README.md) · [08. 压缩投影](08-compaction-projection.md)

## 面试主问

上一轮看起来还没到压缩线，用户这次上传了大附件，Provider 直接拒绝请求。接着用于压缩的模型也报窗口超限。你会怎样让会话继续，又怎样保住用户的原始需求？

## 60–90 秒口述答案

MiMo 有两个触发点。循环内可以根据上一轮用量提前处理，模型请求也可能收到 Provider 的窗口超限。主会话在这两条路径优先尝试用现有 Checkpoint 重建。没有可用边界时，可以启动或等待 Checkpoint writer，再根据结果选择压缩。压缩处理收到 overflow 标记时，会先缩减超大工具结果、剥离内联媒体，再去生成摘要。摘要仍溢出且已有压缩标记时，代码会保存一份最小恢复指引，告诉模型按会话和消息 ID 查 history。原始大输入继续保留在历史，但不会作为完整新 User 自动重放。这样能降低再次超限的概率，续跑时还可以找回必要的文本、路径或局部证据。

## 先判断走哪条路

| 触发点 | 判定依据 | 在主会话中的处理 |
| --- | --- | --- |
| 预防性处理 | 已完成 Assistant 的用量跨过工作窗口阈值 | 优先重建，普通 fallback 标记会进入压缩流程 |
| Provider 实际拒绝 | 模型处理器报告 `overflow` | 同样先尝试重建。创建压缩标记时带 `overflow: true`，让压缩输入做额外缩减 |

非主 Actor 在对应分支创建带自身 `agentID` 的压缩边界，窗口处理按 Actor 查历史。这里说的是常规路径，代码里还对内部有界计算和 fork 执行做了分支处理。 [主动阈值和非主 Actor](../MiMo-Code/packages/cli/src/session/prompt.ts#L5623-L5667) · [Provider 溢出路径](../MiMo-Code/packages/cli/src/session/prompt.ts#L6446-L6517)

`rebuildEnsuringCheckpoint` 先尝试使用磁盘上已有的 Checkpoint。若既有文件也有有效边界，但插入重建标记失败，返回 `insert-failed`，调用方不转进压缩。若没有 Checkpoint，或磁盘上只有尚无边界的空模板，就检查 writer 是否在运行，按需启动并有界等待。等待失败或配置关闭相应能力时，调用点可以写压缩标记。`create` 只写标记，摘要请求由后续识别该标记的循环执行。 [重建顺序与等待](../MiMo-Code/packages/cli/src/session/prompt.ts#L1005-L1109) · [主动 fallback 分支](../MiMo-Code/packages/cli/src/session/prompt.ts#L5683-L5724) · [识别标记并压缩](../MiMo-Code/packages/cli/src/session/prompt.ts#L5553-L5576)

## 生成摘要也失败时

当 `input.overflow` 为真，压缩会缩减大工具结果，并用 `stripMedia` 把符合内联媒体条件的文件 Part 变成提示文本。若压缩 Agent 配有专用模型，这条路径也可选择该模型。这样减少的是摘要请求体积，摘要仍可能失败。 [摘要模型与输入](../MiMo-Code/packages/cli/src/session/compaction.ts#L393-L417) · [媒体占位转换](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1156-L1174)

摘要再次溢出时，有 `compaction` Part 的路径会把简短历史指引写进摘要 Assistant，并继续生成投影。没有这个 Part 时记录错误并回滚。空摘要、重复输出等失败也有回滚分支，会移除失败压缩的合成标记，让先前上下文能继续使用。最小摘要里包含会话与最近有效用户消息的定位。 [再次溢出与回滚](../MiMo-Code/packages/cli/src/session/compaction.ts#L479-L538) · [最小摘要](../MiMo-Code/packages/cli/src/session/compaction.ts#L225-L227)

下面是最小摘要写入后，处理器用于进入投影生成的状态。 [源码](../MiMo-Code/packages/cli/src/session/compaction.ts#L510-L527)

```ts
const fallback = buildOverflowSummaryFallback({
  sessionID: input.sessionID,
  messageID: requestUser.info.id,
})
processor.message.error = undefined
processor.message.finish = "stop"
processor.message.time.completed ??= now
yield* session.updateMessage(processor.message)
yield* session.updatePart({
  id: PartID.ascending(),
  messageID: msg.id,
  sessionID: input.sessionID,
  type: "text",
  text: fallback,
  time: { start: now, end: now },
})
fallbackSummary = fallback
outcome = "continue"
```

## 面试官追问

**如果最大的一块就是刚收到的用户消息，还要原样重放吗？** 我会先把用户要求和重附件拆开处理。当前压缩投影保留摘要和压缩期间的新尾部，先前的超大用户轮不会自动复制成一条新请求。条件允许时，代码加入一条合成继续提示，提示按路径或用 `history` 查材料。对于恢复工作，先找需求原文，再按范围读取附件或请用户缩减材料。路径与消息 ID 只提供查找入口，附件能否再次读取取决于存储和模型限制。 [摘要的原始历史提示](../MiMo-Code/packages/cli/src/session/compaction.ts#L237-L247) · [自动继续](../MiMo-Code/packages/cli/src/session/compaction.ts#L617-L667)

**Codex 的公开实现怎样处理同类问题？** 在固定的 Codex 提交 `a3bca8a` 中，继续执行的 turn 可以按 token 状态决定是否在轮内压缩。其局部摘要实现遇到 `ContextWindowExceeded`，如果输入项多于一项，就移除最旧历史项、重置重试计数，再尝试摘要。只剩一项时返回错误。这条结论针对 `compact.rs` 的本地摘要分支。其自动压缩入口还会按配置和 Provider 能力分派到其他实现。两边可以对比「继续缩减摘要输入」与「留下历史定位后继续」对上下文保真度的影响。 [Codex 轮内触发](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L802-L839) · [Codex 实现分派](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L1918-L1971) · [Codex 摘要溢出分支](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact.rs#L356-L373)

## 怎样验证

先区分两个断言。writer 成功时写入 Checkpoint 边界；关闭 Checkpoint 且摘要为空时，压缩标记应被撤回，原上下文仍可读。若要专门验证摘要也溢出的分支，可让模型桩对正常请求和摘要请求分别返回窗口超限，检查最终投影是否含历史定位，并抓取续跑请求确认没有重复发送原大附件。前两个场景已有对应测试，最后一个是根据分支设计的复现。 [空摘要回滚测试](../MiMo-Code/packages/cli/test/session/auto-overflow-writer-first.test.ts#L320-L370) · [writer 成功测试](../MiMo-Code/packages/cli/test/session/auto-overflow-writer-first.test.ts#L549-L636)
