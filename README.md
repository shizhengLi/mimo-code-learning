# mimo-code-learning

面向阿里、字节、腾讯、小红书等公司 Agent 开发校招与实习面试的 **MiMo Code 源码拆解提纲**，共 42 篇。学习基线为本仓库提交 `8671678` 中的 MiMo Code 源码。MiMo Code 基于 OpenCode fork 构建，涉及上游沿革的篇目会核对对应版本和提交。 [MiMo Code 中文 README](MiMo-Code/README.zh.md)

每篇从一个面试主问开始，正文计划先给 **60–90 秒口述答案**，再顺着一个具体输入读入口函数、关键分支和可观察结果，最后用一个失败场景回答追问，并用测试或最小复现验证。有跨产品对照的篇目会标明版本和证据来源。源码讲解以短代码片段、真实状态和输入输出为主。

## 源码笔记

- **Skill** · [01. MiMo Code 的 Skill 加载](notes/01-mimo-code-skill-loading.md) · [02. Skill 检索与路由](notes/02-mimo-code-skill-search.md) · [03. Codex 与 MiMo Code 的 Skill 对比](notes/03-codex-vs-mimo-code-skills.md)
- **记忆** · [04. MiMo Code 的三层记忆](notes/04-mimo-code-memory.md) · [05. Codex 与 MiMo Code 的记忆对比](notes/05-codex-vs-mimo-code-memory.md)
- **上下文压缩** · [06. MiMo Code 的压缩与面试追问](notes/06-mimo-code-context-compaction.md) · [07. Codex 的压缩原理](notes/07-codex-context-compaction.md)
- **多 Agent** · [08. MiMo Code 与 Codex 的 Subagent 架构](notes/08-mimo-code-vs-codex-multi-agent.md)
- **沙箱** · [09. 沙箱原理与两套实现对比](notes/09-sandbox-mimo-code-vs-codex.md)
- **Checkpoint 与回滚** · [10. 两套系统如何恢复上下文、撤回对话和还原文件](notes/10-checkpoint-and-rollback-mimo-code-vs-codex.md)

## 面试复习路线

- **阿里方向练习 · Agent 平台与工程落地**：04 → 27 → 29 → 31 → 33 → 39
- **字节方向练习 · 并发调度与成本评测**：12 → 20 → 22 → 24 → 37 → 40
- **腾讯方向练习 · 服务端与故障恢复**：05 → 09 → 11 → 29 → 35 → 36
- **小红书方向练习 · 上下文体验与任务质量**：07 → 08 → 15 → 26 → 38 → 41

以上是按岗位能力设计的模拟复习路线。准备时间有限时，可以先练第 02、08、11、20、22、29、37、41 篇。

## 一、先讲清一次 Agent 请求

### 01. [MiMo Code 的架构怎么讲？](interview/01-architecture.md)

从 CLI、服务端与 SDK 三个入口往下读，标出会话、模型、工具和存储的分工。追问：相比 OpenCode，哪些能力是沿用的，哪些改动需要查上游提交才能归因？

源码入口 · [`src/index.ts`](MiMo-Code/packages/cli/src/index.ts) · [`src/cli/cmd/run.ts`](MiMo-Code/packages/cli/src/cli/cmd/run.ts) · [`src/server/server.ts`](MiMo-Code/packages/cli/src/server/server.ts) · [`src/session/prompt.ts`](MiMo-Code/packages/cli/src/session/prompt.ts)

### 02. [模型说「完成了」，Agent 凭什么结束？](interview/02-agent-loop.md)

走读用户消息写入、主循环、工具回填和退出分支。追问：Provider 返回 stop 但仍有工具调用，或者工具完成后没有最终文本，下一轮还跑吗？

源码入口 · [`src/session/prompt.ts`](MiMo-Code/packages/cli/src/session/prompt.ts) · [`src/session/processor.ts`](MiMo-Code/packages/cli/src/session/processor.ts) · [`test/session/auto-resume-after-tools.test.ts`](MiMo-Code/packages/cli/test/session/auto-resume-after-tools.test.ts)

### 03. [一个流式响应如何变成可保存的会话消息？](interview/03-streaming-message-persistence.md)

跟踪文本增量、工具调用和收尾状态怎样写入 Message/Part，再看它们如何转成模型请求。追问：断流时半截工具调用怎么收尾？

源码入口 · [`src/session/llm.ts`](MiMo-Code/packages/cli/src/session/llm.ts) · [`src/session/processor.ts`](MiMo-Code/packages/cli/src/session/processor.ts) · [`src/session/message-v2.ts`](MiMo-Code/packages/cli/src/session/message-v2.ts) · [`test/session/prompt-orphan-tool-parts.test.ts`](MiMo-Code/packages/cli/test/session/prompt-orphan-tool-parts.test.ts)

