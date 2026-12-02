# 40. 系统设计题：怎么在一个会话里保持低延迟，又能响应用户插话？

> 对应 README 第 40 题。面试主题是队列接纳、可让步的等待和上下文回填。

## 面试主问

主 Agent 等待后台 Actor 完成，用户发来「先只看错误原因，别继续改」，与此同时 Actor 也在汇报。怎样尽快响应，又避免重复执行和丢失汇报？

## 60–90 秒口述答案

我会按 session 和 agent 划分 lane。输入先受理并写入 receipt，再由对应 Runner 在步骤边界认领，避免每条消息都起一个执行循环。用户插话可唤醒正在等子 Agent 的主循环，等待结束后，后台 Actor 仍能继续并汇报。ActorWaiter 观察主 lane 的输入版本，会排除被等待 Actor 自己的完成通知，避免把它误当插话。工具正在成功运行时，我会让普通输入等安全边界，由下一步把已认领消息回填到模型上下文。遇到失败重试，新输入可以让当前 step 让步。用户明确停止正在进行的写操作，我会在产品上区分发新消息和主动停止，停止走取消入口，并在可见状态里反映哪些操作已经执行。

## 顺着插话场景读源码

1. **先接纳，再调度。** Inbox 在事务里写 receipt、更新 `input_revision`，唤醒等待输入的观察者。Controller 的 scheduler hook 负责尝试 kick，实际入口检查 lane 已有运行与可用 seed，并借助 Runner 的执行边界取得认领权。相同 session 的不同 actor lane 可以各自推进。 [输入版本提交](../MiMo-Code/packages/cli/src/inbox/controller.ts#L245-L261) · [scheduler hook](../MiMo-Code/packages/cli/src/inbox/scheduler.ts#L4-L15) · [lane 调度](../MiMo-Code/packages/cli/src/session/prompt.ts#L7786-L7854)
2. **等 Actor 时让等待可以让步。** `ActorWaiter` 对主 lane 的 revision 装观察者，指定忽略被等待 Actor 自己的通知。它先订阅 Actor 状态，再读取快照，随后竞争状态更新、新输入、执行退出和超时。用户消息唤醒等待后，Actor 的原执行仍在运行。 [等待观察](../MiMo-Code/packages/cli/src/actor/waiter.ts#L185-L233) · [通知来源过滤](../MiMo-Code/packages/cli/src/inbox/controller.ts#L495-L524)
3. **步骤边界批量认领并回填。** Controller 在事务里按 lane、epoch、状态筛选，并按 receipt ID 有限量选取。主循环在步骤入口认领或扩展批次，从历史视图按 receipt 重排。某个消息虽已受理却尚未进入当前模型步骤时，可从对应的 message ID 取回；待处理的压缩边界先走自己的路径。 [事务认领](../MiMo-Code/packages/cli/src/inbox/controller.ts#L351-L404) · [认领与回填](../MiMo-Code/packages/cli/src/session/prompt.ts#L5209-L5270)
4. **失败重试是另一个可让步点。** Processor 观察新输入，等待当前 step 进入重试后才标记其为 superseded，结束本次失败循环。已开始的副作用需要按工具的完成和取消状态判定。显式会话停止还会推进 epoch，使旧一代 claim 退出。 [重试让步](../MiMo-Code/packages/cli/src/session/processor.ts#L986-L1001) · [返回结果](../MiMo-Code/packages/cli/src/session/processor.ts#L1300-L1320) · [停止推进 epoch](../MiMo-Code/packages/cli/src/inbox/controller.ts#L547-L568)

```ts
const deadline = Date.now() + (input.timeout_ms ?? DEFAULT_TIMEOUT_MS)
const tq = inboxControllerRef.current
const lane = { sessionID: input.sessionID, agentID: "main" as const }
const afterRev = input.afterRevision ?? (tq ? yield* tq.observeInput(lane, -1) : 0)
const interrupted = yield* Deferred.make<void>()
if (tq) {
  yield* tq.observeInput(lane, afterRev, {
    ignoreActorNotification: { sessionID: input.sessionID, actorID: input.actor_id },
  }).pipe(
    Effect.flatMap(() => Deferred.succeed(interrupted, undefined)),
    Effect.forkScoped,
  )
```

[等待中的输入观察与通知来源过滤](../MiMo-Code/packages/cli/src/actor/waiter.ts#L193-L204)

## 面试官追问

**用户插话与汇报同时到，谁一定先处理？** 源码用 receipt 顺序与步骤边界决定普通消息何时进入上下文。等待分支有自己的并发判定，例如检查已经完成的 Actor，再看 interrupted。若产品要求用户指令始终优先，要定义哪些输入可重排，并保证已受理的技术汇报继续可见。我会让用户要求「停止后续修改」优先阻止下一轮写操作，保留后台已经产出的报告供确认。

**性能压测看什么？** 分别量「接纳到回执」「插话到下一次含该输入的模型请求」「插话到首个可见输出」。按正常工具、等待 Actor、正在退避分组看 P95，核对 receipt 是否 settle、后台 Actor 是否意外被取消，以及 stop 后是否还有旧 epoch 获得执行权。

## 怎样验证

先看已有回归，确认主 lane 的用户输入打断 wait，后台 Actor 仍保有原执行。再用屏障控制「用户先到」「子任务先完」「两者在同一等待窗口内到达」。核对汇报和用户消息都能在最终上下文定位，每个 receipt 只结算一次，批量输入超限后能在后续 step 消费。同时检查 API 接纳结果和模型真正收到的消息。 [等待打断回归](../MiMo-Code/packages/cli/test/inbox/queue-steer-integration.test.ts#L47-L102) · [分批回归](../MiMo-Code/packages/cli/test/inbox/drain-in-loop.test.ts#L55-L86)
