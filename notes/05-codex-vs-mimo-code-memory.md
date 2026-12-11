# 05. Codex 和 MiMo Code 的记忆系统对比

[上一篇：MiMo Code 的三层记忆与面试追问](04-mimo-code-memory.md)

Codex 以 2026-12-02 的公开 Rust 提交为准，讨论本地 Codex 的 Memories 与线程上下文。MiMo Code 以本仓库的 CLI 源码为准。以下是静态源码走读，性能取舍是待验证的设计判断。 [Codex 固定提交](https://github.com/openai/codex/commit/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41) · [Codex 官方 Memories 文档](https://learn.chatgpt.com/docs/customization/memories)

## 90 秒口述答案

两者都保留对话轨迹、管理当前窗口，并用 Markdown 保存可跨会话复用的知识。MiMo Code 的特色是用 Checkpoint 把任务恢复和记忆串起来。当前任务变长时先写结构化恢复点，重建时把状态、未覆盖消息和有预算的项目记忆一起交给模型。平时用 `memory.search` 查 Markdown 的 SQLite FTS5 索引，用 `history` 找原始 Part，工作经验也可以经过 Auto Dream 整理。

Codex 的特色是跨线程写入流水线。Phase 1 从符合条件的历史 rollout 抽取每个线程的摘要，用状态库领取任务和做重试。Phase 2 把选中的结果同步到本地记忆工作区，用 Git diff 判断有无变化，再由专门的 Agent 合并。开启读取后，新会话会得到有预算的 `memory_summary.md`，再按指针找支持证据。Codex 当前线程的自动压缩是独立路径。

所以面试时我会先问重点是「这个任务马上怎么续跑」，还是「下个会话怎么记住有用经验」。MiMo 的 Checkpoint 优先解释前者，Codex 的两阶段提炼优先解释后者。

## Codex 源码链路

### 1. 当前线程与原始证据

Codex 用 JSONL rollout 保存会话轨迹，可用于回放和检查。当前线程遇到 token 压力时，Agent loop 走自动 compaction，根据配置与模型能力选择压缩路径。这一层负责控制当前输入，下一层的记忆流水线从符合条件的历史线程提取可复用信息。 [Rollout 持久化](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/rollout/src/recorder.rs#L1-L16) · [自动压缩判断](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L797-L832) · [压缩实现选择](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L1918-L2026)

### 2. Phase 1 从历史线程并行抽取

在所读提交里，app-server 提交含输入的新 turn 后有启动调用点。后台入口会检查 Memories feature、会话是否为临时或子 Agent、状态库及速率额度。启动任务在后台依次执行两阶段。Phase 1 从状态库领取一定数量的历史线程，按来源、年龄、空闲时间与 `memory_mode` 筛选，为每个任务拿租约，再限并发读取 rollout 并让模型输出结构化摘要。成功结果带来源更新时间写回 DB，失败可延迟重试，没有值得提取的信息也可以正常结束。这样不会每次把所有历史重跑一遍，多个后台启动也可以协调谁做哪条。 [运行时调用点](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/app-server/src/request_processors/turn_processor.rs#L806-L837) · [门控与后台调度](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/start.rs#L20-L100) · [候选领取与并发](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase1.rs#L118-L188) · [结果写入](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase1.rs#L228-L251) · [失败退避](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase1.rs#L333-L350)

V1 抽取 `raw_memory` 和 `rollout_summary`，以及可选的 slug。V2 采用分层准备的 rollout 输入，结构化输出集中在 `rollout_summary` 和 slug。生成字段有脱敏步骤，V2 的单份摘要还按字节截断。 [V1 与 V2 输入](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase1.rs#L274-L295) · [两版输出及脱敏](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase1_output.rs#L17-L57)

### 3. Phase 2 串行合并记忆工作区

Phase 2 通过工作区锁和 DB 任务领取协调共享产物。它按保留窗口、使用次数和近度选择有界的 Phase 1 输出，将选中摘要同步到 `rollout_summaries/`。V1 还生成 `raw_memories.md`，合并 Agent 维护可查的 `MEMORY.md` 和简短的 `memory_summary.md`。V2 的合并围绕 `memory_summary.md` 与可直达的 rollout 摘要指针。同步后对照上次成功的 Git 基线，无变更且产物校验通过可以跳过模型调用。有变更则让合并 Agent 处理 diff，成功后更新基线和完成水位。两阶段分开的收益在于，每个线程的抽取可并行，写同一套记忆文件的合并可串行。 [锁和领取](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase2.rs#L50-L106) · [输入筛选](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/state/src/runtime/memories.rs#L444-L491) · [同步、差分与跳过](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase2.rs#L108-L224) · [完成处理](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/phase2.rs#L407-L495) · [V1 合并模板](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/templates/memories/consolidation.md#L19-L33) · [V2 合并模板](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/templates/memories/consolidation_v2.md#L13-L51)

### 4. 回灌摘要，必要时沿指针读取

启用 Memories 并允许读取时，线程上下文贡献器读取 `memory_summary.md`，构造 developer 上下文片段。摘要渲染器使用 2,500 token 截断策略。V1 提示用摘要里的关键词查 `MEMORY.md`，再按需看 rollout 摘要或原始证据。V2 提示优先用摘要中的文件指针，只在缺路径或需要更多证据时搜索。专用工具还要额外启用 `memories.dedicated_tools`。其中本地 search 后端遍历指定路径下的文件，按文本子串定位，按路径和行号排序分页。MiMo 的专用记忆搜索以 FTS5 相关度为主，因此两者都能查关键词，结果次序与查询成本不同。 [注入门控与工具条件](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/src/extension.rs#L46-L103) · [工具注册条件](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/src/extension.rs#L138-L159) · [摘要预算](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/src/lib.rs#L12-L20) · [截断入口](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/src/prompts.rs#L31-L63) · [V1 读取提示](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/templates/memories/read_path.md#L19-L41) · [V2 读取提示](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/templates/memories/read_path_v2.md#L1-L20) · [本地搜索与分页](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/src/local/search.rs#L17-L88) · [子串匹配](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/src/local/search.rs#L259-L295)

## 逐项对比

| 维度 | MiMo Code | Codex |
| --- | --- | --- |
| 当前任务续跑 | 预先生成会话 checkpoint，结合任务状态与边界后的消息重建，部分情况回退摘要压缩 | 线程 rollout 加运行时 compaction，长期 Memories 流水线独立运行 |
| 跨会话写入 | 文件工具、Checkpoint Writer、可选 Auto Dream，按会话与项目等作用域沉淀 | eligible rollout → Phase 1 DB 记录 → Phase 2 文件合并 |
| 写入时机 | Checkpoint 主要看当前会话 token 阈值，Dream 按配置机会式触发 | 后台挑空闲历史线程，受任务领取、批量大小、限流等约束 |
| 模型自动获得什么 | 常规提示介绍路径与回查方式，Checkpoint 重建按预算带入记忆内容 | 启用读取后，线程上下文注入预算内的已整理摘要，再按指针查详情 |
| 查找历史 | 记忆搜索走 FTS5/BM25，保真回查走独立的 `history` 工具 | 摘要指针导航，条件开启的本地 memory search 走文件文本匹配，rollout 提供原始轨迹 |
| 治理 | 路径与角色写入约束，`memory.disable_write: true` 会停止对应写入与自动整理，已有文件仍可显式查 | `features.memories` 默认关闭，启用后可分别控制新线程是否贡献记忆和是否注入已有记忆。可配置排除使用外部上下文的线程 |

MiMo 的出处见 [记忆路径和使用说明](../MiMo-Code/packages/cli/src/session/llm.ts#L81-L113) · [重建](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1514-L1558) · [搜索](../MiMo-Code/packages/cli/src/memory/service.ts#L54-L140) · [写入配置](../MiMo-Code/packages/cli/src/config/config.ts#L322-L336)。Codex 的出处见 [Memories 开关](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/features/src/lib.rs#L1595-L1600) · [读写配置](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/config/src/types.rs#L336-L365) · [外部上下文门控](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/stream_events_utils.rs#L166-L192)。

### 两版 Codex memory 路径怎么解释？

V1 在 `$CODEX_HOME/memories/`，V2 在 `$CODEX_HOME/memories_v2/`。默认关闭 Memories 与「开启后选哪个版本」是两个判断。在该提交的 CLI 配置逻辑中，开启 feature、未显式选择版本、没有旧 V1 目录且未显式关闭 dual-write 时，新配置可选 V2。若选择 V1 且启用 dual-write，启动时会分别跑 V1、V2 流水线，读取仍使用线程选定的版本。 [版本选择](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/config/mod.rs#L3912-L3926) · [双写](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/src/start.rs#L47-L68) · [线程读取版本](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/src/extension.rs#L121-L135) · [官方迁移说明](https://learn.chatgpt.com/docs/customization/memories#local-memory-storage)

## 面试追问

- **两者都能检索，为什么还要写摘要？** 索引回答哪些已存文本匹配，摘要回答当前任务可能从哪里继续查，写入治理决定哪些结论值得留下。已知路径时直接读取能省掉全库搜索。要找特定错误码、命令或用户原话时，我会用词法搜索定位，再回到源记录。 [字节记忆存储与加载问法](https://mj.mianlingai.com/interview/bytedance-agent-development-first-round-2925904/)
- **同一条过时偏好怎么纠正？** 先把本轮用户要求与项目现状用于当前任务，再回写正确作用域。MiMo 要更新对应 Markdown，后续刷新索引。Codex V2 的提示把显式记住、忘记和更正写为 ad hoc note，由合并处理。应以更新后新会话的实际行为验证旧结论是否仍会被采纳。 [MiMo 索引对账](../MiMo-Code/packages/cli/src/memory/reconcile.ts#L98-L126) · [Codex V2 更正入口](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/memories/templates/memories/read_path_v2.md#L12-L20) · [Codex V2 合并规则](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/memories/write/templates/memories/consolidation_v2.md#L40-L52)
- **数据扩大十倍，先优化谁？** MiMo 分别测搜索前的文件对账耗时和 FTS 查询耗时，必要时把索引更新移到变更事件或后台增量任务。Codex 分别测候选提取积压、合并输入量和本地搜索目录扫描成本。规模化时先按项目缩小读取范围，跟踪记忆从产生到可用的延迟，再用相关性评测决定要不要加混合检索。向量索引属于面试方案，两条已核对的本地检索链路分别是 FTS5/BM25 和文件文本匹配。