### 04. [为什么同一个会话不能随便启动两个执行循环？](interview/04-run-ownership.md)

从运行状态和执行所有权读重入、中断和迟到写入的处理。追问：旧请求尚未退干净，新请求马上进来，谁能提交结果？

源码入口 · [`src/session/run-state.ts`](MiMo-Code/packages/cli/src/session/run-state.ts) · [`src/session/execution-ownership.ts`](MiMo-Code/packages/cli/src/session/execution-ownership.ts) · [`src/session/prompt.ts`](MiMo-Code/packages/cli/src/session/prompt.ts) · [`test/session/fenced-run.test.ts`](MiMo-Code/packages/cli/test/session/fenced-run.test.ts)

### 05. [429、网络中断和工具失败可以共用一套重试吗？](interview/05-retry-and-tool-settlement.md)

跟踪 Provider 错误映射、会话重试及工具失败收尾。追问：命令可能已经执行成功，只是结果没有传回来，重试会造成什么副作用？

源码入口 · [`src/provider/error.ts`](MiMo-Code/packages/cli/src/provider/error.ts) · [`src/session/retry.ts`](MiMo-Code/packages/cli/src/session/retry.ts) · [`src/session/processor.ts`](MiMo-Code/packages/cli/src/session/processor.ts) · [`src/tool/settlement.ts`](MiMo-Code/packages/cli/src/tool/settlement.ts)

### 06. [为什么 Agent 会原地打转，运行时能发现什么？](interview/06-loop-detection-and-recovery.md)

用重复工具动作和重复文本两个例子走读检测与恢复。追问：编译、修复、再编译本来就会重复，如何避免误判？

源码入口 · [`src/session/prompt/loop-streak.ts`](MiMo-Code/packages/cli/src/session/prompt/loop-streak.ts) · [`src/session/prompt/text-loop-recovery.ts`](MiMo-Code/packages/cli/src/session/prompt/text-loop-recovery.ts) · [`src/session/try-best-detector.ts`](MiMo-Code/packages/cli/src/session/try-best-detector.ts) · [`test/session/loop-streak.test.ts`](MiMo-Code/packages/cli/test/session/loop-streak.test.ts)

## 二、上下文窗口、压缩与缓存

### 07. [模型有 128K 窗口，Agent 实际能用多少？](interview/07-context-window-budget.md)

从模型限额、预留空间和上一轮 token 用量推导触发判断。追问：账单上的缓存 token、可用输入额度和输出额度各起什么作用？

源码入口 · [`src/session/overflow.ts`](MiMo-Code/packages/cli/src/session/overflow.ts) · [`src/session/message-v2.ts`](MiMo-Code/packages/cli/src/session/message-v2.ts) · [`test/session/overflow.test.ts`](MiMo-Code/packages/cli/test/session/overflow.test.ts)

### 08. [自动压缩究竟留下了什么？](interview/08-compaction-projection.md)

读 MiMo 的压缩触发、摘要、按 API 轮分组、文件清单和尾部保留，并与 Claude Code 公开的自动压缩和 `/compact` 行为对照。追问：为什么从最近 N 条消息切一刀，可能把工具调用与结果拆散？

源码入口 · [`src/session/compaction.ts`](MiMo-Code/packages/cli/src/session/compaction.ts) · [`src/session/message-v2.ts`](MiMo-Code/packages/cli/src/session/message-v2.ts) · [`test/session/compaction-projection.test.ts`](MiMo-Code/packages/cli/test/session/compaction-projection.test.ts)

### 09. [上下文溢出了，生成摘要的请求也超限怎么办？](interview/09-context-overflow-recovery.md)

比较 MiMo 的预防性压缩与请求溢出后的处理，核对失败回滚与回放边界，再检查 Codex 公开实现的压缩触发与恢复分支。追问：上一条用户消息很大，重放时怎样保住需求与附件的可用性？

源码入口 · [`src/session/compaction.ts`](MiMo-Code/packages/cli/src/session/compaction.ts) · [`src/session/prompt.ts`](MiMo-Code/packages/cli/src/session/prompt.ts) · [`test/session/prompt-rebuild-loop.test.ts`](MiMo-Code/packages/cli/test/session/prompt-rebuild-loop.test.ts)

### 10. [一次大日志为什么会同时打满上下文、拖慢客户端？](interview/10-tool-output-budget.md)

分别跟踪命令输出的预览与归档、历史工具结果的压缩，以及 `SessionPrune` 的 Checkpoint 阈值。追问：原始错误恰好在被截掉的地方，后续还能怎么定位？

