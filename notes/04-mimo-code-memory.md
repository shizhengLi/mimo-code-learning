# 04. MiMo Code 的三层记忆与面试追问

同一个编码 Agent 要解决三道题。下一轮如何接着当前工具结果做事？上下文塞不下时，怎么继续没做完的任务？下周开一个新会话，怎么找回仍然有效的项目约定？

## 90 秒口述答案

我会按生命周期讲三层。**工作记忆**是本次请求里的近期消息、工具结果和当前约束，MiMo 从持久化的 Message/Part 历史投影出模型上下文。**会话记忆**保存当前任务的恢复状态。MiMo 在 token 跨过阈值时启动后台 Checkpoint Writer，把任务、下一步、关键约束等写入 `checkpoint.md`。主 Agent 遇到上下文压力时，优先用 checkpoint、任务状态和边界后的消息重建，必要时回退到摘要压缩。**长期记忆**用项目和全局范围的 Markdown 保存可跨会话复用的知识，部分信息由 writer 和可选的 Auto Dream 整理沉淀。

读取有两条路。Checkpoint 重建会按预算带入相关记忆，平时也可以用 `memory.search` 按项目、会话等范围查 Markdown。它用 SQLite FTS5 和 BM25，没有向量召回。若要找用户原话或完整参数，就查 `history`，定位后按 Part ID 读取当时保存的数据。分三层的原因是，**当前推理需要新鲜上下文，任务恢复需要紧凑状态，跨会话复用需要经过筛选的长期知识**。它们的生命周期、保真要求和读取预算各不相同。

## 三层分别存什么？

