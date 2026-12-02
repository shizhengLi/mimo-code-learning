# 39. 系统设计题：怎么为大型单体仓库做一个迁移 Agent？

> 对应 README 第 39 题。面试主题是依赖拆分、并行隔离、验收和断点恢复。

## 面试主问

把一个包含上百个模块的仓库从旧客户端迁到新接口。一部分模块依赖共享类型，有些迁移会改到同一个文件。你会怎样拆任务、并行执行，并在中途失败后恢复？

## 60–90 秒口述答案

先固定基线提交，用符号检索和引用关系生成影响清单，再跑旧版测试留一份基线。我会先迁移兼容层和共享类型，把强耦合模块并成一个单元，依赖满足且预计不碰同一组文件的模块才并行。MiMo Code 的 Workflow 能启动 worktree 隔离的 Agent，成功且有改动会交回分支和路径，便于随后审阅。我会为每个单元另外记录基线、依赖产物、提交和测试结果，因为普通 Workflow 日志能复用文本或结构化结果，隔离节点恢复时会重跑。失败后先检查同批产物，再重跑失败节点及受它影响的下游。集成队列按依赖顺序合入，出现共享文件冲突就退回审查，最后跑整仓测试，并在影响共享分支前走人工确认。

## 把方案落到源码

1. **先建立迁移清单和验收门槛。** 例如先加兼容层，再迁移 A、B 的独立调用点，最后迁移依赖 A 的 C。工作流表达“先产出清单，再分发，再汇总”。普通节点的结果可按日志键复用，复用规划时要让输入包含基线提交和实际依赖产物版本。 [普通节点恢复](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1078-L1098)
2. **编辑单元用 worktree 隔离。** 创建时用 `git worktree add -b` 并检查 HEAD 是否挂到目标分支。Workflow 完成后用工作目录状态和基线 HEAD 判断是否有变化，有改动的成功产物通过 `_worktree` 返回。业务集成层应另外确认补丁已提交、测试运行在哪个提交以及修改是否越过单元范围。 [创建分支](../MiMo-Code/packages/cli/src/worktree/index.ts#L245-L277) · [变更判断](../MiMo-Code/packages/cli/src/worktree/index.ts#L648-L659) · [Workflow 产物](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1024-L1042)
3. **区分会话水位与迁移状态。** Checkpoint writer 成功后才提交消息水位，失败后下一次仍覆盖原来的增量。这给迁移账本提供了同样的顺序约束：先验证并持久化提交，再标记单元完成。隔离节点每次尝试创建新 worktree，恢复时按账本验证旧提交能否复用。 [Checkpoint 水位](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1082-L1105) · [隔离节点重试](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1154-L1185)
4. **给合入动作单独授权。** 我会把操作共享分支的权限留给集成阶段。运行时权限先评估规则，显式拒绝优先，过往批准可在允许的条件下升级 ask。集成前要按单元核对 diff、测试和依赖基线，涉及受保护目录或共享分支时用预先配置的规则要求确认。 [权限规则判断](../MiMo-Code/packages/cli/src/permission/index.ts#L249-L276)

```ts
const isPristine = Effect.fn("Worktree.isPristine")(function* (directory: string, base: string) {
  const status = yield* git(["status", "--porcelain"], { cwd: directory })
  if (status.code !== 0) return false
  if (status.text.trim() !== "") return false
  const current = yield* git(["rev-parse", "HEAD"], { cwd: directory })
  return current.code === 0 && current.text.trim() === base
})
```

[工作区是否有改动的判定](../MiMo-Code/packages/cli/src/worktree/index.ts#L653-L659)

## 面试官追问

**一百个模块，为什么不用一百个 Actor 同时改？** 同一依赖需要先稳定版本，多个模块也可能共享配置和测试资源。按依赖图和实际文件冲突分波执行，限制每波并发，把共享文件交给一个明确的拥有者。把等待依赖与等待算力分别计时，才能知道并发增大后哪里还堵着。

**一个仓库中途升级了基线，怎么决定哪些要重跑？** 为每个单元保存入口提交、上游单元产物 ID、测试集版本和验收结论。上游补丁变更后遍历受影响的下游，重新验证对应提交。与变更无关的单元可在确认能合入新基线后保留。即使两个 worktree 分别测试通过，集成后也要验证接口组合。

## 怎样验证

构造 A、B 并行且 C 依赖 A 的仓库。故意让 A 的旧接口测试先失败，检查 C 未进入可合入队列、B 已通过的补丁仍可独立验收。再让 A、B 修改同一路径，验证改动在各自 worktree，集成层会发现冲突。最后在「测试通过、账本未更新」时中断，用提交和测试凭据恢复，核对同一补丁只集成一次。 [并行 worktree 回归](../MiMo-Code/packages/cli/test/workflow/runtime-worktree.test.ts#L198-L248)