源码入口 · [`src/tool/bash.ts`](MiMo-Code/packages/cli/src/tool/bash.ts) · [`src/tool/truncate.ts`](MiMo-Code/packages/cli/src/tool/truncate.ts) · [`src/session/prune.ts`](MiMo-Code/packages/cli/src/session/prune.ts) · [`src/session/compaction.ts`](MiMo-Code/packages/cli/src/session/compaction.ts)

### 11. [Checkpoint、会话压缩和代码快照分别恢复什么？](interview/11-checkpoint-and-snapshot.md)

对比模型输入重建、历史压缩与工作区快照，跟读写入与恢复边界。追问：后台 Checkpoint 写到一半或超时，前台应该如何继续？

源码入口 · [`src/session/checkpoint.ts`](MiMo-Code/packages/cli/src/session/checkpoint.ts) · [`src/session/boundary.ts`](MiMo-Code/packages/cli/src/session/boundary.ts) · [`src/session/compaction.ts`](MiMo-Code/packages/cli/src/session/compaction.ts) · [`src/snapshot/index.ts`](MiMo-Code/packages/cli/src/snapshot/index.ts) · [`test/session/checkpoint-watermark-transactional.test.ts`](MiMo-Code/packages/cli/test/session/checkpoint-watermark-transactional.test.ts)

### 12. [换一个工具定义，为什么可能让下一轮缓存失效？](interview/12-prompt-prefix-and-cache.md)

读 MiMo 系统提示与工具前缀的哈希、冻结和轮换，再结合 Anthropic API 的缓存断点和 Codex 公开的提示构造，区分客户端前缀稳定与服务端缓存复用。追问：新增工具或变更权限时，如何权衡前缀稳定与配置及时生效？

源码入口 · [`src/session/prefix-snapshot.ts`](MiMo-Code/packages/cli/src/session/prefix-snapshot.ts) · [`src/session/llm-request-prefix.ts`](MiMo-Code/packages/cli/src/session/llm-request-prefix.ts) · [`src/provider/transform.ts`](MiMo-Code/packages/cli/src/provider/transform.ts) · [`test/session/prefix-snapshot.test.ts`](MiMo-Code/packages/cli/test/session/prefix-snapshot.test.ts)

## 三、会话持久化、记忆与恢复

### 13. [AGENTS.md 是怎么进入模型上下文的？](interview/13-project-instruction-loading.md)

按配置来源、会话系统提示和文件读取后的规则补充逐段追踪。追问：仓库根与子目录的说明冲突时，运行时收集了什么，模型又看到了什么？

源码入口 · [`src/config/config.ts`](MiMo-Code/packages/cli/src/config/config.ts) · [`src/session/instruction.ts`](MiMo-Code/packages/cli/src/session/instruction.ts) · [`src/session/system.ts`](MiMo-Code/packages/cli/src/session/system.ts) · [`src/tool/read.ts`](MiMo-Code/packages/cli/src/tool/read.ts) · [`test/session/instruction.test.ts`](MiMo-Code/packages/cli/test/session/instruction.test.ts)

### 14. [持久化的完整聊天记录，等于下一轮发给模型的消息吗？](interview/14-history-and-model-context.md)

从 SQLite 会话表和消息投影出发，比较分页读历史与构建模型输入。追问：经过压缩和恢复后，UI 历史与模型输入为什么可以不同？

源码入口 · [`src/session/session.sql.ts`](MiMo-Code/packages/cli/src/session/session.sql.ts) · [`src/session/session.ts`](MiMo-Code/packages/cli/src/session/session.ts) · [`src/session/message-v2.ts`](MiMo-Code/packages/cli/src/session/message-v2.ts) · [`src/session/projectors.ts`](MiMo-Code/packages/cli/src/session/projectors.ts)

### 15. [长期记忆怎么写、怎么搜、为什么会搜不到？](interview/15-long-term-memory-search.md)

读记忆服务、写入门控及 SQLite FTS 查询，核对中文检索测试。追问：召回命中但信息过时，谁负责纠正，如何评估？

源码入口 · [`src/memory/service.ts`](MiMo-Code/packages/cli/src/memory/service.ts) · [`src/memory/write-gate.ts`](MiMo-Code/packages/cli/src/memory/write-gate.ts) · [`src/memory/fts-query.ts`](MiMo-Code/packages/cli/src/memory/fts-query.ts) · [`test/memory/cjk-migration.test.ts`](MiMo-Code/packages/cli/test/memory/cjk-migration.test.ts)

