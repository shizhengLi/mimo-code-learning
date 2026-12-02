# 25. 模型给出 JSON 后，谁把它变成真正的工具调用？

[返回目录](../README.md) · [24. 单 Agent 与多 Agent 选型](24-single-agent-vs-team.md)

## 面试主问

模型一口气请求三个工具。第一个 `read` 少了 `file_path`，后面还有一个 `write`。MiMo 怎样校验、执行和回填？后面的写入还会发生吗？

## 60–90 秒口述答案

MiMo 先从注册表取当前模型与角色能用的工具，把参数 schema 适配成 Provider 接口，并给工具挂上本地执行闭包。模型流提供工具名、调用 ID 和参数，运行时先记 Tool Part，等输入就绪，再通过同一步的 ToolGate 执行。本地包装会用 Zod 校验，工具要求的授权也会走运行时判断。SDK 层遇到异常调用，可以尝试按现有工具的 schema 规范化输入，失败则交给内部 invalid 工具，把可行动的错误回填给模型。工具失败时，默认门控可能取消同一批还在排队的操作，避免缺失前置结果时继续写入。真实的只读失败和只读工具的非法参数有不同处理。

## 从工具声明到落盘结果

1. **注册表提供声明与实现。** `resolveTools` 以模型、Provider、Agent、harness 查询工具。它把 Zod schema 转成 JSON Schema，经 Provider 转换后与 `execute` 闭包绑定。LLM 层另算 `activeTools`，过滤内部 `invalid` 等名称。模型看到可调用列表，运行时仍有自己的校验和门控。 [注册与 schema 转换](../MiMo-Code/packages/cli/src/session/prompt.ts#L1910-L1926) · [当前活跃列表](../MiMo-Code/packages/cli/src/session/llm.ts#L530-L534)
2. **识别调用后，先保存执行边界。** 处理器等 `toolReady(callID)`，随后进入 ToolGate。实际执行前，用事务核对 Tool Part、工具名、call ID 与 running 状态，还要求本地执行尚未开始，再写入 `execution: "started"`。Provider 已执行的 Part 不会走这条本地执行分支。 [源码](../MiMo-Code/packages/cli/src/session/processor.ts#L517-L528)

```ts
yield* Deferred.await(toolReady(callID))
return yield* toolGate.run(options?.gateTool ?? tool, callID, Effect.gen(function* () {
  const call = ctx.toolcalls[callID]
  if (!call) return yield* Effect.fail(new Error("Tool call is not registered"))
  yield* session.mutateToolPart(call, (part) => {
    if (toolsClosed || options?.signal?.aborted) throw new Error("Tool execution is closed")
    if (!part || part.tool !== tool || part.callID !== callID || part.state.status !== "running" ||
      part.execution !== "not-started" || part.metadata?.providerExecuted) {
      throw new Error("Tool execution has no trusted input boundary")
    }
    return { ...part, execution: "started" }
  })
```

3. **校验与执行。** 工具包装用 `parameters.parse` 验证实际入参，校验异常转为 `RecoverableError`。具备格式化函数时会生成特定错误说明。合格参数才交给实现。工具会通过上下文发起所需授权。调用分支还支持执行前 hook 取消，成功结果可带输出、附件和元数据。 [运行时校验](../MiMo-Code/packages/cli/src/tool/tool.ts#L108-L137) · [授权入口](../MiMo-Code/packages/cli/src/session/prompt.ts#L1887-L1900) · [hook 与执行](../MiMo-Code/packages/cli/src/session/prompt.ts#L1954-L1999)
4. **失败也成为模型观察。** SDK repair 先检查工具是否活跃，再按 schema 尝试规范化。无法修复时，把原工具名和错误交给内部 `invalid` 工具。处理器将失败写入相同调用对应的 error Part，标注可恢复属性，模型能够用错误信息发起合法的新请求。 [修复函数](../MiMo-Code/packages/cli/src/util/tool-compat.ts#L189-L215) · [SDK fallback](../MiMo-Code/packages/cli/src/session/llm.ts#L713-L743) · [InvalidTool](../MiMo-Code/packages/cli/src/tool/invalid.ts#L6-L17) · [错误 Part](../MiMo-Code/packages/cli/src/session/processor.ts#L476-L505)

## 参数写错后，后续写入还会发生吗？

对 `read`、`grep`、`glob` 等只读类型，门控允许兼容调用并行。写工具等调用按屏障规则排队。只读工具如果参数无效，`resolveTools` 特意以 `invalid` 分类送进门控，失去只读失败豁免。所以默认开启级联保护时，失败后的排队写入会被取消。如果参数合法，只是读到不存在的文件，仍按该只读分类处理。级联不回滚此前成功的变更，也可以用配置关闭。这里的范围是同一个 Assistant 步骤的模型工具批次。 [只读工具列表与范围](../MiMo-Code/packages/cli/src/tool/gate.ts#L1-L37) · [非法入参的门控分类](../MiMo-Code/packages/cli/src/session/prompt.ts#L1923-L1926) · [失败级联](../MiMo-Code/packages/cli/src/tool/gate.ts#L144-L152)

## 面试官追问

**下一轮要回什么错误，才不会重复同样的错误？** 给模型原工具名、具体字段和预期类型，比如指出 `read` 需要 `file_path`，并将错误与对应 call ID 配对。只有可确定的格式偏差才适合自动规范化。下一轮让模型补上字段，而当前门控先阻止依赖未完成读取的写入。若模型仍重复同样的调用，再看第 06 篇的重复行动识别。

## 怎样验证

现有测试覆盖非法工具名或参数时，后续写入受到限制，以及关闭级联时的差异。另有用例确认无效工具仍保留 Provider 流，让使用量和取消观察得到记录。面试现场可设计一组对照，分别提交缺字段的 `read` 和参数合法但文件不存在的 `read`，然后检查后续写工具的调用记录与工作区结果。 [失败级联测试](../MiMo-Code/packages/cli/test/session/invalid-tool-cascade.test.ts#L47) · [流保留用例](../MiMo-Code/packages/cli/test/session/invalid-tool-cascade.test.ts#L173)
