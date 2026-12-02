# 31. 支持多个 Provider，为什么改个 base URL 远远不够？

> 对应 README 第 31 题。面试主题是模型接入、能力检测和协议兼容。

## 面试主问

接入一个宣称兼容 OpenAI 的服务，纯文本对话已经跑通，一开工具调用就失败。你会从 MiMo Code 的哪些层排查？

## 60–90 秒口述答案

我先确认模型目录把这个模型映射到了哪个 SDK 和 API 模型 ID，base URL 只决定请求发往哪里。接着看输入能力和模型适配器是否都支持本次附件，再检查 SDK 序列化前的工具定义与消息。举个源码里的例子，MiMo Code 给 OpenAI 和 Azure 的 SDK 补上缺省的 `strict: false`，工具显式配置优先，原有 schema 保留。OpenAI-compatible 的流还有另一类问题，工具调用 ID 可能晚于参数到达，所以测试会让参数先到，并检查回传结果能否关联到原来的调用。我会用假上游同时抓请求 JSON 和喂有问题的流，分别验证请求形状、工具调用关联和下一轮消息。只看界面有没有开始吐字，很容易漏掉后两步。

## 沿请求读代码

1. **先确定使用哪个 SDK。** `getLanguage` 取模型对应的 SDK，再通过该 Provider 的模型加载器或 `sdk.languageModel(model.api.id)` 构造模型。宿主也可以在 fetch 层接管请求。这一层决定模型调用怎样发出去，协议字段仍要到实际 SDK 和转换代码里查。 [构造模型](../MiMo-Code/packages/cli/src/provider/provider.ts#L1820-L1841) · [宿主传输接口](../MiMo-Code/packages/cli/src/provider/host-transport.ts#L32-L59)
2. **附件能力要看模型与适配器。** 注册表结合模型声明的输入模态与 SDK 适配能力，拒绝能力未确认的模态、MIME 不匹配的附件和超过限制的数据。模型目录中写了支持某种输入，仍要验证当前适配路径能编码它。 [能力注册](../MiMo-Code/packages/cli/src/provider/capability-registry.ts#L192-L211) · [拒绝原因](../MiMo-Code/packages/cli/src/provider/capability-registry.ts#L251-L277)
3. **出站转换分消息与工具。** 消息侧有非空内容整理，工具侧的 `ProviderTransform.tools` 在交给 SDK 前处理 `strict` 与缓存标记。工具参数的严格模式与 `generateObject` 的结构化输出选项是两个入口，后者由调用者单独选择。 [非空消息整理](../MiMo-Code/packages/cli/src/provider/transform.ts#L384-L423) · [工具调用入口](../MiMo-Code/packages/cli/src/session/llm.ts#L741-L755) · [结构化输出选项](../MiMo-Code/packages/cli/src/provider/transform.ts#L1197-L1206)
4. **流式响应需要保留调用关联。** 兼容层测试模拟了上游晚发 ID、不同 index 的参数交错，以及工具执行后下一轮发回结果。顺着同一个调用 ID 看 SDK 产出的调用、执行结果和下一条请求，比单看最终文本更容易定位问题。 [流式 ID 用例](../MiMo-Code/packages/cli/test/provider/openai-compatible-tool-id.test.ts#L53-L100) · [结果回传用例](../MiMo-Code/packages/cli/test/provider/openai-compatible-tool-id.test.ts#L160-L204)

```ts
export function tools<T extends Record<string, any>>(tools: T, model: Provider.Model): T {
  if (EXPLICIT_NON_STRICT_TOOL_SDKS.includes(model.api.npm)) {
    // Guarded because this walks every entry; the single `last` lookup below can
    // assume a well-formed record, but a loop over N values is cheaper to make
    // safe than to debug as a crash in the request path.
    for (const tool of Object.values(tools)) {
      if (tool && tool.strict == null) tool.strict = false
    }
  }

  if (!supportsCacheMarkers(model)) return tools
  const marker = cacheMarkerFor(model)
  if (!marker) return tools
  const names = Object.keys(tools)
  if (names.length === 0) return tools

  const last = tools[names[names.length - 1]]
  last.providerOptions = mergeDeep(last.providerOptions ?? {}, marker)
  return tools
}
```

[工具转换源码](../MiMo-Code/packages/cli/src/provider/transform.ts#L1145-L1164)

## 面试官追问

**遇到严格 schema 报错，应该统一删掉 optional 字段吗？** 我会先用出站 JSON 确认报错来自工具参数，还是来自结构化回复。已有测试对照了缺省 `strict`、显式 `strict: false`、调用者显式配置这几种情况，并断言工具 schema 保持原样。改字段会改变业务契约，得先检查接收方要求和工具定义。 [工具请求对照](../MiMo-Code/packages/cli/test/provider/strict-schema-wire.test.ts#L128-L173)

**为什么要测空消息？** 因为应用对象看起来有内容，SDK 编码后可能出现 `content: []`。仓库里的对照用例直接断言请求体，可以区分对象构造、应用层整理和 SDK 序列化这几个阶段。 [空 content 回归](../MiMo-Code/packages/cli/test/provider/empty-content-wire.test.ts#L75-L117)

## 怎样验证

假上游收两次请求。第一次发两条交错的工具调用，其中一条晚发 ID，第二次核对两个工具结果按 ID 正确配对。再给 OpenAI 和 Anthropic 各送一份相同工具定义，分别检查 `strict` 的出站形状。故障只出现在流式响应时，给上游事件保留 index、ID 和参数片段，方便复现。