### 16. [自动提炼记忆，如何防止把一次性猜测当成长期事实？](interview/16-auto-dream-memory-consolidation.md)

走读 Auto Dream 的触发与写入链路，检查已有写入约束。追问：用户在不同会话给过相反偏好，如何验证新规则不会污染其他任务？

源码入口 · [`src/session/auto-dream.ts`](MiMo-Code/packages/cli/src/session/auto-dream.ts) · [`src/memory/reconcile.ts`](MiMo-Code/packages/cli/src/memory/reconcile.ts) · [`src/tool/memory.ts`](MiMo-Code/packages/cli/src/tool/memory.ts) · [`test/session/auto-dream-memory-write.test.ts`](MiMo-Code/packages/cli/test/session/auto-dream-memory-write.test.ts)

### 17. [Agent 忘了昨天的排障过程，怎么找回一条关键命令？](interview/17-history-search-and-original-parts.md)

从 history 工具追到历史分块、索引和结果定位，比较会话回看与记忆检索的输入输出。追问：能否可靠找回某条工具输出的原文？

源码入口 · [`src/tool/history.ts`](MiMo-Code/packages/cli/src/tool/history.ts) · [`src/history/service.ts`](MiMo-Code/packages/cli/src/history/service.ts) · [`src/history/chunk.ts`](MiMo-Code/packages/cli/src/history/chunk.ts) · [`src/history/fts-query.ts`](MiMo-Code/packages/cli/src/history/fts-query.ts)

### 18. [导入 Claude Code 或 Codex 会话后，接着聊到底意味着什么？](interview/18-external-session-import.md)

对照两个导入器、统一导入链路和测试夹具，检查消息、工具结果和来源标识怎样映射。追问：哪些状态必须重新建立，重复导入如何核对？

源码入口 · [`src/session/claude-import.ts`](MiMo-Code/packages/cli/src/session/claude-import.ts) · [`src/session/codex-import.ts`](MiMo-Code/packages/cli/src/session/codex-import.ts) · [`src/session/external-import.ts`](MiMo-Code/packages/cli/src/session/external-import.ts) · [`test/session/codex-import.test.ts`](MiMo-Code/packages/cli/test/session/codex-import.test.ts)

## 四、多智能体、消息与并行协作

### 19. [MiMo Code 里的 Agent、Actor、Team 和 Task 有什么区别？](interview/19-agent-actor-team-task.md)

分别查角色配置、Actor 实例、团队关系和任务登记，再追工具注册。追问：一个「调用子 Agent」在代码里怎样落到具体实例和会话？

源码入口 · [`src/agent/agent.ts`](MiMo-Code/packages/cli/src/agent/agent.ts) · [`src/actor/schema.ts`](MiMo-Code/packages/cli/src/actor/schema.ts) · [`src/team/index.ts`](MiMo-Code/packages/cli/src/team/index.ts) · [`src/task/registry.ts`](MiMo-Code/packages/cli/src/task/registry.ts) · [`src/tool/registry.ts`](MiMo-Code/packages/cli/src/tool/registry.ts)

### 20. [创建一个子 Agent，到底继承父会话的多少东西？](interview/20-subagent-context-and-permissions.md)

从 ActorTool 到 spawn，检查 none/state/full、角色选择、工具白名单和权限继承。追问：复用上下文能省掉重复探索，也会带来哪些边界问题？

源码入口 · [`src/tool/actor.ts`](MiMo-Code/packages/cli/src/tool/actor.ts) · [`src/actor/spawn.ts`](MiMo-Code/packages/cli/src/actor/spawn.ts) · [`src/actor/schema.ts`](MiMo-Code/packages/cli/src/actor/schema.ts) · [`test/session/context-inheritance.test.ts`](MiMo-Code/packages/cli/test/session/context-inheritance.test.ts) · [`test/permission/inherit.test.ts`](MiMo-Code/packages/cli/test/permission/inherit.test.ts)

### 21. [父 Agent 什么时候等结果，什么时候可以自己继续？](interview/21-actor-wait-and-notification.md)

跟踪 Actor 等待、结果回报、超时和取消传播。追问：子 Agent 已经完成但父 Agent 错过通知，会不会一直等？

源码入口 · [`src/actor/waiter.ts`](MiMo-Code/packages/cli/src/actor/waiter.ts) · [`src/actor/notification.ts`](MiMo-Code/packages/cli/src/actor/notification.ts) · [`src/actor/return-header.ts`](MiMo-Code/packages/cli/src/actor/return-header.ts) · [`test/actor/cancel-cascade.test.ts`](MiMo-Code/packages/cli/test/actor/cancel-cascade.test.ts) · [`test/actor/no-completion-listener.test.ts`](MiMo-Code/packages/cli/test/actor/no-completion-listener.test.ts)

