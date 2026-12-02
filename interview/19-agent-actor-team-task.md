# 19. MiMo Code 里的 Agent、Actor、Team 和 Task 有什么区别？

[返回目录](../README.md) · [18. 外部会话导入](18-external-session-import.md)

## 面试主问

用户创建任务 T1，让两个 `explore` 分别调查读取链路和写入链路。角色名、执行 ID、会话 ID、任务 ID 和团队关系分别从哪里来？

## 60–90 秒口述答案

Agent 是角色配置，它规定 prompt、模型、权限和可见工具。Actor 是运行时实例。同一个 `explore` 可以启动多次，每个实例有 Actor ID 和当前状态。普通子 Agent 共用父 Session，用 Actor ID 分消息和执行。peer 则创建子 Session。Task 是会话里的逻辑任务登记，有层级、状态和负责人，可以传给 Actor，运行时会尝试把它记到该 Actor 名下。Team Service 用独立成员文件记录哪些 Session 参与团队，而等待一组 Actor 还有自己的 group 入口。面试里我会先交代清楚数据归属，用角色、执行、任务和成员关系回答同一个例子。

## 四个对象分别回答什么

| 对象 | 在哪定义或存储 | 面试例子里的身份 |
| --- | --- | --- |
| Agent | `Agent.Info`，包括 mode、prompt、model、权限和 toolAllowlist | 两次调查都用 `explore` 配置 |
| Actor | 注册记录带 `sessionID`、`actorID`、mode、最近结果和上下文选项 | 两次执行分配不同 ID，可以分别查状态或结果 |
| Task | `TaskRegistry` 按 Session 写 Task 行及事件 | T1 表示需要完成的工作，可分子任务，或更新负责人 |
| Team | `Team.Service` 以 Session 为成员键，写工作目录下的 `.mimocode/teams/<teamID>/members.json` | 若使用 Team 层组织多个会话，成员关系由此保存 |

[角色定义](../MiMo-Code/packages/cli/src/agent/agent.ts#L33-L65) · [执行实例字段](../MiMo-Code/packages/cli/src/actor/schema.ts#L22-L51) · [任务创建与事件](../MiMo-Code/packages/cli/src/task/registry.ts#L129-L168) · [团队成员存储](../MiMo-Code/packages/cli/src/team/index.ts#L33-L99)

## 跟一次子 Agent 调用

工具注册表集成 Actor 与 Task。ActorTool 初始化时从角色服务里选出 `mode === "subagent"` 且未隐藏的角色，生成动态 `subagent_type` 参数。当前角色可用工具和权限还要通过运行时过滤。调用 `actor.run` 或 `actor.spawn` 时，代码解析角色与模型，交给 Actor 服务执行。 [工具注册](../MiMo-Code/packages/cli/src/tool/registry.ts#L150-L174) · [角色参数](../MiMo-Code/packages/cli/src/tool/actor.ts#L65-L85) · [调用权限与模型](../MiMo-Code/packages/cli/src/tool/actor.ts#L449-L482)

普通子 Agent 分配 Actor ID，在传入 Session 下注册。peer 分支则先新建子 Session，此时 peer 的 Actor ID 等于子 Session ID。下面的代码展示分派条件。 [子 Agent 注册](../MiMo-Code/packages/cli/src/actor/spawn.ts#L771-L801) · [peer 创建](../MiMo-Code/packages/cli/src/actor/spawn.ts#L703-L735) · [源码](../MiMo-Code/packages/cli/src/actor/spawn.ts#L841-L847)

```ts
const spawn = Effect.fn("Actor.spawn")(function* (input: SpawnInput) {
  const tq = inboxControllerRef.current
  // Bind delivery to the parent's epoch before any child execution can exist.
  const expectedEpoch = tq ? yield* tq.getEpoch(input.parentSessionID ?? input.sessionID) : undefined
  if (input.mode === "peer") return yield* spawnPeer(input, expectedEpoch)
  return yield* spawnSubagent(input, expectedEpoch)
})
```

绑定 `task_id` 时，执行代码会尝试把任务标为开始并登记负责人。重复为同一负责人启动已进行的任务是无操作，已完成或废弃的任务也不会被重新启动。若两次独立调查都需要跟踪，适合在 T1 下建两个任务，各自绑定 Actor，再用组等待收结果。组等待以 `sessionID + actorID` 去重，不依赖 Team 成员文件。 [Actor 启动任务](../MiMo-Code/packages/cli/src/actor/spawn.ts#L394-L407) · [任务状态守卫](../MiMo-Code/packages/cli/src/task/registry.ts#L268-L308) · [组等待成员](../MiMo-Code/packages/cli/src/actor/group.ts#L69-L93)

## 面试官追问

**为什么不能用角色名查结果？** 同一角色可能同时执行多个委派。正确查法是用 Session 和 Actor ID 定位执行与对应消息。如果已经只拿到任务 ID，先查任务负责人，再核对会话与 Task 记录对应的执行。角色名帮助筛选能力，Actor ID 才能定位具体实例。

**Actor 执行成功，任务就应标 done 吗？** Actor Outcome 描述该次执行的收尾，任务状态描述一项工作是否验收。只读探索成功可能只说明它提交了调查结果。对例如「修复并通过测试」的 Task，我会用具体测试和变更验收，再调用任务完成入口。 [Actor 状态与结果](../MiMo-Code/packages/cli/src/actor/schema.ts#L22-L43) · [任务完成入口](../MiMo-Code/packages/cli/src/task/registry.ts#L311-L335)

## 怎样验证

spawn 测试分别断言 peer 创建新 Session、普通子 Agent 复用 Session 分配 Actor ID，以及两个并发子 Agent 返回各自的结果。可以再检查同一角色创建两次时 Actor 身份不同，且历史查询仅返回对应分片。 [peer 用例](../MiMo-Code/packages/cli/test/actor/spawn.test.ts#L328) · [子 Agent 用例](../MiMo-Code/packages/cli/test/actor/spawn.test.ts#L553) · [结果隔离用例](../MiMo-Code/packages/cli/test/actor/spawn.test.ts#L1534)
