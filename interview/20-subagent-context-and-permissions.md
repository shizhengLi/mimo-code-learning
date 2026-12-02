# 20. 创建一个子 Agent，到底继承父会话的多少东西？

[返回目录](../README.md) · [19. Agent、Actor、Team 与 Task](19-agent-actor-team-task.md)

## 面试主问

父 Agent 已经花十轮找到了三个关键文件。子 Agent 接到任务时会看到这些历史吗？如果父 Agent 曾经批准过一次操作，子 Agent 也能用那项权限吗？

## 60–90 秒口述答案

我会把历史、角色和权限分开回答。普通模型工具 `actor.run` 和 `actor.spawn` 按角色配置启动子 Agent，明确传 `context: "none"`。子 Agent 在父 Session 下拥有自己的 Actor 分片，工作靠调用方写清任务和证据。内部的 full 路径则需要调用方传入冻结的 `ForkContext`。它记录请求前缀和消息水位，模型调用拼接冻结历史与当前 Actor 的新增消息。schema 还有 state，但普通 Actor 工具不接受这个参数，在这里跟读的 spawn 和 runLoop 也没有 state 专属历史注入。权限另行结算，工具白名单控制可用工具，授权请求由当前规则和可以继承的父授权共同决定，父级允许不能覆盖明确的拒绝。

## 先看调用面，再看运行时

| 模式 | 当前能从代码确认的行为 |
| --- | --- |
| `none` | 普通 Actor 工具固定使用。子 Agent 接收明确委派的 prompt，不拼接父历史快照 |
| `state` | 出现在运行时枚举与 Actor 记录里。在本文追踪的工具、创建和请求路径中没有专用注入分支，也不会触发 full 的水位捕获 |
| `full` | spawn 可记录水位或父会话来源；实际进入 fork 路径时仍须有调用方捕获的 `ForkContext`，否则该执行失败 |

[上下文模式枚举](../MiMo-Code/packages/cli/src/actor/schema.ts#L10-L20) · [普通工具创建](../MiMo-Code/packages/cli/src/tool/actor.ts#L545-L563) · [同会话水位与快照保存](../MiMo-Code/packages/cli/src/actor/spawn.ts#L771-L801) · [peer 会话来源](../MiMo-Code/packages/cli/src/actor/spawn.ts#L703-L720) · [缺少 fork 快照时的分支](../MiMo-Code/packages/cli/src/session/prompt.ts#L5925-L5961)

**具体的 full 调用长什么样？** `session` 工具里的 fork-query 会为目标会话捕获 system、历史、权限与水位，再创建临时子 Session，只把 read、grep、glob 放进 Actor 白名单。Checkpoint writer 也复用这条机制。它的 fork 模式可捕获父会话到水位的整个前缀，另一分支只构造 writer 的增量输入。可见 full 决定运行时消费快照的路径，快照里装多少取决于调用方。 [fork-query 捕获与白名单](../MiMo-Code/packages/cli/src/tool/session.ts#L73-L118) · [writer 的两种输入](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L941-L1014)

**父会话后来又追加消息，子 Agent 会立即看到吗？** 请求使用已冻结的 inheritedMessages，再加上水位之后且属于当前 Actor 的增量。后来的父消息不会因为 Session 相同就进入这个拼接。父 Agent 发现重要约束变更时，可以明确更新委派或另发消息，避免依赖共享 Session 推断已同步。 [源码](../MiMo-Code/packages/cli/src/session/prompt.ts#L5962-L5970)

```ts
const ownNew = msgs.filter(
  (m) => m.info.id > forkCtx.watermarkMsgID && m.info.agentID === lastUser.agentID,
)
const ownNewModelMsgs = yield* MessageV2.toModelMessagesEffect(ownNew, model, {
  languageProvider: (yield* provider.getLanguage(model)).provider,
})
const prebuiltSystem = forkCtx.system
lastSystemPrompt = prebuiltSystem
const modelMsgs: ModelMessage[] = [...forkCtx.inheritedMessages, ...ownNewModelMsgs]
```

## 工具、权限和上下文各查哪一层

1. **Actor 白名单。** 普通 Actor 工具优先复制目标角色的 `toolAllowlist`，否则写 `INHERIT`。在这层，`INHERIT` 对应没有显式数组白名单。角色、会话和执行权限仍继续参与计算。fork 里保存的工具是声明，真实执行使用运行时解析出的闭包。 [普通工具白名单](../MiMo-Code/packages/cli/src/tool/actor.ts#L545-L553) · [读取 Actor 白名单](../MiMo-Code/packages/cli/src/session/prompt.ts#L1807-L1814) · [fork 工具来源](../MiMo-Code/packages/cli/src/session/prompt.ts#L5971-L5978)
2. **运行时授权。** `Tool.Context.ask` 使用角色与会话权限，并根据身份决定是否可交互、从哪个 Session 继承授权。同会话子 Agent 可以从该 Session 取已发布的授权。系统 Agent 走非交互分支。普通后台子 Agent 仍可请求用户确认。fork 模型请求还会传入快照捕获的父规则，实际工具问权走自己的调用入口。 [问权路由](../MiMo-Code/packages/cli/src/agent/config.ts#L23-L48) · [工具请求授权](../MiMo-Code/packages/cli/src/session/prompt.ts#L1887-L1900) · [fork 模型请求权限](../MiMo-Code/packages/cli/src/session/prompt.ts#L6029-L6045)

## 面试官追问

**能复用上下文，为什么普通委派默认隔离？** 只让子 Agent 定位一个函数时，一段带文件范围和期望证据的 prompt 就够了。冻结大段历史会多带成本与旧假设。如果让独立执行接续复杂工作，已有失败尝试与已确认约束可能很值钱。比较时可以测重复读取数、子 Agent 请求输入和结果正确率，再根据任务选择传摘要还是完整快照。

**父 Agent 已批准工具调用，子 Agent 是否可以无限制执行同类操作？** 先看批准所涵盖的路径和模式，再看当前规则的拒绝条件与本次是否可交互。继承测试里，已授权范围可以复用，未覆盖范围会拒绝，显式 deny 仍有优先级。上下文模式和文件目录也各自独立。加了 full 不会据此创建 worktree。 [授权范围与 deny 测试](../MiMo-Code/packages/cli/test/permission/inherit.test.ts#L104-L224) · [peer 工作目录选择](../MiMo-Code/packages/cli/src/actor/spawn.ts#L703-L720)

## 怎样验证

Session schema 测试确认会话 可保存继承来源与水位，Actor 工具测试确认公开 spawn 参数拒绝旧的 `context` 字段。内部 spawn 用例分别检查 full 保存快照而 none 没有快照。若要验证最终行为，可在父历史中放唯一标记，再比较两种路径的出站请求，确认只有预期 fork 看到该标记。 [Session 字段测试](../MiMo-Code/packages/cli/test/session/context-inheritance.test.ts#L6) · [工具参数测试](../MiMo-Code/packages/cli/test/tool/actor.test.ts#L678) · [full 与 none 的测试](../MiMo-Code/packages/cli/test/actor/spawn.test.ts#L1219-L1287)
