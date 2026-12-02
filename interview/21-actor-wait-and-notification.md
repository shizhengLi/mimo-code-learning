# 21. 父 Agent 什么时候等结果，什么时候可以自己继续？

[返回目录](../README.md) · [20. 子 Agent 上下文与权限](20-subagent-context-and-permissions.md)

## 面试主问

父 Agent 让子 Agent 查一个接口，自己也有工作可做。该用 `run`、`spawn` 还是 `wait`？等待超时或者错过完成通知会怎样？

## 60–90 秒口述答案

如果我必须先拿到子任务结果才能继续，会用 `actor.run`。它启动子 Agent 并等待结果，但等待可以被用户的新输入打断。如果还有独立工作，`spawn` 会先返回 Actor ID，子任务结束后可通过 Inbox 回报，需要时也能显式 `wait`。等待服务会同时看执行状态、注册记录和相关事件。它订阅后再读状态，醒来重新判断，因此错过某一次通知并不必然丢失结果。等待超时只结束观察，显式取消是另一条路径。返回值也有两层，运行时记录执行结局，子 Agent 可以在内容里报告业务上的完成、部分完成或阻塞。

## 三种调用的关键区别

| 操作 | 调用方得到什么 | 何时适用 |
| --- | --- | --- |
| `run` | 等待本次 spawn 的最终 outcome，子任务失败会返回工具错误。超时或新输入打断时，可以转为后台通知 | 父任务的下一步需要这份结果 |
| `spawn` | 先返回 Session 和 Actor ID。适用的后台角色完成后写 Inbox 通知 | 父 Agent 还有独立工作 |
| `wait` | 观察已有 Actor，返回结构化快照，可能为完成、超时、打断或未知 | 根据 Actor ID 主动汇合或检查状态 |

[显式等待](../MiMo-Code/packages/cli/src/tool/actor.ts#L341-L363) · [spawn 与 run](../MiMo-Code/packages/cli/src/tool/actor.ts#L574-L624) · [终态通知过滤与路由](../MiMo-Code/packages/cli/src/actor/notification.ts#L26-L57)

## 为什么不靠一个完成事件

`ActorWaiter.inspect` 会同时核对当前 Runner、ActorExecution 和持久注册记录。旧的 idle/success 可能来自上一轮，只有综合判断后才将结果输出。等待循环先订阅状态变更，再读取当前快照，随后等待 fiber、状态事件、用户输入或剩余时间。即使没有收到预期事件，重新检查时仍可读到已落盘的终态。下面是每次决定是否继续等的分支。 [状态合成](../MiMo-Code/packages/cli/src/actor/waiter.ts#L89-L118) · [订阅和输入观察](../MiMo-Code/packages/cli/src/actor/waiter.ts#L185-L214) · [源码](../MiMo-Code/packages/cli/src/actor/waiter.ts#L215-L232)

```ts
// Subscribe before reading; reset before each snapshot so completion cannot fall in a gap.
changed = yield* Deferred.make<void>()
const fresh = yield* reg.get(input.sessionID, input.actor_id)
if (!fresh) return { status: "unknown" as const, actor_id: input.actor_id }
const { actor, waits, settled } = yield* inspect(fresh)
if (settled) return yield* snapshot(input.sessionID, input.actor_id, actor)
if (yield* Deferred.isDone(interrupted))
  return { ...(yield* snapshot(input.sessionID, input.actor_id, actor)), status: "interrupted" as const }
const remaining = deadline - Date.now()
if (remaining <= 0)
  return { ...(yield* snapshot(input.sessionID, input.actor_id, actor)), status: "timeout" as const }
// Awaiting an execution observes its exit; interrupting this wait never interrupts the actor.
yield* Effect.raceAllFirst([
  ...waits,
  Deferred.await(changed),
  Deferred.await(interrupted),
  Effect.sleep(remaining),
])
```

子任务的后台通知还带发送方与接收方 ID。父 Session 和父 Actor 由 spawn 信息或注册记录解析，并带 epoch 守卫提交 Inbox。等待者会忽略目标 Actor 自己的通知，避免把它当成用户插话打断等待。 [通知路由与守卫](../MiMo-Code/packages/cli/src/actor/notification.ts#L33-L57) · [排除目标通知](../MiMo-Code/packages/cli/src/actor/waiter.ts#L194-L204)

## 面试官追问

**用户追加一句新指令，子 Agent 会被取消吗？** 如果只是 Inbox 输入让 waiter 提前返回，子执行可以继续，`run` 会根据当前是否已 abort 决定要不要转交通知。用户真正中止当前 `run` 时，工具注册的 abort handler 则会请求取消该子 Actor。区分这两条路，才能解释为什么「父 Agent 先回答用户」和「取消整条委派」有不同结果。 [run 的 abort 处理](../MiMo-Code/packages/cli/src/tool/actor.ts#L530-L563) · [等待中断与转交](../MiMo-Code/packages/cli/src/tool/actor.ts#L584-L606)

**运行状态成功，为什么结果还可能是 partial？** Waiter 能从已保存的结果或文本头提取业务报告，比如 `Status: partial`。它保留 `lastOutcome` 与 `reportedStatus` 两个字段。对「找到源码并验证」这类任务，我会依据报告和测试证据决定要不要继续，而不是只看进程执行成功。 [快照输出](../MiMo-Code/packages/cli/src/actor/waiter.ts#L149-L181) · [报告头解析](../MiMo-Code/packages/cli/src/actor/return-header.ts#L1-L24)

## 怎样验证

仓库测试覆盖遗漏状态事件后的最终读取，也覆盖用户输入打断等待而 Actor 继续执行。另一个可观察断言是直接安排子任务已完成，再发起 `wait`，确认能从注册状态与结果消息拿到输出。 [超时边界回读用例](../MiMo-Code/packages/cli/test/actor/waiter.test.ts#L626-L678) · [用户插话用例](../MiMo-Code/packages/cli/test/inbox/queue-steer-integration.test.ts#L46-L102)
