# 06. 为什么 Agent 会原地打转，运行时能发现什么？

[返回目录](../README.md) · [05. 重试与工具结算](05-retry-and-tool-settlement.md)

## 面试主问

Agent 连续三次执行同一条测试命令。你会立刻叫停吗？如果它每次换了工具参数，却反复输出同一句话，原来的检测还有效吗？

## 60–90 秒口述答案

我会先问重复发生在哪一层。MiMo 在单轮流里能识别连续相同的工具调用，进入 `doom_loop` 权限判断。跨模型步骤时，它还会检查结束步骤的签名，提示模型换方法。开启 streak 恢复后，运行时会给重复的 reasoning 或工具输入生成键，识别匹配的历史段，从后续请求视图移除命中的 Assistant，仍保留历史记录。文本也有独立检测，既检查单个流里连续重复的短语，也比较相邻步骤的文本与工具签名。恢复次数有限。判断测试命令有没有打转还要看反馈，TryBest 的验证命令检测会把由失败变成功、或失败输出发生变化当作进展信号。这个信号仍要结合验收结果解释。

## 从输入到处置

| 检测位置 | 实际比较的信号 | 命中后的动作 |
| --- | --- | --- |
| 同一 Assistant 消息内 | 最近三个 Part 都是同名工具、参数序列化相同，且工具状态已经不是 pending | 调用 `permission.ask` 处理 `doom_loop` |
| 相邻已完成步骤 | `stepSignature` 的历史签名连续相同 | 在已有用户消息上持久化去重后的提示 |
| 请求组装前的 streak 恢复 | 有 reasoning 时比较规范化后的哈希，否则比较工具名及稳定序列化的参数 | 从模型视图移除匹配范围内的 Assistant，保存裁剪范围并在后续请求重用 |
| 文本重复 | 流中连续 n-gram，或已完成步骤的文本前缀加工具签名 | 注入恢复提示。达到各自恢复上限后结束，避免无限提醒 |

[工具调用检查](../MiMo-Code/packages/cli/src/session/processor.ts#L674-L700) · [步骤提示](../MiMo-Code/packages/cli/src/session/prompt.ts#L5578-L5604) · [历史范围检测](../MiMo-Code/packages/cli/src/session/prompt/loop-streak.ts#L69-L95) · [流内 n-gram](../MiMo-Code/packages/cli/src/session/processor.ts#L1014-L1052) · [文本恢复](../MiMo-Code/packages/cli/src/session/prompt.ts#L6534-L6591)

streak 键优先取推理文本。这样同一种推理在反复驱动参数稍有变化的工具时，也能被识别。这里的比较是规范化后的精确匹配，即使语义相同，换种措辞也可能漏检。 [源码](../MiMo-Code/packages/cli/src/session/prompt/loop-streak.ts#L44-L53)

```ts
export function streakKey(parts: MessageV2.Part[]): string {
  // Thinking is the loop source. When present, key on thinking alone so
  // slightly drifted tools still count as the same streak (MR-3931 shape).
  // Fall back to exact tool signature only for thinking-less steps.
  const reason = reasonHash(parts)
  if (reason) return `reason:${reason}`
  const tools = toolSignature(parts)
  if (!tools) return ""
  return `tool:${tools}`
}
```

默认触发数为 3。外层检查发现的末端确实是最新一个已完成 Assistant，避免旧重复段在新一轮再次触发。裁剪还要求 Assistant 位于 ID 范围内并匹配原键，因此落在范围里的用户消息、或键不同的 Assistant 会保留。持久化的是隐藏的范围元数据。 [触发常量](../MiMo-Code/packages/cli/src/session/prompt/loop-streak.ts#L4-L5) · [裁剪条件](../MiMo-Code/packages/cli/src/session/prompt/loop-streak.ts#L123-L149) · [保存和重用范围](../MiMo-Code/packages/cli/src/session/prompt.ts#L5747-L5826)

## 面试官追问

**编译、修复、再编译是正常行为。怎么降低误判？** 举个例子，连续执行同一测试命令，第一次报导入失败，第二次开始运行用例但断言失败，第三次通过。开启 TryBest 后，验证命令的成功或已知输出变化能作为进展信号，影响失败计数与连续动作检测。相反，反复执行同一条归一化命令并返回相同错误，才会不断增加失败计数。它还可用同文件 diff 的片段相似度观察重复编辑。错误文案变化有时只是随机信息，因此我会用目标断言和实际 diff 确认是否有进展。 [TryBest 判定](../MiMo-Code/packages/cli/src/session/try-best-detector.ts#L165-L235) · [开关及暂停处理](../MiMo-Code/packages/cli/src/session/processor.ts#L388-L418)

**为什么已经裁剪过历史后，还保留文本检测？** 历史恢复依赖可用的推理或工具签名。只输出重复文字时，历史键可能是空的。模型也可能在一条响应中就开始复读。流内检测能尽早停流，跨步文本检测则可观察多次采样后的重复。一个步骤刚执行了新的 streak 裁剪时，外层会压住该步骤的文本恢复，避免两次恢复同时生效。 [步骤文本恢复守卫](../MiMo-Code/packages/cli/src/session/prompt.ts#L6538-L6567) · [流内监测恢复上限](../MiMo-Code/packages/cli/src/session/prompt.ts#L4925-L4964)

## 怎样验证

取三个 Assistant，令它们的 reasoning 相同、工具参数不同，再在范围内插入一条用户消息。现有测试覆盖工具轻微变化仍能命中，及范围内非 Assistant 保留。文本路径可用两组相同长度的缓冲区验证，只有尾部连续达到阈值才算重复。 [streak 裁剪测试](../MiMo-Code/packages/cli/test/session/loop-streak.test.ts#L164-L244) · [文本尾部检测测试](../MiMo-Code/packages/cli/test/session/text-loop-detection.test.ts#L48-L72)
