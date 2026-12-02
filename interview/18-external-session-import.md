# 18. 导入 Claude Code 或 Codex 会话后，接着聊到底意味着什么？

[返回目录](../README.md) · [17. 历史检索与原始 Part](17-history-search-and-original-parts.md)

## 面试主问

一段外部会话最后停在「运行这条命令」。导入到 MiMo 后，这条指令会自动执行吗？用户在 MiMo 又聊了几轮，再同步外部历史，会覆盖新消息吗？

## 60–90 秒口述答案

Claude Code 和 Codex 的导入器各自解析 JSONL，再统一写成 MiMo 的 Session、Message 和 Part。Claude 用 `tool_use.id` 与 `tool_result.tool_use_id` 配对，Codex 用 `call_id` 配对函数调用及输出。入库还会给历史用户消息加已消费的 `settled` 回执，既可进入新请求的历史，也不会作为待执行输入重启。导入账本按来源和源键标识归属，记录 mtime 与自己写入的消息 ID。未变时跳过，重同步只替换导入器拥有的消息。本地继续时，由 MiMo 重新选择当前模型、工具与权限。之前已经发生的外部工具调用以记录的形式参与理解任务。

## 两种文件格式怎样落到同一模型

| 来源 | 识别的记录 | 工具结果如何对上 |
| --- | --- | --- |
| Claude Code | 用户与 Assistant 消息中包含 text、thinking、tool_use 等块 | 用户消息携带的 `tool_result` 通过 `tool_use_id` 找到已有 Tool Part。若 `is_error` 为真，落为 error |
| Codex | 会话元信息、消息、reasoning，以及函数和自定义工具事件 | 调用创建 pending Tool Part，输出按 `call_id` 回填为 completed。找不到对应调用的孤立输出跳过 |

Codex 导入器还会为先于 Assistant 文本出现的工具或推理创建承载消息。这里的结果来自 MiMo 读取这些记录的代码。它能说明哪些记录会迁移，也说明保真度由导入器支持的记录类型决定。 [Claude 结果配对](../MiMo-Code/packages/cli/src/session/claude-import.ts#L97-L115) · [Claude 工具记录](../MiMo-Code/packages/cli/src/session/claude-import.ts#L193-L228) · [Codex 承载消息](../MiMo-Code/packages/cli/src/session/codex-import.ts#L74-L110) · [Codex 调用与输出](../MiMo-Code/packages/cli/src/session/codex-import.ts#L210-L245)

## 导入与再次同步的边界

1. **先查导入账本。** 统一入口按来源分派，单个来源失败会记录到对应结果。两边都从 JSONL 文件名去掉后缀得到源键，Claude 导入器把这个值记为源会话 UUID。账本主键是 `(source, source_key)`，mtime 相同且未强制同步时跳过。 [来源分派](../MiMo-Code/packages/cli/src/session/external-import.ts#L95-L121) · [账本表](../MiMo-Code/packages/cli/src/session/external-import.sql.ts#L6-L18) · [Claude 源键](../MiMo-Code/packages/cli/src/session/claude-import.ts#L236-L257) · [Codex 源键](../MiMo-Code/packages/cli/src/session/codex-import.ts#L271-L297)
2. **账本决定重同步能改哪部分。** 导入器在事务中按原先登记的消息 ID 替换外部历史，而后重建索引与历史回执，并更新账本。以 Claude 为例，用户在 MiMo 改过的标题会保留，更新时间也不会倒退到外部记录的旧时间。缺少既有消息归属时会拒绝重同步。 [归属检查与替换](../MiMo-Code/packages/cli/src/session/codex-import.ts#L299-L356) · [Claude 事务写入](../MiMo-Code/packages/cli/src/session/claude-import.ts#L302-L370) · [Codex 索引与账本](../MiMo-Code/packages/cli/src/session/codex-import.ts#L390-L411)
3. **旧输入进历史，新输入才入执行。** `materializeHistory` 为导入的用户消息建立已消费回执，不分配 run ID，也不写成功结果。用户新发的 follow-up 走正常请求路径。旧会话中的工具结果只是可读证据，进程、执行租约、实时权限和工具连接由本地运行时建立。 [历史回执](../MiMo-Code/packages/cli/src/inbox/sync.ts#L183-L225) · [源码](../MiMo-Code/packages/cli/src/inbox/sync.ts#L205-L215)

```ts
type: "prompt",
content: null,
input_message_id: message.id,
state: "settled",
epoch: current.epoch?.epoch ?? 0,
run_id: null,
claim_frontier: null,
consumed: true,
outcome: null,
delivery_message_id: null,
error: null,
```

## 面试官追问

**如何确认重同步没有覆盖本地续聊？** 我会记录导入账本的 Session ID、导入消息 ID 集合和本地消息 ID。先重放相同文件，看统计是否跳过。再追加一条源记录并触发重同步，确认仍使用原 Session，源历史替换，本地消息和标题保留。mtime 是快速跳过条件，若原内容变化但时间没变，要用强制同步或另行验证。

**外部最后一条消息有未完成命令，用户说「继续」怎么算？** 先确认得到的是哪条外部历史，再用当前工具和工作区验证操作是否做过。重建一轮执行还要经过本地队列和权限。发现导入记录含有 pending 工具时，也不能仅凭这个状态断定外部副作用未发生。

## 怎样验证

Codex 解析用例覆盖函数调用、函数输出与自定义工具。另有导入集成测试断言导入后没有模型调用、没有 accepted 输入。用户显式发新消息后才产生一次模型调用，请求同时包含导入历史和新消息。 [Codex 解析测试](../MiMo-Code/packages/cli/test/session/codex-import.test.ts#L115-L163) · [导入后继续对话](../MiMo-Code/packages/cli/test/session/external-import-queue.test.ts#L137-L156)