这三层是按生命周期做的面试归纳。MiMo 的磁盘目录另按 `sessions`、`projects`、`global` 划分作用域，原始历史也单独保存。 [磁盘路径](../MiMo-Code/packages/cli/src/session/checkpoint-paths.ts#L11-L38) · [模型上下文投影](../MiMo-Code/packages/cli/src/session/message-v2.ts#L772-L829) · [历史详情读取](../MiMo-Code/packages/cli/src/history/service.ts#L329-L344)

| 层次 | 保存的信息 | 什么时候用 | 为什么单独保存 |
| --- | --- | --- | --- |
| 工作记忆 | 本次请求可见的消息、近期工具输入输出、当前指令 | Agent 每一步推理 | 新鲜信息对下一步判断最重要，模型窗口和输入成本决定了可带的量 |
| 会话记忆 | `checkpoint.md`、`notes.md`、任务状态、按任务组织的进展 | 会话内续跑、重建上下文、任务交接 | 长任务需要记住下一步、未完成项和限制，靠回放全文的成本会持续增长 |
| 长期记忆 | 项目 `MEMORY.md` 中的约定、验证结果与架构决定，全局 `MEMORY.md` 中的跨项目偏好 | 新会话遇到相关任务，或重建时注入 | 经验可以复用，但需要有作用域、有效期和出处 |

举个例子。用户说「这次用 npm 跑一遍旧分支的兼容性测试」，工具输出属于工作记忆，做到哪一步、接下来跑哪个用例写入会话状态。仓库通过当前 CI 配置验证的「默认用 Bun」可以进入项目记忆。下次打开新会话时可复用项目默认值，本次的 npm 指令随任务结束。

## 写入和恢复怎么走？

1. **记录证据。** 模型调用吃的是运行时选择后的消息视图，旧消息可以通过历史工具按项目、会话、工具名和时间定位。后台 writer 根据 Part 事件维护 FTS 预览。先 `history.search` 找锚点，再用 `around` 补时间线，最后 `get(part_id)` 拿持久化详情。若工具执行时只存了截断预览，还要去工具产出的全文文件找证据。 [Part 写索引](../MiMo-Code/packages/cli/src/history/writer.ts#L21-L88) · [搜索与邻近消息](../MiMo-Code/packages/cli/src/history/service.ts#L87-L146) · [按 Part 取详情](../MiMo-Code/packages/cli/src/history/service.ts#L329-L344)
2. **提前写恢复点。** Agent loop 用最近完成响应的 token 字段判断是否跨过 checkpoint 阈值。阈值触发后台 writer，真正的上下文压力由另一个判断处理。writer 默认 fork 父上下文以争取前缀缓存复用，`checkpoint.fork: false` 时按上次成功水位后的增量处理。会话内会协调并发 writer，只有 writer 成功才推进 `last_checkpoint_message_id`，失败覆盖的消息范围仍可交给下一次 writer。 [阈值与重建入口](../MiMo-Code/packages/cli/src/session/prompt.ts#L5606-L5654) · [并发与排队](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L738-L750) · [fork 和增量](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L868-L887) · [成功水位](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1080-L1104)
3. **用状态重建。** 恢复时读 checkpoint、项目和全局记忆、会话笔记，加上数据库中的任务和活动 Actor 状态。各块有独立预算，近期用户原话也有上限。运行时写入带覆盖边界的消息，后续模型调用从重建视图和未覆盖的消息继续。主 Agent 的 writer 失败或 checkpoint／记忆写入被关闭时，有摘要压缩回退。 [重建的数据来源与预算](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1396-L1428) · [记忆注入](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1514-L1558) · [持久化边界](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L1734-L1775) · [压缩回退](../MiMo-Code/packages/cli/src/session/prompt.ts#L6468-L6515)
4. **把可复用知识提炼出来。** 常规文件工具通过记忆路径与角色写入门控。主 Agent 可写项目知识和会话笔记，checkpoint 有专门 writer。可选的 Auto Dream 在顶层会话第一步机会式检查，显式开启后按间隔触发，默认间隔 7 天，由独立的后台会话核对原始轨迹、整理重复和过时条目。Dream 的内容判断依赖模型和证据。设置 `memory.disable_write: true` 会停止记忆写入与自动整理，已有文件仍可显式搜索或读取。 [写入门控](../MiMo-Code/packages/cli/src/tool/external-directory.ts#L92-L140) · [角色路径规则](../MiMo-Code/packages/cli/src/tool/memory-path-guard.ts#L159-L244) · [Dream 调度](../MiMo-Code/packages/cli/src/session/auto-dream.ts#L8-L13) · [触发条件](../MiMo-Code/packages/cli/src/session/auto-dream.ts#L110-L120) · [后台执行](../MiMo-Code/packages/cli/src/session/prompt.ts#L5489-L5515) · [证据标准](../MiMo-Code/packages/cli/src/agent/prompt/dream.txt#L98-L144)

## 长期记忆检索用的是 RAG 吗？

**它有检索增强能力，检索器是 FTS5/BM25。** Markdown 文件是内容来源，SQLite 存原文与索引所用文本。默认搜索前扫描并对账，用文件大小和 mtime 判断变化，对改动文件重建索引，并清理已删除文件的索引。搜索按需过滤 `scope`、`scope_id`、`type`，query 片段转义成字面短语后用 OR 连接。中文连续汉字在索引中拆为单字 token，查询片段仍要求连续匹配。结果按 BM25 排序，第一名保留，其余默认需达到首名分数的 15%，工具返回路径与片段。这个分数描述文本匹配程度，时间、来源和事实可信度还要另行判断。 [对账源码](../MiMo-Code/packages/cli/src/memory/reconcile.ts#L47-L126) · [查询与排序](../MiMo-Code/packages/cli/src/memory/service.ts#L54-L140) · [中文分词](../MiMo-Code/packages/cli/src/memory/search-text.ts#L4-L47) · [查询表达式](../MiMo-Code/packages/cli/src/memory/fts-query.ts#L26-L41)

面试里可以举两个故障。「编码」搜不到只写了「字符集」的文件，属于词法召回缺口，可以换术语，语义漏召回足够多时再评估混合检索。命中了去年的配置，属于事实时效问题，要核对当前代码、文档或用户最新要求。向量相似度无法解决旧结论仍被当成事实的问题。

## 常见追问

- **上下文已经很长了，三层还有价值吗？** 大窗口能多带近期证据，但跨会话复用需要持久化和检索，任务恢复仍需要可验证的状态。全量回放会重复传输无关历史，也会让旧约束与当前指令同时出现。 [腾讯短期与长期记忆面经](https://www.nowcoder.com/discuss/911263491573415936) · [字节跳动长上下文与记忆问法](https://mj.mianlingai.com/interview/bytedance-agent-development-first-round-2925904/)
- **短期记忆如何变成长期记忆？** 先核对作用域和证据。把明确的用户长期要求或经当前代码、测试验证的持续事实提炼成短条目，带项目、日期、来源。单次任务指令留在会话里。冲突时按当前任务的明确要求与可核验的现状处理，对已过时的笔记补充替代关系。 [腾讯记忆晋升问法](https://www.nowcoder.com/discuss/878945851924627456) · [百度记忆冲突面经](https://mj.mianlingai.com/interview/baidu-ai-agent-developer-05-931706698258010112/)
- **如何验证有用？** 用同一批长任务做有无记忆的对照。窗口恢复测关键约束保留率、重复工具调用率和恢复 token。跨会话测 Recall@K、错误记忆采纳率、新会话任务成功率和额外延迟。再加三组故障用例：writer 失败后水位是否推进、磁盘删除后是否仍被索引召回、项目 A 的约定是否误入项目 B。 [现有中文召回测试](../MiMo-Code/packages/cli/test/memory/service.test.ts#L24-L65)

[下一篇：Codex 和 MiMo Code 的记忆系统对比](05-codex-vs-mimo-code-memory.md)
