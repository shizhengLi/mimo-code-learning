# 11. Checkpoint、会话压缩和代码快照分别恢复什么？

[返回目录](../README.md) · [09. 上下文溢出恢复](09-context-overflow-recovery.md)

## 面试主问

一个长任务刚改完两个文件，同时有后台 Checkpoint writer 在跑。用户发来一条还没处理的补充要求。此时触发上下文重建，哪些内容能恢复？如果用户要撤销代码，又该走哪条路径？

## 60–90 秒口述答案

我先确定要恢复的对象。Checkpoint 服务记录任务上下文及其覆盖的消息位置。重建时从这个位置计算尾部，把已经发生的进展整理进上下文，并把末尾尚未回答的用户文字和附件放到新边界。会话压缩也会缩短模型输入，但它通过压缩 Agent、摘要和投影来形成新的可见历史。代码快照走另一条路径，它用独立 Git 目录保存工作区树，通过快照和 Patch 支持文件回退。后台 writer 有自己的结算结果，成功后才推进水位。前台等超时只代表等待到期，writer 仍可能成功，前台应根据是否已有可用水位选择旧 Checkpoint 或走允许的 fallback。

## 三种机制的读写对象

| 机制 | 写入位置或标记 | 恢复时使用的内容 |
| --- | --- | --- |
| Checkpoint | 会话记忆目录中的 Checkpoint 文件，以及 Session 的 `last_checkpoint_message_id` | 以水位为覆盖边界重建模型上下文，与水位后的进展衔接 |
| 会话压缩 | 合成用户边界中的 `compaction` Part，以及压缩 Agent 的摘要与投影 | 给后续模型请求提供摘要、文件清单和受预算限制的尾部 |
| 工作区快照 | 单独的 Git 目录和 `write-tree` 生成的树，配合会话中的 Patch 记录 | 回退文件变更，或用 `read-tree`、`checkout-index` 恢复快照中的文件 |

[Checkpoint 文件](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L807-L848) · [压缩投影](../MiMo-Code/packages/cli/src/session/compaction.ts#L594-L614) · [工作区快照目录](../MiMo-Code/packages/cli/src/snapshot/index.ts#L78-L91) · [快照写入](../MiMo-Code/packages/cli/src/snapshot/index.ts#L293-L315) · [快照恢复](../MiMo-Code/packages/cli/src/snapshot/index.ts#L351-L374)

## 顺着 Checkpoint 恢复走一遍

**先确定已经覆盖的历史。** Writer 从水位截取工作输入。边界检查会把 Tool Part 转成配对的调用和结果块。目前两者同属一个 Part，通常已经满足配对约束。若以后投影拆成不同消息，调整函数可以向前找到对应调用，也会考虑同一 message ID 的相邻块。writer 后台结束时，独立的结算逻辑等待结果，成功后才更新数据库水位。 [边界调整](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L776-L806) · [调用和结果配对](../MiMo-Code/packages/cli/src/session/boundary.ts#L34-L76) · [源码](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1097-L1104)

```ts
yield* Effect.sync(() =>
  Database.use((d) =>
    d.update(SessionTable)
      .set({ last_checkpoint_message_id: endMessageID as MessageID })
      .where(eq(SessionTable.id, input.sessionID))
      .run(),
  ),
)
```

**重建时补齐水位之后的信息。** 假设 Checkpoint 覆盖到 M20，M21–M25 已完成一个编辑步骤，M26 是已交付给会话但还没回答的新要求。插入边界时重查尾部，把已处理进展纳入重建内容，末尾未应答的文字和文件 Part 复制到新用户边界。Inbox 尚未交付的输入另记为 `deferredInputs`。复制范围由当前水位与回执状态共同决定。 [读取尾部并写覆盖 ID](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1704-L1756) · [复制未回答输入](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1792-L1811)

**撤销工作区走快照与 Patch。** `SessionRevert.revert` 从指定会话位置起收集 Patch，保存或恢复原先的快照，再回退这些文件变更。文件恢复能拿到什么取决于快照与 Patch 的覆盖范围。恢复会话上下文不会顺带撤销文件写入。 [回退入口](../MiMo-Code/packages/cli/src/session/revert.ts#L41-L89)

## 面试官追问

**writer 超时，前台等多久？** 要先说哪个等待点。有旧水位且有 writer 在跑时，`renderRebuildContext` 对现有 writer 的等待上限为 30 秒，然后可以基于已有上下文继续。首次无可用水位时，自动溢出路径为启动或等待 writer 设了 3 分钟的外层上限。`waitForWriterSettlement` 自己也会返回独立的 `timeout`，与 writer 已结算失败区分。等待超时并不取消 writer，后台成功仍可推进水位。 [等待常量](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L188-L196) · [重建读取等待](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1355-L1379) · [自动首次等待上限](../MiMo-Code/packages/cli/src/session/prompt.ts#L945-L962) · [结算等待](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1186-L1227)

**能说文件写入和更新水位是一个数据库事务吗？** 代码展示的是成功结果先于水位更新。writer 失败时保留旧水位，让下一次仍能覆盖同一段历史。文件系统写入与 SQLite 更新的崩溃一致性需要额外验证，水位测试证明的是成功和失败的处理顺序。 [水位更新及失败分支](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1082-L1139)

## 怎样验证

仓库的水位测试让后台 writer 分别返回失败和成功，断言失败不更新水位，成功则等待独立结算任务把水位写入。还可以对照 writer 等待超时测试，分别观测前台返回的 `timeout` 和后台最终结算。 [水位测试](../MiMo-Code/packages/cli/test/session/checkpoint-watermark-transactional.test.ts#L117-L168) · [等待超时测试](../MiMo-Code/packages/cli/test/session/checkpoint-writer-wait-timeout.test.ts)
