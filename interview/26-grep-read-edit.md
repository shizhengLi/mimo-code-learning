# 26. Coding Agent 为什么常用 grep、局部 read、精确 edit？

[返回目录](../README.md) · [25. 工具调用校验与执行](25-tool-call-validation-and-execution.md)

## 面试主问

仓库里有多个 `buildExportRow`，你只要改订单导出的实现。Agent 应怎样找到目标、限制改动范围，并确认没有改错？

## 60–90 秒口述答案

我会先用 grep 搜函数名和调用点，再读命中附近的多行代码确认是哪条业务链。MiMo 的 grep 根据 Session 目录解析路径，经权限检查后调用 Ripgrep，把文件名、行号和预览返回，结果还受条数和行长度限制。read 支持从指定行开始按范围读取，必要时附上局部规则。edit 对文件加锁，读当前内容，默认用精确文本替换，命中多处且没明确要求全部替换时会报错。写入后有 diff 和 LSP 诊断。最后我会检查实际 diff，并跑能证明订单导出行为的测试，因为匹配成功只证明操作有明确落点。

## 从一次小改动读实现

1. **搜索给候选。** 例如以 `buildExportRow` 为模式，先限制到订单模块，再按调用位置区分同名函数。grep 使用传入的路径和 include glob。如果目标是文件，会以父目录为工作位置并传具体文件。返回结果按文件修改时间排序，最多展示前 100 个匹配，每行过长也会裁剪。排序体现近期改动，仍需核对业务语义。 [搜索与外部目录检查](../MiMo-Code/packages/cli/src/tool/grep.ts#L40-L79) · [排序与输出上限](../MiMo-Code/packages/cli/src/tool/grep.ts#L97-L129)
2. **局部 read 提供编辑依据。** 从 grep 的命中行向前读几行，确认函数签名和调用条件。read 给文本加实际行号，按 offset、limit 和字节限制产生续读指引。局部 `AGENTS.md` 也可能通过该工具附到结果。看见截断提示时先缩小范围，避免根据缺少上下文的片段改动。 [文件读取与规则补充](../MiMo-Code/packages/cli/src/tool/read.ts#L177-L229) · [分段读取函数](../MiMo-Code/packages/cli/src/tool/read.ts#L241-L282)
3. **编辑时重新读现场。** edit 在该路径的锁内读取当前文本，按原文件换行格式归一化参数，算出替换与 diff，再请求写权限。精确替换模式以旧字符串为锚点。两个函数内部刚好有同一行时，增加唯一的上下文比使用 `replace_all` 更符合「只改一处」的要求。 [锁、匹配和写入](../MiMo-Code/packages/cli/src/tool/edit.ts#L77-L135) · [源码](../MiMo-Code/packages/cli/src/tool/edit.ts#L623-L638)

```ts
if (!Flag.MIMOCODE_ENABLE_FUZZY_EDIT) {
  const firstIndex = content.indexOf(oldString)
  if (firstIndex === -1) {
    throw new Error(buildNotFoundError(content, oldString))
  }
  if (replaceAll) {
    return content.replaceAll(oldString, newString)
  }
  const matches = content.split(oldString).length - 1
  if (matches > 1) {
    throw new Error(
      `Found ${matches} matches of the string to replace, but replace_all is false. To replace all occurrences, set replace_all to true. To replace only one occurrence, provide more surrounding context to make the match unique.\nString: ${oldString}`,
    )
  }
  return content.substring(0, firstIndex) + newString + content.substring(firstIndex + oldString.length)
}
```

4. **检查结果有两个层次。** 工具更新 diff 元数据，并让 LSP 刷新该文件，输出中附带该文件的错误诊断。诊断格式化只展示一定数量的错误。还需要用单测或集成测试核对实际的列顺序和值。 [编辑结果和诊断](../MiMo-Code/packages/cli/src/tool/edit.ts#L151-L183) · [诊断报告限制](../MiMo-Code/packages/cli/src/lsp/diagnostic.ts#L3-L26)

## 面试官追问

**我读完以后文件被别人改了，会覆盖他的修改吗？** edit 取得锁后读的是当时的文件。如果旧字符串已变化，默认精确匹配会失败。如果锚点仍在，局部替换仍可能成功，因此它没有校验整个文件与读时版本一致。文件锁只管遵守同一锁的执行路径。要验证并发安全，可以先让另一个写入修改目标片段，再提交基于旧内容的 edit，断言返回匹配错误并保留最新内容。

**这个 Agent 一定要先调过 read 才能 edit 吗？** 仓库测试覆盖没有先通过 read 读过文件也能执行 edit 的情况。先读是为了提高定位质量，写入条件由当前内容匹配及权限路径决定。 [无需先 read 的测试](../MiMo-Code/packages/cli/test/tool/edit.test.ts#L234-L260)

## 怎样验证

用一个含两处相同片段的临时文件，依次测试缺失匹配、唯一匹配和明确全部替换。每次都检查文件结果。代码库还覆盖了 CRLF 的换行保留，适合和定点替换一起回归。最终提交再跑订单导出用例，核对真正的业务结果。 [找不到锚点与全部替换](../MiMo-Code/packages/cli/test/tool/edit.test.ts#L383-L434) · [换行测试](../MiMo-Code/packages/cli/test/tool/edit.test.ts#L694-L749)