### 22. [用户追加指令与子 Agent 汇报同时到达，怎么办？](interview/22-inbox-claims-and-steering.md)

走读 Inbox 的接收、领取、结算和唤醒，区分消息入队与模型实际看到消息。追问：领取后进程退出，重启如何避免重复消费或漏掉指令？

源码入口 · [`src/inbox/controller.ts`](MiMo-Code/packages/cli/src/inbox/controller.ts) · [`src/inbox/inbox.ts`](MiMo-Code/packages/cli/src/inbox/inbox.ts) · [`src/inbox/sync.ts`](MiMo-Code/packages/cli/src/inbox/sync.ts) · [`test/inbox/queue-steer-integration.test.ts`](MiMo-Code/packages/cli/test/inbox/queue-steer-integration.test.ts)

### 23. [两个 Agent 同时改一个文件，开 worktree 就够了吗？](interview/23-worktree-isolation-and-integration.md)

对比共享目录与独立 worktree，从工作目录选择、写入冲突提示到测试确认。追问：两个分支各自测试通过，合并后仍失败，如何定位责任和验证最终结果？

源码入口 · [`src/worktree/index.ts`](MiMo-Code/packages/cli/src/worktree/index.ts) · [`src/workflow/workspace.ts`](MiMo-Code/packages/cli/src/workflow/workspace.ts) · [`src/tool/merge-conflict-notice.ts`](MiMo-Code/packages/cli/src/tool/merge-conflict-notice.ts) · [`test/workflow/runtime-worktree.test.ts`](MiMo-Code/packages/cli/test/workflow/runtime-worktree.test.ts)

### 24. [一个 Agent、多个子 Agent、Team，怎么选？](interview/24-single-agent-vs-team.md)

以「跨模块修复并补测试」为例，对照 MiMo 的派发与回报、Claude Code 的 Subagents/Agent Teams，以及 Codex 公开实现。追问：如何用完成率、耗时、token 和冲突次数证明并行划算？

源码入口 · [`src/actor/spawn.ts`](MiMo-Code/packages/cli/src/actor/spawn.ts) · [`src/actor/group.ts`](MiMo-Code/packages/cli/src/actor/group.ts) · [`src/team/index.ts`](MiMo-Code/packages/cli/src/team/index.ts) · [`test/actor/spawn-no-deadlock.test.ts`](MiMo-Code/packages/cli/test/actor/spawn-no-deadlock.test.ts)

## 五、工具、扩展和权限

### 25. [模型给出 JSON 后，谁把它变成真正的工具调用？](interview/25-tool-call-validation-and-execution.md)

沿工具注册、参数校验、每轮工具解析和结果落盘检查执行契约。追问：参数非法时该报给模型什么，运行时怎样避免进入同一种失败循环？

源码入口 · [`src/tool/registry.ts`](MiMo-Code/packages/cli/src/tool/registry.ts) · [`src/tool/tool.ts`](MiMo-Code/packages/cli/src/tool/tool.ts) · [`src/tool/invalid.ts`](MiMo-Code/packages/cli/src/tool/invalid.ts) · [`src/session/prompt.ts`](MiMo-Code/packages/cli/src/session/prompt.ts) · [`test/session/invalid-tool-cascade.test.ts`](MiMo-Code/packages/cli/test/session/invalid-tool-cascade.test.ts)

### 26. [Coding Agent 为什么常用 grep、局部 read、精确 edit？](interview/26-grep-read-edit.md)

以定位一个函数并只改一处为例，比较搜索、分段读取、LSP 诊断和编辑的输入输出。追问：出现两个相同代码片段或文件被并发修改，工具如何反馈？

源码入口 · [`src/tool/grep.ts`](MiMo-Code/packages/cli/src/tool/grep.ts) · [`src/tool/read.ts`](MiMo-Code/packages/cli/src/tool/read.ts) · [`src/tool/edit.ts`](MiMo-Code/packages/cli/src/tool/edit.ts) · [`src/lsp/diagnostic.ts`](MiMo-Code/packages/cli/src/lsp/diagnostic.ts) · [`test/tool/edit.test.ts`](MiMo-Code/packages/cli/test/tool/edit.test.ts)

### 27. [MCP 服务器很多，工具描述要每轮都发给模型吗？](interview/27-mcp-deferred-tool-discovery.md)

追踪 MCP 工具发现、按需搜索和可用工具集合更新。追问：首轮仍在连接、工具后来出现或 MCP 断开，各自怎样影响本轮请求？

