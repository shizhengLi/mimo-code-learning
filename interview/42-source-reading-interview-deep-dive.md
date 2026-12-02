# 42. 简历上写「读过 MiMo Code 源码」，面试官往下问该怎么答？

> 对应 README 第 42 题。面试主题是用源码、失败用例和改造指标讲清一个技术主张。

## 面试主问

你说读过 MiMo Code 的上下文管理。指出一条你能从运行时一直追到断言的设计约束，解释它解决什么故障，再讲一个你会怎样验证的改进。

## 60–90 秒口述答案

我会讲 checkpoint writer 的水位。它记录会话历史已经被 checkpoint 覆盖到哪条消息。后台 writer 启动后，settle watcher 等它返回。如果失败时也写入新水位，下次重建就可能跳过 writer 没能覆盖的消息，旧约束可能消失。源码把更新放在 success 分支，失败时保留水位。现有回归替换 Actor 服务，让测试自己完成 outcome Deferred，在同样的会话初始状态下注入 failure 和 success，分别检查数据库里的水位保持空值或变为有值。我的改进会把测试扩到已有水位的会话，先成功一次，再令第二次失败，然后重建并检查第二次增量里的关键约束仍在。这个断言能直接覆盖用户真正关心的恢复结果。

## 从一句主张到一条证据链

1. **先钉住状态和入口。** `lastBoundary(sessionID)` 从会话表读 `last_checkpoint_message_id`。水位标记的是哪段消息已经被 checkpoint writer 覆盖。后台 watcher 等待这次 writer 的 outcome，成功才能用本次结束消息 ID 推进水位。失败会记录诊断信息并保留原水位。 [读取水位](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1659-L1684) · [失败分支](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1125-L1139)
2. **用可控制的失败解释约束。** 测试给每次假 Actor spawn 创建独立的 Deferred。它预置会话消息、启动 writer，再明确把该 writer 的 outcome 标成 failure 或 success。失败用例看首个水位仍为空，成功用例轮询数据库直到水位出现。两个断言覆盖从无水位到保持空值或推进的状态变化。 [可控 Actor](../MiMo-Code/packages/cli/test/session/checkpoint-watermark-transactional.test.ts#L29-L58) · [构造会话](../MiMo-Code/packages/cli/test/session/checkpoint-watermark-transactional.test.ts#L80-L115) · [失败和成功断言](../MiMo-Code/packages/cli/test/session/checkpoint-watermark-transactional.test.ts#L117-L168)
3. **说清相邻测试能回答什么。** Compaction 回归给新旧两轮不同大小的消息，断言尾部保留最新完整轮次，还检查大工具输出占位的重读提示。Actor 取消回归注册父子关系、取消父节点，再断言三个节点都以 `cancelled` 收尾。前者证明截取策略，后者覆盖注册树的取消结果。如果改讲 Actor 生命周期，还应该追运行中的 execution fiber 如何被中断，并补一个工具退出断言。 [压缩投影](../MiMo-Code/packages/cli/test/session/compaction-projection.test.ts#L111-L140) · [取消回归](../MiMo-Code/packages/cli/test/actor/cancel-cascade.test.ts#L299-L368) · [运行中的取消路径](../MiMo-Code/packages/cli/src/actor/spawn.ts#L854-L890)

```ts
yield* Effect.gen(function* () {
  const outcome = yield* Deferred.await(result.outcome)
  if (outcome.status === "success") {
    yield* Effect.sync(() =>
      Database.use((d) =>
        d.update(SessionTable)
          .set({ last_checkpoint_message_id: endMessageID as MessageID })
          .where(eq(SessionTable.id, input.sessionID))
          .run(),
      ),
    )
  } else {
```

[等待 writer 并更新水位](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1094-L1105)

## 面试官追问

**测试为啥还要等？** 标记 Deferred 成功后，另一个 fiber 才更新水位。现有成功用例轮询，失败用例用固定等待。若改进测试，可以用屏障确认 watcher 已实际处理失败，再读数据库。这样即使机器变慢，也能区分「失败已经处理且水位未推进」和「还没运行到断言要观察的分支」。

**你亲手确认了什么？** 可以当场指出源码分支和断言，按实际跑过的步骤补充仓库版本、故障注入方式、预期值和实测结果。如果面试前只完成了源码核对，就说「我确认了更新条件和已有回归断言，准备通过已有水位和恢复后的消息输入做进一步验证」。

## 怎样验证

在 MiMo Code 依赖已安装的环境，从 CLI 包目录运行这一组用例：

```sh
cd MiMo-Code/packages/cli
bun test --timeout 30000 test/session/checkpoint-watermark-transactional.test.ts
```

做一个最小的扩展测试。先让 writer 成功并记录水位 A。接着发送一条可标记的约束消息 B，例如「默认重试次数必须保持为 3」。注入第二次失败，等待 watcher 处理，再断言水位仍为 A。重建时采集实际发给模型的上下文，检查约束 B 仍能从重建结果中取得。最后让下一次 writer 成功，校验水位精确推进到本次覆盖的末尾。可报告的指标包括错误推进次数、恢复后约束保留率和重建额外耗时，分别对应数据一致性、任务正确性和代价。
