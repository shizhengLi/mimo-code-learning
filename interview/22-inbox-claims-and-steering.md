# 22. 用户追加指令与子 Agent 汇报同时到达，怎么办？

[返回目录](../README.md) · [21. Actor 等待与通知](21-actor-wait-and-notification.md)

## 面试主问

父 Agent 正在工作，用户发来「先暂停改代码」，子 Agent 也恰好发来搜索结果。如何接收两条消息？程序在领取后重启，会不会重复执行写操作？

## 60–90 秒口述答案

MiMo 的 Inbox 以 Session 和 Actor 组成 lane。接收先持久保存消息与回执，事务里检查 epoch、幂等键或同一消息的回执，并推进 lane 的输入 revision 唤醒观察者。执行循环按 lane 领取一批回执并记 run ID，实际组装模型输入和回执结算还有单独步骤。因此 HTTP 返回 accepted 只能证明入队。一条通知和用户输入可以先持久化，再由执行循环纳入合适的步骤。重启时，会话对账会取消过期 epoch 的输入和没有活跃 run 的 claimed 记录，仍处于 accepted 的输入交给调度器。这避免盲目重放可能已有副作用的执行，未结算的输入状态也有记录可查。

## 读懂一条输入的生命周期

1. **接收。** Controller 在事务内检查目标会话归属与 epoch，按幂等键或同一消息判重，新回执为 `accepted`，随后更新 lane 的 `input_revision`。子 Agent 的终态通知通过 Inbox 写到目标 Actor。正常 HTTP 输入能在繁忙时返回回执，模型尚未必看到它。 [接收检查](../MiMo-Code/packages/cli/src/inbox/controller.ts#L171-L205) · [回执与 revision](../MiMo-Code/packages/cli/src/inbox/controller.ts#L224-L258) · [Actor 通知入口](../MiMo-Code/packages/cli/src/actor/notification.ts#L37-L57)
2. **领取。** `claimNext` 在事务中选择当前 lane、当前 epoch 的 accepted 输入，按回执 ID 排序并受批量上限约束，然后标为 claimed 并找到所属 run。已运行的一轮可以走 `extendClaim`，它要求调用方仍有合法所有权。这里的排序依据是回执，不能只凭不同来源的墙钟时间推断全局先后。 [领取及所有权](../MiMo-Code/packages/cli/src/inbox/controller.ts#L351-L417) · [扩展领取](../MiMo-Code/packages/cli/src/inbox/controller.ts#L491-L493)
3. **进入模型输入并结算。** 主循环在消费阶段会更新对应 claimed 回执，结算时 `ack` 再核对 lane、epoch 和运行身份。停止则提升 epoch，旧执行不能拿原身份结算新轮。Inbox 同步层记录回执、lane 和 epoch 的变化，用于快照与回放。 [消费标记](../MiMo-Code/packages/cli/src/session/prompt.ts#L5149-L5179) · [结算校验](../MiMo-Code/packages/cli/src/inbox/controller.ts#L419-L465) · [停止推进 epoch](../MiMo-Code/packages/cli/src/inbox/controller.ts#L538-L569) · [回执同步](../MiMo-Code/packages/cli/src/inbox/sync.ts#L81-L171)

## 面试官追问

**输入到达就一定会中止在跑的命令吗？** 输入 revision 能唤醒观察者，`ActorWaiter` 可因此结束当前等待。执行循环接下来再领取该输入。是否打断某个模型步骤由对应观察路径决定，等待结束和已经启动的工具退出是两个结果。把「用户要求暂停」做到可验收，需要同时观察新输入何时进入请求，以及已有工具是否真的结算。 [循环输入观察](../MiMo-Code/packages/cli/src/session/prompt.ts#L4153-L4165) · [等待被打断](../MiMo-Code/packages/cli/src/actor/waiter.ts#L217-L232)

**重启后为何不直接把 claimed 全改回 accepted？** 工具可能已经产生副作用，盲目重排会重复修改。启动对账会识别同一进程里还活着的 run，保留它的 claim。没有活跃 run 的孤儿 claim 会落为 `cancelled / never_ran`，这描述回执恢复的处理。收到这个状态后仍应核对外部系统，因为数据库回执不能证明某个工具从未写入。 [源码](../MiMo-Code/packages/cli/src/inbox/controller.ts#L603-L615)

```ts
const orphaned = db.select({ id: InboxTable.id, agent: InboxTable.receiver_actor_id, run: InboxTable.run_id })
  .from(InboxTable)
  .where(and(eq(InboxTable.receiver_session_id, sessionID), promptOnly, eq(InboxTable.state, "claimed")))
  .all()
  .filter((row) => row.run == null || !liveClaimRuns.has(claimRunKey(sessionID, row.agent, row.run)))
  .map((row) => row.id)
const crashed = orphaned.length === 0 ? [] : db.update(InboxTable)
  .set({ state: "cancelled", outcome: "never_ran", time_updated: now })
  .where(and(
    inArray(InboxTable.id, orphaned),
    eq(InboxTable.state, "claimed"),
  ))
  .returning().all()
```

剩余 accepted 输入仍需要调度。这里的设计取舍是保留可恢复的等待输入，并限制对不确定执行的隐式重放。 [启动后调度](../MiMo-Code/packages/cli/src/inbox/controller.ts#L618-L642)

## 怎样验证

现有测试验证用户输入可打断 blocking wait 且不取消 Actor，也覆盖 ack 后回执结算的情况。为了压测同时到达，可以用两种不同的输入标记，分别断言各自只创建一个回执、已领取的回执属于正确 run，并捕获模型实际接收到这两个标记的步骤。崩溃用例再核对同 epoch 的 accepted 输入和孤儿 claimed 输入的不同处置。 [插话与结算测试](../MiMo-Code/packages/cli/test/inbox/queue-steer-integration.test.ts) · [Controller 状态测试](../MiMo-Code/packages/cli/test/inbox/queue-controller.test.ts)