源码入口 · [`src/mcp/index.ts`](MiMo-Code/packages/cli/src/mcp/index.ts) · [`src/mcp/managed-client.ts`](MiMo-Code/packages/cli/src/mcp/managed-client.ts) · [`src/tool/mcp-tool-search.ts`](MiMo-Code/packages/cli/src/tool/mcp-tool-search.ts) · [`test/mcp/first-turn-wait.test.ts`](MiMo-Code/packages/cli/test/mcp/first-turn-wait.test.ts)

### 28. [Skills、MCP、Plugin 分别该用在什么地方？](interview/28-skills-mcp-and-plugins.md)

比较仓库操作规范、外部服务接入和应用级扩展三种场景，沿发现、加载与调用定位区别。追问：哪些内容进入 prompt，哪些行为在程序层执行？

源码入口 · [`src/skill/discovery.ts`](MiMo-Code/packages/cli/src/skill/discovery.ts) · [`src/tool/skill.ts`](MiMo-Code/packages/cli/src/tool/skill.ts) · [`src/mcp/index.ts`](MiMo-Code/packages/cli/src/mcp/index.ts) · [`src/plugin/index.ts`](MiMo-Code/packages/cli/src/plugin/index.ts)

### 29. [权限审批、工具门控、沙箱解决的是同一个问题吗？](interview/29-approval-gate-and-sandbox.md)

追踪权限判定、交互批准和工作流隔离入口，同时对照 Codex 的公开实现。追问：无交互模式或子 Agent 权限传递时，如何验证执行范围？

源码入口 · [`src/permission/evaluate.ts`](MiMo-Code/packages/cli/src/permission/evaluate.ts) · [`src/permission/index.ts`](MiMo-Code/packages/cli/src/permission/index.ts) · [`src/tool/gate.ts`](MiMo-Code/packages/cli/src/tool/gate.ts) · [`src/workflow/sandbox.ts`](MiMo-Code/packages/cli/src/workflow/sandbox.ts) · [`test/workflow/manifest-permission.test.ts`](MiMo-Code/packages/cli/test/workflow/manifest-permission.test.ts)

### 30. [模型读到仓库文件里的指令，运行时靠什么限制副作用？](interview/30-repository-content-and-tool-boundaries.md)

从文件读取、工具权限、工作区信任和外部目录入口分析防护边界。追问：用户只授权读仓库时，如何用测试验证超范围写入或访问会被拦截？

源码入口 · [`src/tool/read.ts`](MiMo-Code/packages/cli/src/tool/read.ts) · [`src/project/workspace-trust.ts`](MiMo-Code/packages/cli/src/project/workspace-trust.ts) · [`src/tool/external-directory.ts`](MiMo-Code/packages/cli/src/tool/external-directory.ts) · [`src/permission/evaluate.ts`](MiMo-Code/packages/cli/src/permission/evaluate.ts)

## 六、模型适配、工作流和服务端

### 31. [支持多个 Provider，为什么改个 base URL 远远不够？](interview/31-provider-adapter-and-wire-compatibility.md)

比对能力声明、工具 schema、消息转换和请求发送，读一个协议兼容测试。追问：工具 ID、空内容、严格 schema 的差异在哪一层收口？

源码入口 · [`src/provider/provider.ts`](MiMo-Code/packages/cli/src/provider/provider.ts) · [`src/provider/capability-registry.ts`](MiMo-Code/packages/cli/src/provider/capability-registry.ts) · [`src/provider/transform.ts`](MiMo-Code/packages/cli/src/provider/transform.ts) · [`src/provider/host-transport.ts`](MiMo-Code/packages/cli/src/provider/host-transport.ts) · [`test/provider/strict-schema-wire.test.ts`](MiMo-Code/packages/cli/test/provider/strict-schema-wire.test.ts)

### 32. [子任务该换小模型吗？](interview/32-workflow-model-routing.md)

读模型目录、家族能力和 Workflow 模型路由。追问：摘要、代码编辑、验证分别怎么选模型，怎样用同一任务集衡量质量和成本？

源码入口 · [`src/provider/models-catalog.ts`](MiMo-Code/packages/cli/src/provider/models-catalog.ts) · [`src/provider/xiaomi-family.ts`](MiMo-Code/packages/cli/src/provider/xiaomi-family.ts) · [`src/workflow/runtime.ts`](MiMo-Code/packages/cli/src/workflow/runtime.ts) · [`test/workflow/model-routing.test.ts`](MiMo-Code/packages/cli/test/workflow/model-routing.test.ts)

### 33. [有 Agent Loop 了，为什么还要 Dynamic Workflow？](interview/33-dynamic-workflow-replay-and-retry.md)

