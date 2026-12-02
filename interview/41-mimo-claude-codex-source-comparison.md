# 41. 同一个修 Bug 任务，MiMo Code、Claude Code、Codex 怎么对比？

> 对应 README 第 41 题。面试主题是 Agent Loop、上下文管理、并行执行和权限边界。

## 面试主问

一个配置加载器把用户明确填写的 `retries: 0` 误当成缺省值。请用三套 Agent 修复这个问题。任务要求保留缺省行为、补回归测试，并让另一个 Agent 独立检查改动。面试里怎样讲清它们的架构差异？

## 60–90 秒口述答案

我会给三套 Agent 同一个仓库提交和验收条件，再沿一次任务看五个点。第一，工具结果回来后，循环根据什么继续或结束。第二，工具清单和 system 稳定时，请求前缀是否有利于缓存。第三，长历史撑满窗口后，下次模型调用还能看到哪些约束。第四，独立审查拿到怎样的上下文，两个写任务能否隔开。第五，测试或写入权限不足时在哪里阻断或请求批准。MiMo Code 源码里能追到 assistant 分类、前缀快照及 checkpoint 回退。Codex 可以定位到公开 Rust 源码的 turn 和压缩分支。Claude Code 的对照用 Anthropic 公开说明，内部判断只讲到公开证据能支持的层次。端到端跑分解释的是各套产品和模型一起工作的表现，运行时收益要靠控制变量或同一实现内的开关实验来量。

## 沿同一个修复任务核对五个机制

