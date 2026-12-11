# 10. Checkpoint 怎么做，怎么回滚？MiMo Code 与 Codex 对比

[MiMo 记忆](04-mimo-code-memory.md) · [MiMo 上下文压缩](06-mimo-code-context-compaction.md) · [Codex 上下文压缩](07-codex-context-compaction.md)

本文对照本仓库的 MiMo Code CLI 和 Codex 2026-12-02 的公开提交。面试里听到「回到 checkpoint」，先确认要恢复的是**模型上下文、对话历史，还是磁盘上的代码**。同一条命令可能同时影响两层，恢复条件也各不相同。 [Codex 固定提交](https://github.com/openai/codex/commit/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41)

## 90 秒面试口述

MiMo Code 的 Checkpoint Writer 在会话达到 token 阈值时后台运行，把续跑需要的任务状态写入 `checkpoint.md`，成功后才更新覆盖到哪条消息的水位。通过 `/rebuild` 或自动重建，运行时把 checkpoint、相关记忆和水位后的进展组合为较短的模型上下文，未回答的用户补充也会保留。这个过程继续的是当前任务。

要撤销一段工作，MiMo 用另一套 Snapshot 和 Revert。它用独立 Git 目录记录工作区文件树，把变化文件和变更前的 snapshot ID 存进会话。用户执行 `/undo` 时，运行时回退这段对话对应的文件变更，并标记回退位置。在提交新分支的输入前，还可以通过 `/redo` 调整回退点或恢复。

Codex 的上下文恢复点主要来自 compaction 和 rollout。撤回对话则走 `thread/revert`，给同一个线程创建引用保留前缀的新 rollout，再用 SQLite 条件更新切换当前指针。它的文件改动由 Git 或其他工作区版本管理单独恢复。

## MiMo Code：先写恢复点，再用水位拼接后续

1. **提前触发。** 主循环检查最近响应的 token，用量跨过 checkpoint 阈值时启动后台 writer。每个会话协调 writer 与待写请求。默认可 fork 父会话上下文，关闭 fork 后可从上一个水位处理新增范围。覆盖边界会对齐工具调用与结果。 [触发位置](../MiMo-Code/packages/cli/src/session/prompt.ts#L5606-L5620) · [writer 排队](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L738-L750) · [边界对齐](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L776-L806) · [fork 与增量](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L868-L887)
2. **写状态并发布水位。** `sessions/<sid>/checkpoint.md` 保存当前意图、下一步、任务树、正在操作的文件、待确认事项等。结束前有校验 hook，可要求修正部分问题。运行时在 writer 报成功后更新 SQLite 的 `last_checkpoint_message_id`，失败保留旧水位。Markdown 写入与 SQLite 更新跨两个存储，这个顺序本身给不出跨存储的崩溃原子性保证。 [路径与文件](../MiMo-Code/packages/cli/src/session/checkpoint-paths.ts#L11-L38) · [字段说明](../MiMo-Code/packages/cli/src/session/llm.ts#L87-L109) · [校验 hook](../MiMo-Code/packages/cli/src/plugin/checkpoint-splitover.ts#L20-L55) · [水位更新](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1080-L1105)
3. **重建模型窗口。** `/rebuild` 或窗口压力下的自动路径会尝试插入恢复边界。运行时读取 checkpoint、任务和记忆，把水位后的已处理进展并入重建内容，复制尾部尚未回答的用户文字和文件 Part，并记录 Inbox 尚未交付的输入。原历史可以回查，工作区保持当时的文件状态。writer 失败或关闭相关写入功能时，有摘要压缩回退。 [手动入口](../MiMo-Code/packages/cli/src/session/prompt.ts#L6788-L6835) · [重建读入项](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1396-L1420) · [水位后的输入](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1704-L1756) · [复制未回答内容](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1792-L1809) · [摘要压缩回退](../MiMo-Code/packages/cli/src/session/prompt.ts#L6468-L6515)

举例。Checkpoint 覆盖到 M20，M21–M25 已完成两处修改，M26 是用户刚补的验收要求。重建会合并 M20 的任务状态与其后的有效进展，并让 M26 进入下一段上下文。若用户想实际撤销 M21 修改的文件，应定位对话回退点并使用文件快照路径。

## MiMo Code：`/undo` 怎样回退文件？

1. **拍摄工作区快照。** 仓库是 Git 且启用快照时，Snapshot 用项目和 worktree 区分存储目录，通过独立 Git 索引和 `write-tree` 获取树 ID。模型步骤前后有快照记录，步骤完成后把变更前的树 ID 和变化文件集保存为 `patch` Part。这里的 Patch 可以理解为「从哪个树恢复哪些文件」。Git 忽略的文件和超限的新文件可能不在快照里。 [快照目录](../MiMo-Code/packages/cli/src/snapshot/index.ts#L78-L91) · [开启条件](../MiMo-Code/packages/cli/src/snapshot/index.ts#L180-L185) · [文件收集](../MiMo-Code/packages/cli/src/snapshot/index.ts#L233-L270) · [树和文件列表](../MiMo-Code/packages/cli/src/snapshot/index.ts#L293-L345) · [步骤 Patch](../MiMo-Code/packages/cli/src/session/processor.ts#L748-L783)
2. **找到回退目标并暂存回退前状态。** TUI 的 `/undo` 选择上一条用户消息并请求 `SessionRevert.revert`。服务要求会话空闲，从指定位置往后收集 Patch。第一次回退保存当前快照，反复移动回退位置时先恢复该基准，再按目标重新计算文件回退。随后在 Session 上记录 revert 标记。 [TUI 撤销](../MiMo-Code/packages/cli/src/cli/cmd/tui/routes/session/index.tsx#L709-L729) · [回退服务](../MiMo-Code/packages/cli/src/session/revert.ts#L41-L90)
3. **回退每个文件。** 同一个文件在范围内被多次修改时，取最早那条相关 Patch 对应的树，恢复该文件进入回退区间前的内容。树里没有的新增文件按该路径的实现移除。假设 M21 把 `export.ts` 从 A 改到 B，M24 又改到 C，撤回 M21–M24 时目标是 A。 [按文件选择快照与恢复](../MiMo-Code/packages/cli/src/snapshot/index.ts#L377-L409)
4. **重做或继续。** `/redo` 可把标记向后移动。到最后一步时 `unrevert` 从回退前的快照恢复并清掉标记。带着回退点开始新工作时，cleanup 会清理被撤回的消息或 Part，因此应在继续前决定是否重做。文件恢复覆盖的是快照纳入的范围，数据库修改、远端请求等外部副作用需分别处理。 [TUI 重做](../MiMo-Code/packages/cli/src/cli/cmd/tui/routes/session/index.tsx#L746-L771) · [unrevert 与 cleanup](../MiMo-Code/packages/cli/src/session/revert.ts#L93-L144)

## Codex：压缩检查点与线程回退

**上下文恢复。** Compaction 安装新窗口后，在 rollout 里写入 `RolloutItem::Compacted`，其中包括替换历史、窗口身份和恢复元数据。恢复线程时，从保留历史中可用的检查点重建模型窗口。远端压缩路径可带不透明的 compaction item。MiMo 在压力到来前可以后台写任务快照，Codex 这里保存的是压缩已经产出的替换上下文。 [持久化压缩结果](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/mod.rs#L5311-L5355) · [重放替换历史](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/rollout_reconstruction.rs#L564-L590) · [Codex 压缩原理](07-codex-context-compaction.md)

**对话撤回。** App Server 的 `thread/revert` 接收 `threadId` 和 `beforeTurnId`，从目标 turn 开始撤回，并保留它之前的历史。所读路径适用于已加载的持久化分页线程。服务先停止和排空旧运行时，再调用存储层。存储层锁定 writer，计算 `BeforeTurn` 上的历史前缀，新建并持久化引用这个前缀的 rollout。最后以「SQLite 当前仍指向原 rollout」作为切换条件。若指针已被并发更新，返回冲突，避免覆盖并发结果。服务随后用同一线程 ID 重新加载。这是历史前缀切换，旧 rollout 可留在存储中。官方文档另说明旧的 `thread/rollback` API 已移除。 [入口约束与关闭](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/app-server/src/request_processors/thread_processor.rs#L2315-L2399) · [保留前缀](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/thread-store/src/local/revert_thread.rs#L80-L115) · [条件切换](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/thread-store/src/local/revert_thread.rs#L124-L155) · [重新加载](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/app-server/src/request_processors/thread_processor.rs#L2468-L2514) · [App Server 官方文档](https://learn.chatgpt.com/docs/app-server#revert-thread-history)

**文件撤回。** `thread/revert` 的合同只改变会话历史。要还原代码，可在任务前后用 Git 提交保存检查点。对已提交且适合保留提交历史的变更，可用 `git revert` 创建反向提交。只恢复指定文件时，先用 `git status --short`、`git diff` 看待处理的改动，再按确认的基准和路径恢复。Git 无法从一个普通提交取回当时既未提交也未另行备份的本地内容。所读提交的 `ghost_snapshot` 配置为旧数据兼容字段，不能据此推导当前 CLI 有自动文件撤销。 [官方 Git checkpoint 指引](https://learn.chatgpt.com/docs/codex/cli) · [thread/revert 协议](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/app-server-protocol/src/protocol/v2/thread.rs#L1358-L1376) · [旧快照配置](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/config/mod.rs#L262-L278)

## 面试时怎么比较取舍？

| 目标 | MiMo Code | Codex |
| --- | --- | --- |
| 当前任务续跑 | 结构化 checkpoint 加成功水位，重建时合入后续进展 | 从 rollout 中的 compaction 替换历史恢复较小的窗口 |
| 撤回错误分支的对话 | Session 标记回退位置，继续执行时清理历史 | 给线程建立引用保留前缀的新 rollout，条件更新当前指针 |
| 撤回工作区文件 | `/undo` 同时尝试按 Patch 还原纳入快照的文件 | 另选 Git 提交、工作区或备份作为文件基准 |
| 失败或并发 | writer 成功后才推进水位。会话回退要求空闲 | 先排空旧 writer，持久化新 rollout，再条件切换指针 |

**为什么要分开？** 模型上下文是用于继续推理的视图，Git 树才保存当时的文件内容。重建上下文可以接着做，也可能需要回查原始证据。文件回退需要明确恢复范围，并确认是否覆盖了用户期间的改动。遇到外部副作用时，应用要有相应的补偿操作和验收条件。面试中可以用三组测试证明边界：writer 失败后水位不动、同一文件连续改两次后退到期望内容、线程历史回退后工作区文件仍保持原状态。 [MiMo 水位测试](../MiMo-Code/packages/cli/test/session/checkpoint-watermark-transactional.test.ts#L117-L168) · [MiMo 快照测试](../MiMo-Code/packages/cli/test/snapshot/snapshot.test.ts#L48-L85) · [Codex 回退存储测试](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/thread-store/src/local/revert_thread_tests.rs#L45-L105)
