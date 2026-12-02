# 04. 为什么同一个会话不能随便启动两个执行循环？

[返回目录](../README.md) · [03. 流式消息与落盘](03-streaming-message-persistence.md)

## 面试主问

用户发了请求 A，点「停止」，紧接着发请求 B。旧请求的工具可能还在收尾。怎样防止 A 的取消或结算逻辑影响 B？

## 60–90 秒口述答案

我会分三层讲。首先是项目实例归属，开始执行前核对会话属于当前目录或 Workspace。其次是 Runner，MiMo 按会话 ID 和 Actor ID 管理执行槽。`startOwned` 返回绑定 run ID 的中断句柄，取消进入 `Cancelling`，给旧任务的清理留出时间，旧句柄只作用于绑定的执行。最后是 Inbox 回执。执行循环按 lane 领取输入，回执有状态、run ID 和 epoch。如果停止让旧 run 失去已领回执，它无法继续领取新输入，循环会主动退出。三层分别解决项目归属、同槽执行生命周期和消息领取与结算。

## 三层归属在代码里怎么落地

| 问题 | 关键实现 | 能保证什么 |
| --- | --- | --- |
| 哪个项目实例能启动会话？ | `captureIdentity` 获取目录与 Workspace ID，`isOwned` 读取 Session 记录 | 有 Workspace ID 时匹配 Workspace。无 Workspace ID 时，要求两端都无 Workspace ID 且目录相同 |
| 同一执行槽如何控制并发？ | 当前实例内用 Session 到 Actor 的两级映射查 Runner，Runner 管理获取、等待与取消 | 同一槽的执行由同一个 Runner 管理，不同 Actor 分开管理 |
| 谁可以处理或确认一批输入？ | `runLoop` 按 lane、run ID 和 epoch 领取，`settleClaims` 再查询同一 run 仍持有的回执 | 旧 run 无法用原回执身份确认新一轮输入 |

[实例归属](../MiMo-Code/packages/cli/src/session/execution-ownership.ts#L8-L37) · [Runner 映射](../MiMo-Code/packages/cli/src/session/run-state.ts#L54-L149) · [回执结算](../MiMo-Code/packages/cli/src/session/prompt.ts#L4095-L4113) · [输入领取](../MiMo-Code/packages/cli/src/session/prompt.ts#L5210-L5240)

## 把 A 和 B 放进代码推演

1. **A 正在运行，B 可以先被接收。** 忙时的 HTTP 消息路由可以返回 `202` 加回执 ID。它表示 B 已进入接收流程，B 是否进入模型上下文还要看执行方有没有领取。仅在 HTTP 入口查 busy，检查与获取执行权之间会留下竞态。 [HTTP 接收](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L1229-L1258)
2. **停止 A 时，按执行身份中断。** `Runner.interruptOwned(runId)` 核对 ID 后转入 `Cancelling`。等待者等旧执行结束后再争取入场。正常的会话级取消还会递增取消代数、通知该会话下各 Actor 的 Runner，并在发布 `idle` 前重新检查是否已有执行处于 busy。 [执行等待](../MiMo-Code/packages/cli/src/effect/runner.ts#L155-L219) · [按 run ID 中断](../MiMo-Code/packages/cli/src/effect/runner.ts#L288-L334) · [会话级取消](../MiMo-Code/packages/cli/src/session/run-state.ts#L216-L250)
3. **旧 run 丢失回执时，要退出循环。** Inbox 的停止路径提升 epoch 并更新回执。如果旧循环还有机会执行，扩展领取失败时会查询自己是否仍持有状态为 `claimed` 的旧回执。查不到就中断。否则同一条待处理的新输入可能反复打断旧 run 的重试，导致不停发送失败请求。 [Inbox 停止](../MiMo-Code/packages/cli/src/inbox/controller.ts#L538-L569) · [失去回执后的退出](../MiMo-Code/packages/cli/src/session/prompt.ts#L5210-L5228)

进入执行槽的调用会等待取消中的旧 fiber 完成，再重新尝试获取执行权。以下是该分支的节选。 [源码](../MiMo-Code/packages/cli/src/effect/runner.ts#L206-L216)

```ts
case "Cancelling": {
  // Wait for the retiring fiber (and its finalizers) to finish, then
  // retry — new work must not start mid-finalizer (RL-ORPHAN-D01).
  const fiber = st.run.fiber
  return [
    Fiber.await(fiber).pipe(
      Effect.ignore,
      Effect.andThen(Effect.suspend(() => ensureRunningAt(work, generation, beforeAcquire))),
    ),
    st,
  ] as const
```

## 面试官追问

**加一把全局锁能不能解决？** 如果要求同一进程一次只跑一个任务，全局锁能限制并发。MiMo 粒度细到 `(sessionID, agentID)`，不同槽可以独立工作。即使用锁，仍需处理请求归属、旧取消句柄和重启后留下的回执。

**旧工具已经发出了外部写请求，执行隔离能撤销它吗？** 运行时能控制执行是否继续和回执怎样结算。外部写入是否已生效，要根据工具协议和外部数据核对。共用工作目录的多个 Actor 仍可能遇到文件冲突，执行槽只约束自己的生命周期。

## 怎样验证

`fenced-run.test.ts` 用脚本化模型持续返回可重试的 `503`。先使 A 进入重试，再停止其已领回执，然后发 B。测试断言旧回执为 `cancelled`，A 已结束，B 发出一次匹配输入的模型请求，并给总请求数设上限来检出空转。另一条测试覆盖同样情形下子 Agent 的取消结果。 [主会话用例](../MiMo-Code/packages/cli/test/session/fenced-run.test.ts#L65-L126) · [子 Agent 用例](../MiMo-Code/packages/cli/test/session/fenced-run.test.ts#L128)
