# 17. Agent 忘了昨天的排障过程，怎么找回一条关键命令？

[返回目录](../README.md) · [16. Auto Dream](16-auto-dream-memory-consolidation.md)

## 面试主问

昨天有一条命令跑出了关键错误。今天模型只记得「测试失败」，如何回到当时的命令、输入和工具输出？搜索结果里的文本能当原文引用吗？

## 60–90 秒口述答案

MiMo 的 `history` 把定位与取详情拆开。先用 `search` 按项目、会话、工具名或时间找命中的 Part，拿到 message ID、part ID 和片段。信息不足时，用 `around` 看锚点附近的消息摘要。找到目标后用 `get` 按 part ID 直接读保存的 Part，不依赖索引片段。搜索索引由后台 writer 根据 Part 事件维护，新路径对每个基础 Part 只写一条预览索引，仍兼容旧的分块 ID。详情会序列化工具参数、保存的输出和错误，再分页。能找回的是系统保存的版本，命令原始日志如果执行时已经截断，需要再去工具存储查全文。

## 三种操作怎样配合

| 操作 | 入口输入 | 输出与限制 |
| --- | --- | --- |
| `search` | 查询词，可加 `session_id`、`tool_name` 和时间范围 | 基于 FTS5 / BM25 给出命中片段和定位 ID，默认项目范围 |
| `around` | `message_id` 和前后条数 | 从同一 Session 找锚点前后消息，返回有字节预算的摘要，优先保住锚点 |
| `get` | `part_id`，需要时传 `offset` / `length` | 查 Part 表并分页输出。附件通过显式 locator 单独取 |

[工具参数和输出预算](../MiMo-Code/packages/cli/src/tool/history.ts#L10-L47) · [历史检索](../MiMo-Code/packages/cli/src/history/service.ts#L87-L146) · [邻近查询](../MiMo-Code/packages/cli/src/history/service.ts#L218-L246) · [锚点选择](../MiMo-Code/packages/cli/src/tool/history.ts#L50-L115)

**索引是怎么来的？** Writer 订阅 Part 更新和删除事件，后台队列逐条提取和更新。当前 `upsertHistoryBody` 会清理同一基础 Part 的旧索引行，并写入一条已经应用预览预算的索引。历史版本可能遗留 `part#2` 之类的分块 ID，搜索转换为基础 ID 后去重。查询先限制 SQL 行数，再去重，因此旧重复行占据窗口时，返回的不同 Part 可以少于请求上限。 [索引 writer](../MiMo-Code/packages/cli/src/history/writer.ts#L21-L88) · [单行索引写入](../MiMo-Code/packages/cli/src/history/chunk-write.ts#L26-L51) · [旧分块 ID](../MiMo-Code/packages/cli/src/history/chunk.ts#L1-L6) · [限量与去重](../MiMo-Code/packages/cli/src/history/service.ts#L121-L146)

**为什么先 search 再 get？** 假设记得命令输出包含 `export schema`，先把工具过滤为 `bash`，命中后用 Part ID 读参数和结果。这里的查询用 AND 组合词或短语，和第 15 篇记忆搜索的 OR 不同。额外填错一个词就可能没有命中。如果知道 Part ID，直接使用下方路径，无需等索引跟上。 [历史查询表达式](../MiMo-Code/packages/cli/src/history/fts-query.ts#L26-L57) · [源码](../MiMo-Code/packages/cli/src/history/service.ts#L329-L344)

```ts
const get = Effect.fn("History.get")(function* (input: Parameters<Interface["get"]>[0]) {
  const row = Database.use((db) =>
    db
      .select({ data: PartTable.data })
      .from(PartTable)
      .where(eq(PartTable.id, basePartId(input.part_id) as PartID))
      .get(),
  )
  if (!row) return undefined
  const result = detail(row.data)
  const slice = yield* Effect.try({
    try: () => page(result.text, input.offset, input.length),
    catch: (error) => (error instanceof Error ? error : new Error(String(error))),
  })
  return { ...result, ...slice }
})
```

## 面试官追问

**get 的结果是不是子进程的原始字节流？** `detail` 取数据库中的工具输入、输出和错误，整理成可分页文本。它还清理内联 data URL 并把媒体列为可寻址项。若只保存了 Bash 预览，历史系统没有整份 stdout 可还原。此时检查保存的工具输出路径，从原文件按范围查。 [详情与附件转换](../MiMo-Code/packages/cli/src/history/media.ts#L112-L150) · [Bash 全文路径](../MiMo-Code/packages/cli/src/tool/bash.ts#L875-L896)

**为什么不直接把相邻十轮都送给模型？** 排查时可以先找一条能确定因果的记录。例如找到失败命令后，只需取它的参数、错误附近几行和前一轮关键改动。模型提出新的假设时再扩大范围，这样能观察每一次检索给判断增加了什么证据。

## 怎样验证

已有测试在没有索引的情况下直接读取保存的 Part，覆盖 Unicode 分页、错误和附件。另一组测试人为留下旧分块索引，检查同一基础 Part 的结果去重。两组断言合起来证明「索引可帮助发现」和「详情能独立读取」。 [无索引详情测试](../MiMo-Code/packages/cli/test/history/details.test.ts#L93) · [索引分块测试](../MiMo-Code/packages/cli/test/history/chunk-search.test.ts#L32-L64)
