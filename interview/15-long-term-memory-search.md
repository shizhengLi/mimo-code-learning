# 15. 长期记忆怎么写、怎么搜、为什么会搜不到？

[返回目录](../README.md) · [14. 会话历史与模型窗口](14-history-and-model-context.md)

## 面试主问

上周 Agent 记过「导出模板使用 UTF-8」，今天搜不到。换个词又命中旧模板的结论。你会从写入、索引、检索哪一层开始排查？

## 60–90 秒口述答案

MiMo 的记忆工具只提供搜索。记忆内容主要写在按作用域组织的 Markdown 文件里，Checkpoint writer、自动记忆整理和受约束的文件工具可以走各自的写入路径。搜索默认先对账磁盘和 SQLite 索引，按文件大小和修改时间的指纹判断是否重建，文件消失就清理对应索引行。查询把词片段转成 FTS5 字面短语，再用 OR 组合。中文连续字会拆成独立索引 token，但同一查询片段仍作为连续短语。结果支持范围过滤，用 BM25 排序，再按第一名的相对分数去掉低相关候选。搜不到时我会检查是否写过、索引是否新、范围是否正确、原文用词是否一致。命中后也要核对内容是否仍有效。

## 从记忆文件到检索结果

1. **写入先有归属。** MiMo 的记忆根目录下有全局、项目、会话等作用域，路径还区分 memory、checkpoint、progress 等类型。`memory.search` 只检索。常规编辑和写入工具经 `assertWriteAllowed` 检查目标，记忆写入开关默认启用，显式设为 `true` 的 `memory.disable_write` 关闭该能力。Checkpoint writer 启动和 Auto Dream 也读取此开关，已有记忆仍可搜索。 [路径分类](../MiMo-Code/packages/cli/src/memory/paths.ts#L26-L61) · [搜索工具参数](../MiMo-Code/packages/cli/src/tool/memory.ts#L9-L33) · [文件工具写入门控](../MiMo-Code/packages/cli/src/tool/external-directory.ts#L85-L140) · [写入开关](../MiMo-Code/packages/cli/src/memory/write-gate.ts#L20-L33) · [writer 门控](../MiMo-Code/packages/cli/src/session/checkpoint.ts#L709-L739) · [Auto Dream 门控](../MiMo-Code/packages/cli/src/session/auto-dream.ts#L109-L120)
2. **磁盘与索引对账。** `reconcileMemory` 先收集启用来源的文件集合，再清理已失效的索引行。`indexFromDisk` 用大小和 mtime 比较旧指纹，变化时从磁盘读内容，按路径更新索引表。数据库分别保存原文和用于索引的 `body_idx`。默认每次搜索会先尝试对账，也可配置关闭这一行为。若启用 `memory.cc_index`，扫描范围还包括 Claude Code 的记忆目录。 [文件和索引对账](../MiMo-Code/packages/cli/src/memory/reconcile.ts#L47-L126) · [索引行结构](../MiMo-Code/packages/cli/src/memory/fts.sql.ts#L3-L20) · [搜索时对账](../MiMo-Code/packages/cli/src/memory/service.ts#L37-L66)
3. **中文片段用连续短语匹配。** 索引把相邻汉字隔开。查询「项目知识 JWT」会生成两个短语，第一个内部是「项 目 知 识」，第二个是 `JWT`，两者用 OR 连接。这样可召回较长中文文本中的连续子串，也保留多个查询片段的容错性。四个字散落在不同位置时无法组成该中文短语。返回片段还会尝试移除索引插入的空格，让模型读到接近原文的文本。 [中文索引与片段恢复](../MiMo-Code/packages/cli/src/memory/search-text.ts#L4-L47) · [源码](../MiMo-Code/packages/cli/src/memory/fts-query.ts#L31-L41)

```ts
export function buildFtsQuery(raw: string): string | null {
  const tokens =
    raw
      .match(/[\p{L}\p{N}_]+/gu)
      ?.map((t) => t.trim())
      .filter(Boolean) ?? []
  if (tokens.length === 0) return null
  // FTS5 phrase: inner `"` must be doubled, not stripped (MATCH syntax injection).
  const quoted = tokens.map((t) => `"${buildSearchIndexText(t).replaceAll('"', '""')}"`)
  return quoted.join(" OR ")
}
```

4. **过滤和排名分开。** SQLite 查询先按调用方给的 `scope`、`scope_id` 和 `type` 筛，按 FTS5 的 BM25 分值排序。代码把分数反号转成越高越好，再以第一名分数的比例过滤其余结果，默认比例是 0.15。第一名总会保留。这个分数衡量词匹配相关性，无法证明文档内容仍然正确。 [范围与排名](../MiMo-Code/packages/cli/src/memory/service.ts#L75-L140)

## 面试官追问

**搜不到是分词问题，还是压根没写？** 我会按可观察结果排查。先确认原 Markdown 路径、scope 和 scope ID，再检查指纹是否变化、索引是否更新，最后换用较短的特征词或直接在源文件里查字面量。若记忆只存了概括，精确命令、旧错误或用户原话要用会话历史找。比如同义改写从「编码」换成「字符集」，这个词法路径没有向量相似度替它召回。 [工具给出的零结果恢复](../MiMo-Code/packages/cli/src/tool/memory.ts#L34-L58)

**命中旧结论后，谁负责纠正？** 对账服务负责让索引跟上源文件。若源文件自己的内容过时，重建索引仍会返回同一结论。应先以当前代码、配置或测试结果核对，再由有写权限的流程修订记忆源文件。做评测时我会拆成两项，是否召回了应召回的条目，以及 Agent 是否根据最新证据选对结论。测试集里放一组新旧约定并存的案例，记录 Top-K 召回率和旧结论被误用的比例。

## 怎样验证

真实 FTS 测试写入含连续中文短语的 Markdown，并加入汉字分散的干扰文档，断言连续短语只命中预期文件。另有迁移测试覆盖旧索引回填和批次中断后重启。这样可以分别检查新写入记忆的查询效果与旧数据升级后的可用性。 [中文召回测试](../MiMo-Code/packages/cli/test/memory/service.test.ts#L24-L65) · [旧索引迁移测试](../MiMo-Code/packages/cli/test/memory/cjk-migration.test.ts#L104-L157)