1. **循环结束。** MiMo Code 会分类 assistant 的结果，正常收尾路径还可能等子 Agent 或经过 Goal 验收。Codex 在采样后结合模型是否需要后续步骤与待处理输入，计算 `needs_follow_up`，无后续时进入 stop hooks，hook 还能提交继续条件。Claude Code 的官方文档描述了收集信息、执行和验证的循环，以及用户可以在途中纠偏。三套实验都应记录最后一次本地测试之后，是否还发了模型请求、是否等待审查结果，以及最终改动是否通过外部验收。 [MiMo 分类与收尾](../MiMo-Code/packages/cli/src/session/prompt.ts#L5447-L5487) · [Codex 后续判断](https://github.com/openai/codex/blob/d62166e0c83029d2be914c8debbaa9b9a2b37833/codex-rs/core/src/session/turn.rs#L741-L760) · [Codex Stop hook](https://github.com/openai/codex/blob/d62166e0c83029d2be914c8debbaa9b9a2b37833/codex-rs/core/src/session/turn.rs#L871-L912) · [Claude Code 运行机制](https://code.claude.com/docs/en/how-claude-code-works#the-agentic-loop)
2. **前缀缓存。** MiMo Code 按 profile 保存 system、工具快照与哈希，工具哈希变动时更新前缀快照。Codex 工程文章说明了如何让后续请求保留精确前缀，以及工具、模型或工作目录变化可能影响命中。Anthropic 文档分别说明 API 的前缀缓存规则，以及 Claude Code 的 fork 子 Agent 怎样在首次请求复用父会话缓存。实验应同时采集输入总量和缓存读取量，避免只比较百分比。 [MiMo 快照使用点](../MiMo-Code/packages/cli/src/session/prompt.ts#L6218-L6251) · [Codex 请求前缀](https://openai.com/index/unrolling-the-codex-agent-loop/#performance-considerations) · [Anthropic API 缓存](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · [Claude Code 子 Agent](https://code.claude.com/docs/en/sub-agents)
3. **溢出后的恢复。** MiMo Code 主 Agent 收到 Provider 溢出信号后优先尝试从 checkpoint 重建，writer 失败或相关配置关闭时有压缩回退。压缩投影记录摘要、文件清单和尾部边界。Codex 的收尾循环有自动压缩分支，在所读提交里能看到远端 v2 和不支持远端时的本地分支。Claude Code 文档描述了自动摘要和 `/compact` 的保留重点。实验可在前文放入「缺省值仍为 3」这一约束，比较恢复后的代码和回归测试是否同时覆盖 `0` 与缺省输入。 [MiMo 重建分支](../MiMo-Code/packages/cli/src/session/prompt.ts#L6468-L6516) · [MiMo 压缩投影](../MiMo-Code/packages/cli/src/session/compaction.ts#L600-L614) · [Codex 压缩触发](https://github.com/openai/codex/blob/d62166e0c83029d2be914c8debbaa9b9a2b37833/codex-rs/core/src/session/turn.rs#L797-L852) · [Codex 压缩分支](https://github.com/openai/codex/blob/d62166e0c83029d2be914c8debbaa9b9a2b37833/codex-rs/core/src/session/turn.rs#L1983-L2026) · [Claude Code 上下文](https://code.claude.com/docs/en/how-claude-code-works#when-context-fills-up)
4. **并行与隔离。** MiMo Code 的 Workflow 可以为子任务创建 worktree，并在成功且留下改动时交回分支与路径。Claude Code 支持给子 Agent 配置 `isolation: worktree`。Codex 的子 Agent 文档说明父线程收集结果，桌面端文档另有以任务为单位的 Git worktree 与交接。用只读审查测上下文委派，再用两个独立编辑测工作区隔离。记录每个执行的 cwd 和 diff，再跑集成测试。 [MiMo 隔离入口](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1154-L1185) · [MiMo worktree 产物](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1030-L1042) · [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents) · [Codex Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Codex 桌面端 Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees)
5. **权限。** MiMo Code 的工具权限先判断显式拒绝，允许在特定条件下用批准升级 ask。Claude Code 公开文档描述权限规则、工作目录和沙箱。Codex 公开代码能看到命令策略判断禁止、需要审批等结果。评测时给三套产品同一项允许的本地测试，再设置一个受保护的临时路径，检查访问是否被阻止或转成审批，记录审批等待时间。 [MiMo 权限判断](../MiMo-Code/packages/cli/src/permission/index.ts#L249-L276) · [Claude Code 权限](https://code.claude.com/docs/en/permissions#permission-system) · [Codex 执行策略](https://github.com/openai/codex/blob/d62166e0c83029d2be914c8debbaa9b9a2b37833/codex-rs/core/src/exec_policy.rs#L404-L448)

```ts
const currentToolsHash = SessionPrefixSnapshot.toolsHash(tools, activeTools)
const currentTools = yield* Effect.promise(() => SessionPrefixSnapshot.snapshotTools(tools, activeTools))
const resolvedPrefix = yield* Effect.gen(function* () {
  if (!frozen) {
    const snapshot = yield* SessionPrefixSnapshot.pin({
      sessionID,
      profileKey: prefixProfileKey,
      system: initialPrefix.system,
      toolsHash: currentToolsHash,
      tools: currentTools,
      watermarkMessageID: lastUser.id,
    })
    return { prefix: initialPrefix, snapshot }
  }
  if (frozen.tools && frozen.tools_hash === currentToolsHash) return { prefix: initialPrefix, snapshot: frozen }
```

[MiMo Code 固化请求前缀的分支](../MiMo-Code/packages/cli/src/session/prompt.ts#L6218-L6232)

## 面试官追问

**各自只能跑不同模型，怎么得出架构结论？** 产品对比报告模型与客户端的组合结果。归因某项设计时，再做同一产品内的配对实验，例如固定模型与任务，对照工具清单是否变化、是否触发压缩、是否并行审查。遇到不同计费口径，同时保留原始输入、输出、缓存用量和实际价格。

**哪套最适合这个任务？** 先看两个隐藏断言能否同时通过，外加无关文件改动和审查发现率。这个单点 Bug 可以测试三套产品的基础路径。长历史、并行修改和受限权限需要分别构造场景，才有足够的样本判断工程取舍。

## 怎样验证

固定仓库版本、依赖、初始工作区和验收脚本。为 `0`、缺省与显式正数编写隐藏断言，审查设置为只读。短任务与长历史各做多轮，交错运行顺序，记录客户端版本、模型、权限、真实发生的压缩次数、模型调用数、缓存读取量和测试结果。把运行时间拆成执行与人工等待，给观察不到的指标留空。本文是源码和公开资料对照，三套产品的同题跑分留给这套实验。
