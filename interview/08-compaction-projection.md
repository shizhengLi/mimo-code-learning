# 08. 自动压缩究竟留下了什么？

[返回目录](../README.md) · [07. 上下文窗口预算](07-context-window-budget.md)

## 面试主问

用户问的是「改完 API 后继续补测试」，中间已经做了二十轮搜索和测试。压缩完成以后，模型还能拿到哪些信息？直接保留最近十条 Message 有什么问题？

## 60–90 秒口述答案

MiMo 的压缩要分边界、摘要和后续请求的投影看。会话先写一个带 `compaction` Part 的边界。循环处理该边界时，压缩 Agent 用有效历史生成摘要，边界上再保存摘要消息 ID、触发原因、文件清单，以及压缩期间新到消息的尾部范围。尾部按用户轮分组，从最新组往前按预算纳入，组内超大的工具结果可以保留调用身份并把正文换成提示。下一次组装请求时，代码使用摘要和尾部重建模型可见窗口，原历史可以另查。这比按任意条数截断更容易保持用户需求、工具观察和后续回复的关联。主会话主动达到阈值时还可能先走 Checkpoint 重建，所以得先确认命中了哪条路径。

## 从压缩标记到模型输入

1. **标记和生成是两步。** `SessionCompaction.create` 写入合成用户消息和 `compaction` Part，带上 Actor 范围、`auto` 与 `overflow`。主循环发现当前用户消息带这个 Part 时，改调 `compaction.process`。摘要输入复用合成边界之前的有效历史，已经被旧边界移出模型窗口的原始历史不会自动加回来。 [标记写入](../MiMo-Code/packages/cli/src/session/compaction.ts#L727-L763) · [循环分派](../MiMo-Code/packages/cli/src/session/prompt.ts#L5553-L5576) · [摘要输入](../MiMo-Code/packages/cli/src/session/compaction.ts#L321-L354)
2. **读文件清单时要知道它保留什么。** `buildFileManifest` 从 Patch 和已完成的读写工具提取近期文件路径和动作，例如读过某个范围、写过新文件。清单上限为 5 个文件，正文仍要重新查。生成的投影记录摘要及其消息 ID、触发标签、文件清单和尾部范围，并以 call ID 标识尾部中被缩减的大工具结果。 [文件清单](../MiMo-Code/packages/cli/src/session/compaction.ts#L92-L156) · [投影字段写入](../MiMo-Code/packages/cli/src/session/compaction.ts#L594-L614)
3. **尾部只对压缩期间新到的消息算账。** 摘要生成结束后，代码重新读取同一 Actor 的历史。快照之后到达的消息交给 `buildTail`，每遇到用户消息就开启一组。它从最新组往前，估算序列化后的模型消息成本，超过预算立刻停止。默认尾部预算是 40,000；完成结果的估算用量超过 8,000 时，才会在这个路径中缩减其输出。 [新到消息切片](../MiMo-Code/packages/cli/src/session/compaction.ts#L540-L551) · [分组、缩减与预算](../MiMo-Code/packages/cli/src/session/compaction.ts#L158-L213) · [默认常量](../MiMo-Code/packages/cli/src/session/compaction.ts#L53-L56)
4. **投影在构造模型消息时生效。** `compactionProjection` 找到最新的版本 1 边界，按摘要、保留尾部和其后消息重组，并用指定 call ID 恢复缩减提示。读取普通会话历史与构造模型请求有不同的路径，依据后者才能确认下一轮真正能看到什么。 [投影读取](../MiMo-Code/packages/cli/src/session/message-v2.ts#L776-L830) · [模型消息入口](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1048-L1069)

尾部装载按整组估算。超预算时停止，最新一组本身太大也可能让尾部为空。 [源码](../MiMo-Code/packages/cli/src/session/compaction.ts#L198-L212)

```ts
const rounds = groupByApiRound(input.messages)
const kept: MessageV2.WithParts[][] = []
let used = 0
for (let i = rounds.length - 1; i >= 0; i--) {
  const round = shrinkLargeToolResults(rounds[i])
  const cost = Token.estimate(
    JSON.stringify(yield* Effect.promise(() => MessageV2.toModelMessages(round, input.model, {
      languageProvider: input.languageProvider,
    }))),
  )
  if (used + cost > (input.budget ?? COMPACTION_TAIL_BUDGET)) break
  kept.unshift(round)
  used += cost
}
return kept.flat()
```

## 面试官追问

**为什么不能按条数裁剪？** 想象一组消息包含用户补充、工具读取、结果和 Assistant 的结论。如果切在中间，模型可能只看到结论，找不到该结论满足的是哪条用户要求，也可能在对请求消息做转换时割断工具调用与结果的关联。MiMo 用用户消息开组。实现里虽叫 `groupByApiRound`，它并未解析每一次网络调用，分组依据是会话消息的角色。 [分组实现](../MiMo-Code/packages/cli/src/session/compaction.ts#L158-L167)

**Claude Code 怎么比？** Anthropic 公开文档描述了接近自动压缩窗口时生成会话摘要，也支持用 `/compact` 指定保留重点，或用项目规则文件给出压缩指令。对 MiMo 我可以进一步指出尾部如何从压缩快照之后选取，以及结果按哪个 call ID 缩减。面试中比较具体行为时，MiMo 的组边界和数值应以这里的源码为依据。 [Claude Code 上下文管理](https://code.claude.com/docs/en/how-claude-code-works)

## 怎样验证

仓库测试给两组不同成本的用户轮，断言只保留装得下的最新完整组。另有用例断言文件清单只描述读写及范围，和超大工具结果替换后仍有可用元数据。调小尾部预算，再把最新组变大，可以检验空尾部的边界条件。 [压缩投影测试](../MiMo-Code/packages/cli/test/session/compaction-projection.test.ts#L74-L151)
