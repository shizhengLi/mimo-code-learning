# 05. 429、网络中断和工具失败可以共用一套重试吗？

[返回目录](../README.md) · [04. 执行归属](04-run-ownership.md)

## 面试主问

一个模型请求返回 429。另一次请求里，流在工具可能写完文件后断开了。你会怎么判断能否重试，以及重试哪一步？

## 60–90 秒口述答案

我先问失败发生在哪个阶段，再问能否安全重放。MiMo 的 Provider 适配会保留状态码和底层原因，`SessionRetry.decide` 对错误分类，策略按阶段、范围和预算安排退避。普通 429 可以等待限流恢复，明确的配额耗尽、用户取消、鉴权失败或窗口溢出有各自分支。处理器收到 `tool-call` 后关闭模型步骤的重放，因为工具可能已经产生副作用。如果流断开时工具已经结算、至少一个成功、没有交付终答且错误可重试，就可能保留工具结果，基于历史开始下一次采样。对状态未知的写操作，我会先查实际结果，再决定能否重新发起操作。超时只说明调用方没收到结果。

## 源码中的三个决策

### 1. 判断错误类型，再决定等多久

Provider 层整理 HTTP 状态、响应信息和底层错误。`SessionRetry.decide` 将错误归为 `network`、`rate_limit`、`server`、`stream`、`unknown` 或终止。普通 429 可以归入限流，明确的配额耗尽会提前结束。用户取消和鉴权失败也会结束该重试路径，窗口溢出交由会话上下文恢复逻辑处理。常规回路里，网络、限流和服务端错误默认有对应的持续恢复预算，未知错误有有限预算。Provider Host 的重试约束以及 Max Mode 的候选与裁判各有预算规则。 [错误适配](../MiMo-Code/packages/cli/src/provider/error.ts#L385-L432) · [错误分类](../MiMo-Code/packages/cli/src/session/retry.ts#L323-L440) · [预算选择](../MiMo-Code/packages/cli/src/session/retry.ts#L145-L196)

策略读取 `retry-after-ms` 或 `Retry-After` 等信号，结合预算计算等待，保存尝试次数、阶段和下次尝试时间。面试时可以对比「网关短期限流」与「月度额度耗尽」。HTTP 状态可能一样，前者可以等待，后者应把配额原因告知用户。 [重试提示解析](../MiMo-Code/packages/cli/src/session/retry.ts#L294-L313) · [调度策略](../MiMo-Code/packages/cli/src/session/retry.ts#L507-L560)

### 2. 确认是否已经跨过工具边界

`SessionProcessor` 在 `tool-call` 事件处设置 `ctx.retrySafe = false`，流重试策略读取这个值。边界设得比「成功拿到工具结果」更早，因为工具调用已经可能启动。仅收到部分文本后发生可重试错误时，处理器仍有机会重放该模型步骤，是否调度由错误分类、预算和取消状态共同决定。 [关闭模型步骤重放](../MiMo-Code/packages/cli/src/session/processor.ts#L651-L677) · [流重试策略](../MiMo-Code/packages/cli/src/session/processor.ts#L1142-L1167)

预算允许继续时，重放安全检查仍可以终止调度。 [源码](../MiMo-Code/packages/cli/src/session/retry.ts#L531-L536)

```ts
const budget = constrainBudget(configured, decision)
if (
  opts.replaySafe?.(decision) === false ||
  (budget.mode === "bounded" && budget.maxRetries !== undefined && meta.attempt > budget.maxRetries)
)
  return Cause.done(meta.attempt)
```

### 3. 工具已执行时，优先保留已有观察

下表讨论处理器遇到流失败后的续跑分支。「续跑」指保留历史工具结果，从下一次采样继续。

| 当时的状态 | 处理结果 |
| --- | --- |
| 错误可重试，至少一个工具为 `completed`，无 `pending/running`，未交付终答，也未取消 | 可以写回 `finish = "tool-calls"`，保留工具结果后续跑 |
| 仍有在途工具，或只有失败的工具 | 此分支不会续跑 |
| 用户已中止，或 finish 为 `content-filter` / `error` | 此分支不会续跑 |
| 已有终止标记和终答，随后发生传输错误 | 保留已交付答案 |

[恢复判定](../MiMo-Code/packages/cli/src/session/processor.ts#L90-L117) · [恢复与结果保留](../MiMo-Code/packages/cli/src/session/processor.ts#L1213-L1298)

部分工具路径使用 `ToolSettlement`。`record` 只接受匹配 call ID 的结果。在 `promise` 包装中，等待被中断会通知内部 AbortController，然后等待该 Promise 结算并消费结果，再传播原中断。处理器的工具执行包装也能接收登记的结算结果。这个机制协调本地取消和结果记录。外部系统的写操作是否完成，仍需要到对应系统核对。 [结算包装](../MiMo-Code/packages/cli/src/tool/settlement.ts) · [处理器消费结算](../MiMo-Code/packages/cli/src/session/processor.ts#L509-L545)

## 面试官追问

**编辑工具已经写完文件，只是结果丢了，你怎么恢复？** 先读目标文件并对照 Git diff，确认改动是否已存在。外部写接口可以按操作 ID 查状态。如果要设计一个可以安全重试的写工具，我会让业务端用稳定的幂等键去重，并保留操作 ID。这里的幂等键是设计建议，MiMo 的 call ID 用来追踪工具调用及结果。

**工具正常返回失败，比如测试没通过，也走网络退避吗？** 先看工具给出的失败信息。断言失败可以作为下一轮修复依据，重复跑同一条测试通常只会得到一样的结果。Provider 的重试负责恢复模型调用故障，工具错误则有独立的结果写入。若要为个别工具设计重试，我会依据工具的错误类型、操作幂等性和时间预算另设规则。 [工具错误处理](../MiMo-Code/packages/cli/src/session/processor.ts#L704-L718)

## 怎样验证

现有测试将普通限流与配额耗尽分别断言，还检查跨过副作用边界后不能调度流重放。自动续跑测试分别覆盖已完成工具、在途工具、用户中止和已有终答。面试中如果要求设计集成测试，可以用一个计数工具模拟写入，在成功后制造断流，同时断言计数仍为 1、下一次模型请求携带上一条工具结果。 [限流分类测试](../MiMo-Code/packages/cli/test/session/retry.test.ts#L28-L89) · [禁止重放测试](../MiMo-Code/packages/cli/test/session/retry.test.ts#L1102-L1128) · [自动续跑用例](../MiMo-Code/packages/cli/test/session/auto-resume-after-tools.test.ts)
