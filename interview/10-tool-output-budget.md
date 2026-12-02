# 10. 一次大日志为什么会同时打满上下文、拖慢客户端？

[返回目录](../README.md) · [09. 上下文溢出恢复](09-context-overflow-recovery.md)

## 面试主问

一次构建吐出 5 MB 日志，真正的错误在中间。工具应该返回什么？等到下次上下文压缩再处理这些日志，来得及吗？

## 60–90 秒口述答案

我会把命令输出的原文、客户端进度、当前工具结果和后续请求的历史视图分开考虑。MiMo 的 Bash 按大致字节预算读取输出，超过预算就把已读原文写到工具存储，后续输出继续追加，只在结果里带头尾预览、退出码和路径。通用工具包装也有自己的行数与字节限制，会在截断时给出全文路径。进入后续压缩时，超大的已完成工具结果仍可能换成占位内容，保住调用 ID，把正文从模型视图拿掉。名为 `SessionPrune` 的服务在这个版本做的是按阈值触发 Checkpoint writer。只等上下文压缩，首轮工具结果和客户端传输的成本已经发生了。错误落在预览中间时，应从现有原文搜错误位置，再按范围读取。

## 四处预算分别限制什么

| 位置 | 实现 | 控制的内容 |
| --- | --- | --- |
| Bash 读子进程流 | `BashTool.run` 用 `maxOutputTokens * 4` 算近似字节预算 | 超限时原文转入工具存储，内联结果带头尾、截断说明和全文路径，进度元数据使用预览 |
| 通用工具返回 | `Tool` 包装调用 `Truncate.output`，底层 `previewToolOutput` 默认限制 2,000 行和 50 KiB | 控制普通工具的内联结果。已有 `metadata.truncated` 判定的工具跳过该包装，因此 Bash 不受第二套预算重复截断 |
| 历史用量上升 | `SessionPrune.fireCheckpoints` 依据 token 阶梯触发 writer | 提前保存可供以后重建的进度。该实现不会逐条把旧日志清空 |
| 压缩读取历史及尾部 | `shrinkLargeToolResults` 针对完成的 Tool Part，在指定路径将超出估算阈值的输出换成提示 | 该模型请求保留工具关联，移除替换项的 providerOutput 和附件。已有历史还可另查 |

[Bash 流式收集](../MiMo-Code/packages/cli/src/tool/bash.ts#L680-L764) · [Bash 最终结果](../MiMo-Code/packages/cli/src/tool/bash.ts#L849-L897) · [通用包装](../MiMo-Code/packages/cli/src/tool/tool.ts#L120-L135) · [预览预算](../MiMo-Code/packages/cli/src/tool/preview.ts#L6-L22) · [Checkpoint 阶梯](../MiMo-Code/packages/cli/src/session/prune.ts#L164-L251) · [压缩缩减](../MiMo-Code/packages/cli/src/session/compaction.ts#L169-L189)

通用预览与完整输出的交接在 `Truncate.output`。 [源码](../MiMo-Code/packages/cli/src/tool/truncate.ts#L81-L93)

```ts
const output = Effect.fn("Truncate.output")(function* (text: string, options: Options = {}, agent?: Agent.Info) {
  const preview = previewToolOutput(text, options)
  if (!preview.truncated) {
    return { content: preview.content, truncated: false } as const
  }
  const file = yield* write(text)
  const hint = formatToolTruncationHint(file, options.outcome ?? "success", agent)
  return {
    content: `${preview.content}\n\n${hint}`,
    truncated: true,
    outputPath: file,
  } as const
})
```

通用预览默认方向名叫 `head+tail`，实际会先查末尾是否有错误关键词。符合时走前后截取分支，否则默认走头部预览。Bash 超限分支则明确组合开头和末尾。二者的预算单位不同，字节限制和 `bytes / 4` 估算也不能用来精确预测实际模型 tokenizer 的结果。 [通用预览策略](../MiMo-Code/packages/cli/src/tool/preview.ts#L47-L133) · [Bash 头尾拼接](../MiMo-Code/packages/cli/src/tool/bash.ts#L849-L856)

## 面试官追问

**错误正好在被截掉的中间，怎么查？** 先看退出码和 `outputPath`。如果原文还在，用 grep 搜失败断言、异常类名或测试名，定位行号后，用 `read` 的 offset 和 limit 只取命中附近。没有全文路径时，再用 `history` 看原先保存的结果，注意历史可能保存的也只是有预算的内联内容。工具存储有清理策略，跨多天恢复要核对文件是否存在。原结论若依赖跑过的写操作，搜不到时先查现场，避免立刻重跑。 [取回全文的提示](../MiMo-Code/packages/cli/src/tool/truncate.ts#L24-L40) · [工具文件清理](../MiMo-Code/packages/cli/src/tool/truncate.ts#L60-L78)

**为什么不让前端直接展示整份日志？** 可以把下载或按页查看作为另外的读取方式。实时路径如果把 5 MB 都放进工具结果，会同时增加事件、存储读取和后续模型输入的负担。现有代码将 Bash 的滚动进度预览与工具存储分开。要度量改动，分别记录实时事件体积、持久内联结果字节数、全文归档大小和下一次模型请求的 token。 [Bash 进度元数据](../MiMo-Code/packages/cli/src/tool/bash.ts#L718-L765) · [模型读取 Tool Part](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1276-L1308)

## 怎样验证

Bash 测试用指定 token 预算触发截断，检查输出携带路径，并有用例读取保存文件核对全文。压缩投影测试另行断言占位提示及元数据。想验证这篇的故障场景，可在足够长的合成日志中间插入唯一错误标记，分别检查内联未见该标记、归档能够搜到标记，以及后续模型请求只带所需片段。 [Bash 截断测试](../MiMo-Code/packages/cli/test/tool/bash.test.ts#L1569-L1640) · [压缩占位测试](../MiMo-Code/packages/cli/test/session/compaction-projection.test.ts#L130-L141)
