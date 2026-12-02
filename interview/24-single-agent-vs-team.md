# 24. 一个 Agent、多个子 Agent、Team，怎么选？

[返回目录](../README.md) · [23. Worktree 隔离与集成](23-worktree-isolation-and-integration.md)

## 面试主问

修一个跨模块问题并补测试，你会交给单 Agent、几个子 Agent，还是建立 Team？怎样证明并行节省了时间？

## 60–90 秒口述答案

先看任务依赖。如果接口契约还没确认、文件重叠、改动要靠同一轮反馈推动，用一个 Agent 更容易收敛。读入口、找测试、查类似实现可以分给独立子 Agent。主 Agent 给清楚输入和输出，收回证据后统一修改。要并行写多个模块，先确认接口和各方可写范围，给独立工作区，再安排集成者。需要多个会话持续沟通、动态领任务时，才值得承担团队协调成本。MiMo 有 Actor 派发、结果回报和组等待，Team 文件用来记录成员。对比其他工具时，我会按执行单元、通信、状态和隔离来讲，并测完成率、时间、token 和集成失败。

## 用同一个修复任务做三次设计

| 选型 | 任务怎么拆 | 适用条件 |
| --- | --- | --- |
| 单 Agent | 定位导出入口，修改字段映射，补用例，运行集成测试 | 依赖强，文件重叠，写入顺序重要 |
| 主 Agent 加多个子 Agent | A 查字段传递，B 查回归测试，主 Agent 合并证据并写补丁 | 探索输出可以独立验收，结果能用短摘要和文件位置交接 |
| 多会话协作 | 先约定返回值和验收标准，再分派 API、调用方、集成验证，并跟踪状态 | 工作单元独立但存在多轮沟通，且有明确的集成者 |

MiMo 的普通子 Agent 可通过 `actor.spawn` 异步执行，用 Inbox 传回结果。组等待以 Session 和 Actor 身份去重，对各执行单位聚合结果。Team Service 的成员文件回答「谁在队伍里」，具体任务及负责人另有 Task Registry。下段代码展示组等待的结果统计，调用方仍要按验收要求解释成功和失败。 [Actor 派发](../MiMo-Code/packages/cli/src/actor/spawn.ts#L771-L840) · [终态回报](../MiMo-Code/packages/cli/src/actor/notification.ts#L26-L57) · [Team 成员](../MiMo-Code/packages/cli/src/team/index.ts#L61-L99) · [源码](../MiMo-Code/packages/cli/src/actor/group.ts#L142-L149)

```ts
const out = yield* Effect.forEach(resolved, (r) => memberResult(r.m, r.entry, r.outcome))
const counts = {
  success: out.filter((x) => x.outcome === "success").length,
  failure: out.filter((x) => x.outcome === "failure").length,
  cancelled: out.filter((x) => x.outcome === "cancelled").length,
  unknown: out.filter((x) => x.outcome === "unknown").length,
}
return { status, total: out.length, counts, members: out } satisfies JoinResult
```

## 怎么和 Claude Code、Codex 对照

- **Claude Code Subagents。** 官方文档称每个子 Agent 有独立上下文窗口、工具和权限配置。适合将探索过程留在委派上下文，只把结果交回。 [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)
- **Claude Code Agent Teams。** 官方文档把 leader、独立 teammate 会话、共享任务列表与 mailbox 列为协作组成。用这个对照，可以解释为何需要持续协作的多个会话比一次短委派需要更多协调。 [Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams)
- **Codex 公开实现。** 在固定提交 `a3bca8a` 的 multi-agent v2 路径，`spawn_agent` 通过线程创建入口返回新线程信息，`send_message` 可按目标发送消息，`wait_agent` 等待输入活动并设置超时，消息、用户输入都可能唤醒它。MiMo 的显式 group join 则聚合指定成员的结局。这是等待语义可核对的一处区别。 [Codex spawn](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L90-L158) · [Codex send](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/send_message.rs#L34-L46) · [Codex wait](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs#L51-L107) · [MiMo 汇合条件](../MiMo-Code/packages/cli/src/actor/group.ts#L152-L181)

## 面试官追问

**怎么证明并行划算？** 固定仓库初始提交、任务、验收用例、模型和总资源预算。对同一组任务比较单 Agent、双子 Agent 探索和隔离并行写三组。完成率按最终测试与需求断言算。时间从用户提交计到集成验证结束，包含等待、合并及重做。token 加总父子所有请求，并单记缓存读写。冲突次数分 Git 冲突和无文本冲突但集成失败两类。可以报告中位数和长尾延迟，再看低依赖任务的提速是否抵得过高依赖任务的重复工作。

**两个子 Agent 都汇报完成，主 Agent 可以直接结束吗？** 先看各自报告的范围和证据。A 找到实现，B 找到用例，只证明调查完成。主 Agent 仍要对原始需求验证，有工作区变更时还要验证集成后的代码。 [组结果字段](../MiMo-Code/packages/cli/src/actor/group.ts#L108-L123)

## 怎样验证

MiMo 有覆盖 spawn 与终态收尾的防死锁测试，可读它确认调度边界。选型优劣需另做任务级评测，收集各组的失败原因与最终结果，才能知道时间花在解决问题还是协调和重做上。 [防死锁测试](../MiMo-Code/packages/cli/test/actor/spawn-no-deadlock.test.ts)