走读工作流解析、脚本运行、状态保存和重试，用有前置依赖的任务比较固定编排与模型自主判断。追问：中间节点失败，重跑节点还是重跑整个流程？

源码入口 · [`src/workflow/resolve.ts`](MiMo-Code/packages/cli/src/workflow/resolve.ts) · [`src/workflow/runtime.ts`](MiMo-Code/packages/cli/src/workflow/runtime.ts) · [`src/workflow/persistence.ts`](MiMo-Code/packages/cli/src/workflow/persistence.ts) · [`test/workflow/retry.test.ts`](MiMo-Code/packages/cli/test/workflow/retry.test.ts)

### 34. [Goal 怎么判断「任务达成」，如何避免为了目标无限跑？](interview/34-goal-stop-condition.md)

读取目标状态、评估结果与会话循环衔接，区分模型判断与可验证结果。追问：测试通过但需求漏掉一项，系统应该依赖哪些证据？

源码入口 · [`src/session/goal.ts`](MiMo-Code/packages/cli/src/session/goal.ts) · [`src/session/prompt.ts`](MiMo-Code/packages/cli/src/session/prompt.ts) · [`test/session/goal.test.ts`](MiMo-Code/packages/cli/test/session/goal.test.ts)

### 35. [TUI 断开后，任务状态与事件如何继续处理？](interview/35-tui-reconnect-and-state-recovery.md)

从会话 API、事件总线和持久化投影寻找事实来源，区分实时增量与重新查询。追问：客户端漏掉事件后，怎样恢复可见状态？

源码入口 · [`src/server/routes/instance/session.ts`](MiMo-Code/packages/cli/src/server/routes/instance/session.ts) · [`src/server/event.ts`](MiMo-Code/packages/cli/src/server/event.ts) · [`src/bus/index.ts`](MiMo-Code/packages/cli/src/bus/index.ts) · [`src/sync/index.ts`](MiMo-Code/packages/cli/src/sync/index.ts)

### 36. [为什么服务端同一份代码，还要考虑实例与 Effect 的生命周期？](interview/36-instance-and-effect-lifecycle.md)

从项目实例、服务 Layer 和进程适配讲资源归属与清理。追问：同时打开两个项目，怎样验证状态隔离和进程及时释放？

源码入口 · [`src/project/instance.ts`](MiMo-Code/packages/cli/src/project/instance.ts) · [`src/effect/instance-state.ts`](MiMo-Code/packages/cli/src/effect/instance-state.ts) · [`src/effect/app-runtime.ts`](MiMo-Code/packages/cli/src/effect/app-runtime.ts) · [`src/server/adapter.ts`](MiMo-Code/packages/cli/src/server/adapter.ts)

## 七、校招综合题与项目深挖

### 37. [怎么证明一次改动让 Agent 更能完成任务？](interview/37-agent-evaluation-and-regressions.md)

以修复回归为例，从现有测试选断言，再设计任务级评测与基线，记录成功率、修改范围、轮数和成本。追问：如何区分模型变强和运行时改动带来的收益？

源码入口 · [`test/session/processor-effect.test.ts`](MiMo-Code/packages/cli/test/session/processor-effect.test.ts) · [`test/workflow/verify-wow.test.ts`](MiMo-Code/packages/cli/test/workflow/verify-wow.test.ts) · [`src/session/trajectory.ts`](MiMo-Code/packages/cli/src/session/trajectory.ts)

### 38. [同一个任务突然慢了三倍，怎么分段排查？](interview/38-agent-latency-breakdown.md)

从流式请求、工具输出、重试与指标入口找可观察信号，设计区分模型、工具、压缩和排队耗时的实验。追问：延迟涨了但缓存命中率没变，下一步查什么？

源码入口 · [`src/session/llm.ts`](MiMo-Code/packages/cli/src/session/llm.ts) · [`src/session/processor.ts`](MiMo-Code/packages/cli/src/session/processor.ts) · [`src/session/retry.ts`](MiMo-Code/packages/cli/src/session/retry.ts) · [`src/metrics/subscriber.ts`](MiMo-Code/packages/cli/src/metrics/subscriber.ts)

### 39. [系统设计题：怎么为大型单体仓库做一个迁移 Agent？](interview/39-monorepo-migration-agent-design.md)

把检索、分批执行、并行工作区、验证、恢复与人工确认落到同一道场景题。追问：一百个模块之间有依赖，怎样缩小失败重跑的范围？

