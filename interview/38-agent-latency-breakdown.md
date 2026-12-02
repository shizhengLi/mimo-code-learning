# 38. 同一个任务突然慢了三倍，怎么分段排查？

> 对应 README 第 38 题。面试主题是时钟边界、重试与关键路径定位。

## 面试主问

昨天一个修复任务 40 秒完成，今天要 120 秒，缓存命中率没变。你从哪些信号开始查？怎样证明是某个阶段拖慢的？

## 60–90 秒口述答案

我会先画一份时间账，用同一个 turn 关联提交、领取、各步模型调用、工具开始结束、压缩、重试和完成。Processor 已经会记录 step 的首个 reasoning 或 text 增量、结束耗时与输入输出 token。这个首增量时间从 `start-step` 算，和从用户提交到界面收到首字是两套时钟。分析订阅里的工具事件有状态和字节数，工具时长可以从本地 part 取，像排队和压缩还要按边界补采集。如果缓存比例相同，我会先比较输入绝对量、输出和推理 token、模型调用次数，以及 retry 的等待。再用可控上游或工具单独注入延迟，看哪段指标随之变化。遇到并行子任务，定位决定最终完成时间的那条依赖链。

## 三类源码信号

1. **模型流分清开始、首增量和结束。** `llm.ts` 的模型调用可开启 SDK telemetry，带 request 或 session 关联字段。Processor 在 `start-step` 设起点，收到 reasoning 或 text delta 记首增量，在 `finish-step` 记用量和时长。仅产生工具调用而无这些增量的 step 可能没有 TTFT。 [SDK telemetry](../MiMo-Code/packages/cli/src/session/llm.ts#L861-L869) · [起点](../MiMo-Code/packages/cli/src/session/processor.ts#L733-L745) · [推理增量](../MiMo-Code/packages/cli/src/session/processor.ts#L586-L602) · [文本增量](../MiMo-Code/packages/cli/src/session/processor.ts#L835-L846)
2. **工具与分析上报使用不同字段。** 工具完成或失败会保留 part 的开始和结束时间。分析订阅受开关控制，模型事件上报 TTFT、结束耗时、缓存读取量与输入输出 token，工具事件上报名称、状态、ID 与输入输出字节数。看到某步拉长时，用同队列或同轮次的工具 part 进一步定位。 [工具 part](../MiMo-Code/packages/cli/src/session/processor.ts#L446-L505) · [分析订阅](../MiMo-Code/packages/cli/src/metrics/subscriber.ts#L12-L43)
3. **重试和上下文恢复会增加整轮时间。** Retry policy 根据安全性和预算决定是否重试，计算退避并记录下次时间、阶段和原因。Processor 将越过窗口判断为 overflow，随后由会话循环处理。完成的一步耗时再正常，也要看它前面是否丢了几次失败尝试。 [重试预算与计划](../MiMo-Code/packages/cli/src/session/retry.ts#L531-L558) · [溢出标记](../MiMo-Code/packages/cli/src/session/processor.ts#L811-L816) · [处理结果分支](../MiMo-Code/packages/cli/src/session/processor.ts#L1316-L1322)

```ts
yield* bus
  .publish(Metrics.ModelCall, {
    sessionID: ctx.sessionID,
    finish_reason: value.finishReason,
    ttft_ms: ctx.firstTokenAt && ctx.stepStartedAt ? ctx.firstTokenAt - ctx.stepStartedAt : undefined,
    latency_ms: ctx.stepStartedAt ? Date.now() - ctx.stepStartedAt : 0,
    cached_read_tokens: usage.tokens.cache.read,
    model_id: ctx.model.id,
    provider: ctx.model.providerID,
    total_tokens_in: stepTokensIn,
    total_tokens_out: stepTokensOut,
  })
  .pipe(Effect.ignore)
```

[Processor 发送模型调用指标](../MiMo-Code/packages/cli/src/session/processor.ts#L792-L804)

## 面试官追问

**缓存命中率相同，为什么输入还是会慢？** 假设都命中 80%，输入总量从 10k 增到 40k，未命中量就从 2k 到 8k。还要看请求是否增多、是否换了模型或 Provider、输出是否变长。固定工具与输入，再看上游首增量和完成耗时，能更准确地检验模型侧假设。

**两个子任务分别耗时 50 秒和 80 秒，父任务耗时怎么归因？** 并发时总时长受 80 秒那支约束，还要加共同排队、分发和汇总。记录同一次 run 下的开始结束和父子关系，同时报告求和的资源用量和用户感知的墙钟时间。

## 怎样验证

用固定任务跑基线，再分别注入四种变化：假模型晚发第一个增量、固定工具阻塞、第一次上游请求报可重试错误、超过上下文窗口。给收包、工具执行、回退和压缩分别打时间点。报表应能指出每组只直接增加哪个区段，以及额外模型调用怎样传导到总耗时。
