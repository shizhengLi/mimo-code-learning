# 33. 有 Agent Loop 了，为什么还要 Dynamic Workflow？

> 对应 README 第 33 题。面试主题是依赖编排、失败重试和中断恢复。

## 面试主问

给你一个跨模块重构，先找影响面，再并行检查各模块，最后根据报告决定是否整合。为什么要写 Workflow？第二步有一个子任务失败，恢复会从哪里开始？

## 60–90 秒口述答案

我会把已知依赖写进 Workflow，把需要理解代码的步骤交给各个 Agent Loop。比如脚本先等待影响面清单，再并发启动模块检查，根据结果决定下一步。MiMo Code 用 QuickJS 跑脚本，宿主负责启动子 Agent 和限制并发。单个节点失败时，脚本可以配置有限重试，只有指定失败类型才会重试。进程中断后的恢复是另一条路径，脚本重新执行，已成功记入日志且键匹配的节点直接返回旧结果，失败或缺记录的节点重新启动。需要 worktree 的节点每次都启动，因为日志只保存返回结果，恢复时还得有实际工作目录和改动。

## 从脚本入口走到恢复

1. **先找脚本再执行。** 工具支持传名字或内联脚本。名称解析从当前目录向上查找，每层先找 `.mimocode/workflows` 再找 `.claude/workflows`。Runtime 保存运行关联的脚本和元数据，在 QuickJS 环境执行脚本，子 Agent 调用经宿主接口实现。 [工具入口](../MiMo-Code/packages/cli/src/tool/workflow.ts) · [脚本解析](../MiMo-Code/packages/cli/src/workflow/resolve.ts#L4-L28) · [执行入口](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1390-L1415)
2. **失败重试发生在一次节点调用内部。** 普通节点受运行内和全局并发限制。重试上限包含首次执行，默认一次。启动被拒、超时和 Actor 错误可按配置重试，重试间有退避。脚本最终拿到这次调用的结果，进度统计仍会记录各次实际启动。 [原因定义](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L695-L714) · [重试循环](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1099-L1137)
3. **恢复重新跑编排，复用匹配结果。** 普通 Agent 的键包含 prompt、Agent 类型、原始模型引用、schema、phase 和同键出现次数。成功调用尝试追加日志，`null` 失败不记。恢复前校验脚本哈希，脚本修改时从新日志开始。相同 prompt 在同一流程出现两次，要依靠序号区分。 [键生成](../MiMo-Code/packages/cli/src/workflow/persistence.ts#L25-L49) · [成功记录](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1138-L1151) · [恢复与脚本变更](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1539-L1585)

```ts
// Isolated agents are never journaled in v1 (their deliverable is a
// worktree the journal can't reconstruct) — always spawn.
if (o.isolation !== "worktree") {
  const base = journalKeyBase(promptStr, {
    agentType: o.agentType,
    model: o.model,
    schema: o.schema,
    phase: o.phase,
  })
  const n = occ.get(base) ?? 0
  occ.set(base, n + 1)
  const key = base + ":" + n
  if (journal.results.has(key)) {
    // Cache hit: no spawn, no agentCount increment (would hit the 1000
    // cap on replays alone). Outcome counter DOES climb so the live view
    // reflects reality as replay proceeds.
    entry.succeeded++
    markAgentNode("succeeded", journal.results.get(key))
    scheduleFlush(entry)
    return Promise.resolve(journal.results.get(key))
  }
```

[普通节点命中与 worktree 分流源码](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1078-L1098)

## 面试官追问

**发过一次写操作，进程在写日志之前挂了，会再发一次吗？** 有可能。子 Agent 执行动作与工作流追加结果日志之间存在窗口，日志写入失败也被容错。对有副作用的节点，需要按业务动作设计幂等键，或在重试前查询产物是否已经生成。只读检索和摘要更容易安全复用。

**为什么固定编排里面还放 Agent？** 脚本可以稳定表达清单产出、分发和汇总之间的依赖。每个模块怎么找入口、读哪些代码、怎样解释冲突，交给该节点里的 Agent 根据仓库内容决定。先把流程的确定部分写成代码，也更容易注入失败做回归。

## 怎样验证

准备一个固定脚本，先完成 A，令后续 B 第一次超时。分别检查配置重试时 B 的调用次数，以及不重试并恢复时 A 是否从日志返回、B 是否重新启动。再修改脚本后恢复，检查旧记录不会被当成新版本节点结果。最后用 worktree 节点验证恢复后重新创建执行环境。 [重试测试](../MiMo-Code/packages/cli/test/workflow/retry.test.ts#L30-L119) · [持久化键用例](../MiMo-Code/packages/cli/test/workflow/persistence.test.ts#L193-L228)