源码入口 · [`src/workflow/runtime.ts`](MiMo-Code/packages/cli/src/workflow/runtime.ts) · [`src/worktree/index.ts`](MiMo-Code/packages/cli/src/worktree/index.ts) · [`src/session/checkpoint.ts`](MiMo-Code/packages/cli/src/session/checkpoint.ts) · [`src/permission/index.ts`](MiMo-Code/packages/cli/src/permission/index.ts)

### 40. [系统设计题：怎么在一个会话里保持低延迟，又能响应用户插话？](interview/40-session-steering-and-latency.md)

用用户新指令与后台 Actor 汇报相撞的场景推演队列、调度与回填，再提出并发与性能测试。追问：哪些消息应抢占，哪些可以等当前工具结束？

源码入口 · [`src/inbox/controller.ts`](MiMo-Code/packages/cli/src/inbox/controller.ts) · [`src/inbox/scheduler.ts`](MiMo-Code/packages/cli/src/inbox/scheduler.ts) · [`src/actor/waiter.ts`](MiMo-Code/packages/cli/src/actor/waiter.ts) · [`src/session/run-state.ts`](MiMo-Code/packages/cli/src/session/run-state.ts)

### 41. [同一个修 Bug 任务，MiMo Code、Claude Code、Codex 怎么对比？](interview/41-mimo-claude-codex-source-comparison.md)

用同一仓库、任务和验收条件，逐项比较循环结束、前缀缓存、溢出恢复、并行隔离和权限。追问：如何控制模型和环境差异，避免拿某一次体验当成架构结论？

源码入口 · [`src/session/prompt.ts`](MiMo-Code/packages/cli/src/session/prompt.ts) · [`src/session/compaction.ts`](MiMo-Code/packages/cli/src/session/compaction.ts) · [`src/session/prefix-snapshot.ts`](MiMo-Code/packages/cli/src/session/prefix-snapshot.ts) · [`src/actor/spawn.ts`](MiMo-Code/packages/cli/src/actor/spawn.ts) · [`src/permission/index.ts`](MiMo-Code/packages/cli/src/permission/index.ts)

### 42. [简历上写「读过 MiMo Code 源码」，面试官往下问该怎么答？](interview/42-source-reading-interview-deep-dive.md)

用一条可验证主张做项目陈述，例如用失败用例讲清压缩或 Actor 取消。追问：指出自己确认过的代码、亲手复现的行为、建议的改造和衡量标准。

源码入口 · [`test/session/compaction-projection.test.ts`](MiMo-Code/packages/cli/test/session/compaction-projection.test.ts) · [`test/session/checkpoint-watermark-transactional.test.ts`](MiMo-Code/packages/cli/test/session/checkpoint-watermark-transactional.test.ts) · [`test/actor/cancel-cascade.test.ts`](MiMo-Code/packages/cli/test/actor/cancel-cascade.test.ts)

## 参考资料

### 面试主问与追问的写法

- 从上下文窗口追问到摘要丢信息、RAG 与会话压缩的分工、如何设计保留策略。 [llm-master · Claude Code 上下文窗口面试题](https://github.com/youngyangyang04/llm-master/blob/main/docs/interview/llm/claude_code_context_window_interview.md)
- 参考按功能拆架构、围绕同一模块组织面试题的方式。 [TsekaLuk · Claude Code 分析笔记](https://github.com/TsekaLuk/claude-code-notes)
- 参考把机制题延伸成故障定位、系统设计与实战题的组织方式。 [Starduet · Agentic Coding 面试题库](https://github.com/Starduet/agentic-coding-interview)
- 参考候选人先用具体任务口述，再回答一层机制追问的方式。 [码力全开 · Claude Code 面试追问与项目回答](https://javaup.chat/ai-programming/claude-code/interview-playbook/)

### 跨产品实现的证据

- **MiMo Code** 以本地实现和测试为依据。设计动机可从项目文档查起，再回到代码核对落地行为。 [仓库目录](MiMo-Code/) · [设计文档](MiMo-Code/docs/compose/spec/)
- **Claude Code** 以 Anthropic 公开文档能确认的产品行为做对照。社区分析用于选题。 [运行机制](https://code.claude.com/docs/en/how-claude-code-works) · [Subagents](https://code.claude.com/docs/en/sub-agents) · [Agent Teams](https://code.claude.com/docs/en/agent-teams) · [项目规则与记忆](https://code.claude.com/docs/en/memory) · [Anthropic API Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)
- **Codex** 以 OpenAI 的公开仓库与工程文章为依据，写到内部机制时定位到具体版本与代码。 [Codex 源码](https://github.com/openai/codex) · [Agent Loop 工程文章](https://openai.com/index/unrolling-the-codex-agent-loop/) · [Harness Engineering](https://openai.com/index/harness-engineering/)
