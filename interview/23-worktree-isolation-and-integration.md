# 23. 两个 Agent 同时改一个文件，开 worktree 就够了吗？

[返回目录](../README.md) · [22. Inbox 并发与领取](22-inbox-claims-and-steering.md)

## 面试主问

两个 Agent 都要改 `src/export.ts`。放进不同 worktree 后，它们的单测都通过了，合并结果却失败。隔离到底保证了什么？谁来验证最终结果？

## 60–90 秒口述答案

worktree 解决的是并发写到同一份物理文件的问题。MiMo 的 Workflow 可以给每个隔离任务创建独立分支和检出目录，再把子 Agent 的 Instance 绑定到该目录。所以同一个相对路径落到两个工作区。当前实现记录初始 HEAD，成功且留下变更时返回 _worktree，干净或失败的工作区走清理路径。两个分支可能从同一个旧基线出发，各自通过并不能说明组合正确。最后我会由集成者确认变更范围和分支归属，把两份结果接到集成基线，再重跑覆盖交互的测试。Git 冲突只是一个信号，语义冲突还要用代码和测试确认。

## 共享目录、隔离目录与集成

| 场景 | MiMo 提供的机制 | 需要验收什么 |
| --- | --- | --- |
| 两个 Actor 共享目录 | `edit` 对本次文件操作按路径获取锁，并在临界区读当前内容 | 同一文件不会因为这一把锁自动获得跨 Agent 的任务级隔离。读到的旧假设可能已过时 |
| Workflow 选择 `isolation: "worktree"` | 创建 worktree，记录基线 HEAD，子 Agent 在绑定的 Instance 中运行 | 确认相对路径写入自己的目录，父工作区保持预期状态 |
| 将结果叠加到集成分支 | 分支结果可独立保留，Bash 对实际 Git 冲突附加归属提示 | 解决文本冲突后仍要测组合行为和最终提交 |

[编辑工具按路径串行](../MiMo-Code/packages/cli/src/tool/edit.ts#L75-L145) · [Workflow 创建并绑定目录](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L920-L957) · [Bash 冲突提示入口](../MiMo-Code/packages/cli/src/tool/bash.ts#L862-L875)

## 哪一层负责工作目录

Worktree 服务在父仓库级锁内运行 `git worktree add -b`，检查子目录 HEAD 是否附着在预期分支。Workflow 把新目录交给 `Instance.provide`，再创建受该目录约束的执行环境。这和 Workflow 脚本自身的文件 API 是不同入口。脚本 API 以 workspace 为根解析文件路径，隔离的 Agent 则有自己的 Instance。 [新分支和 HEAD 校验](../MiMo-Code/packages/cli/src/worktree/index.ts#L247-L278) · [Agent 实例绑定](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L925-L957) · [脚本文件 API](../MiMo-Code/packages/cli/src/workflow/workspace.ts#L31-L66)

结束时，`isPristine` 同时看工作区状态和当前 HEAD 与基线是否一致。Agent 已提交改动时，即使目录干净，HEAD 也可能变化。随后 Workflow 根据成功状态与 pristine 判定是否返回工作区。 [源码](../MiMo-Code/packages/cli/src/worktree/index.ts#L653-L659) · [保留与清理决策](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1030-L1043)

```ts
const isPristine = Effect.fn("Worktree.isPristine")(function* (directory: string, base: string) {
  const status = yield* git(["status", "--porcelain"], { cwd: directory })
  if (status.code !== 0) return false
  if (status.text.trim() !== "") return false
  const current = yield* git(["rev-parse", "HEAD"], { cwd: directory })
  return current.code === 0 && current.text.trim() === base
})
```

## 面试官追问

**Bash 如何区分真冲突和日志里刚好有 CONFLICT？** 关键字或命令形态只用于初筛。代码继续探测 `git ls-files --unmerged`、真实 Git 目录和对应操作标记，有未合并路径和操作现场才附加提示。这是给模型看的归属提醒，分支所有权和转交结果仍需核对。 [冲突探测](../MiMo-Code/packages/cli/src/tool/merge-conflict-notice.ts#L166-L193) · [提示内容](../MiMo-Code/packages/cli/src/tool/merge-conflict-notice.ts#L141-L156)

**两边没有文本冲突，合并后仍失败怎么排？** 固定共同基线，依次验证 A 单支、B 单支和 A+B。例如 A 改了返回值语义，B 在另一文件更新调用方，两个改动可以无冲突合并，却可能出现组合错误。先跑能区分三组的最小集成用例，再看组合 diff 和失败断言，最后对集成后的提交跑回归。这个方法将「哪一支引入错误」和「组合才触发」区分开。

## 怎样验证

Workflow 测试让两个子 Agent 写同一相对路径，再断言返回的工作目录不同。另一个用例核对隔离写入没有落到父目录。Bash 测试分别覆盖真实冲突和仅打印 CONFLICT 的命令。它们验证目录与检测边界，合并后的业务正确性需要针对最终提交再测。 [隔离写入用例](../MiMo-Code/packages/cli/test/workflow/runtime-worktree.test.ts#L91) · [并发同路径用例](../MiMo-Code/packages/cli/test/workflow/runtime-worktree.test.ts#L198-L247) · [冲突对照测试](../MiMo-Code/packages/cli/test/tool/bash-conflict-ownership.test.ts#L106-L161)
