# 01. MiMo Code 的架构怎么讲？

[返回目录](../README.md)

## 面试主问

如果从终端执行 `mimocode run "查一下为什么订单导出少了一列"`，谁接收请求，谁决定读文件，谁保存结果？把客户端换成另一个进程时，哪些代码还能复用？

## 60–90 秒口述答案

MiMo Code 把命令入口、会话编排和模型接入放在不同层。以 `run` 为例，CLI 先通过 SDK 提交会话请求。本地模式把 SDK 的 `fetch` 接到进程内的 Server，`--attach` 模式则用 SDK 请求远端 Server，两种模式共用会话 API。服务端校验输入，把用户问题交给 `SessionPrompt`。它负责用户消息、排队和多轮执行，从当前 Actor 的历史组装模型请求，再从工具注册表解析本轮可用工具。LLM 层适配 Provider 并读取模型流，`SessionProcessor` 把文本、工具调用和工具结果写回会话。下一轮就能消费这份记录。客户端通过事件看进度，也能重新查询持久化状态。排障时我会先判断问题发生在 API、会话推进、模型调用还是工具执行，再去对应层查。

## 顺着一次请求读源码

1. **CLI 负责输入与输出。** `index.ts` 注册 `RunCommand`。`run.ts` 把文字及附件组成 `parts`，把会话 ID、Agent 和模型参数交给 `sdk.session.prompt`，并用 `sdk.event.subscribe()` 消费事件。本地分支用 `Server.Default().app.fetch(request)` 实现 SDK 的 `fetch`，附加模式则用 `args.attach` 作为远端地址。SDK 在这里提供客户端接口，流程决策仍在服务端。 [CLI 注册](../MiMo-Code/packages/cli/src/index.ts#L194) · [事件订阅](../MiMo-Code/packages/cli/src/cli/cmd/run.ts#L428) · [两种连接方式](../MiMo-Code/packages/cli/src/cli/cmd/run.ts#L670-L708) · [SDK 客户端](../MiMo-Code/packages/sdk/src/v2/client.ts#L62)
2. **Server 负责实例边界与请求接入。** Server 配置实例中间件并挂载会话路由。消息路由先校验路径中的 `sessionID` 和请求体。会话忙时，通过 `promptAsync` 交接，拿到回执就返回 `202`；空闲时走 `200` 的流式响应分支。是否持久接收这条用户输入，要继续查 `SessionPrompt` 和 Inbox，HTTP 状态只描述接口如何回应这次提交。 [Server](../MiMo-Code/packages/cli/src/server/server.ts#L47-L72) · [路由挂载](../MiMo-Code/packages/cli/src/server/routes/instance/index.ts#L60) · [消息路由](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L1221-L1267)
3. **会话层决定怎样推进。** `preparePrompt` 构造用户消息，在满足接收条件时用消息 ID 作为幂等键提交 Inbox 回执。进入执行后，`runLoop` 取该轮的历史、模型与 Agent 配置，`resolveTools` 组装本轮工具，生成 Assistant 消息后交给处理器。假设模型先请求 `grep`，运行时得到搜索结果并写入 Tool Part，后续模型调用才能基于命中的路径发起 `read`。 [消息接收](../MiMo-Code/packages/cli/src/session/prompt.ts#L3822-L3873) · [工具解析](../MiMo-Code/packages/cli/src/session/prompt.ts#L1751) · [调用处理器](../MiMo-Code/packages/cli/src/session/prompt.ts#L5859)
4. **模型适配与状态保存各有入口。** LLM 层把请求交给 `streamText`，在请求路径适配 Provider 的消息和工具格式。`SessionProcessor` 接收模型事件。`Session` 的 `updateMessage`、`updatePart` 和 `mutateToolPart` 接手会话写入。终端看到文本增量，只能证明事件已经发出，完整 Part 的落盘边界见第 03 篇。 [LLM 请求](../MiMo-Code/packages/cli/src/session/llm.ts#L700-L770) · [会话处理器](../MiMo-Code/packages/cli/src/session/processor.ts#L555) · [会话写入](../MiMo-Code/packages/cli/src/session/session.ts#L743-L782)

本地模式的关键是把进程内的应用处理器交给 SDK，形成同一套 API 的本地调用路径。 [源码](../MiMo-Code/packages/cli/src/cli/cmd/run.ts#L701-L708)

```ts
await bootstrap(process.cwd(), async () => {
  const fetchFn = (async (input: RequestInfo | URL, init?: RequestInit) => {
    const request = new Request(input, init)
    return Server.Default().app.fetch(request)
  }) as typeof globalThis.fetch
  const sdk = createOpencodeClient({ baseUrl: "http://opencode.internal", fetch: fetchFn })
  await execute(sdk)
})
```

## 面试官追问

**CLI 断开连接，会话也会被取消吗？** 以这里的同步 HTTP 消息路由为例，代码明确约定断开只解除这次响应流的等待。已接收的任务由 Controller 和 Runner 管理。这道题可以接着问主动取消是谁发起的，以及怎样观察工作是否已停止，见第 04 篇。 [HTTP 响应断开分支](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L1258-L1281)

**为什么说它基于 OpenCode？能把所有相似模块都算作继承吗？** MiMo 中文 README 明确说明它从 OpenCode fork 而来，并把多 Provider、TUI、LSP、MCP 和插件列为保留能力。OpenCode 的公开文档也能确认其 Provider 与 HTTP Server 接口。要给某个函数归因，我会先找到 fork 基线，再比较同一路径的提交和测试。现在能直接举出的 MiMo 阅读入口包括 Checkpoint、Actor 和 Inbox，具体实现的归属还需要逐项核对。 [MiMo 项目沿革](../MiMo-Code/README.zh.md#L576) · [OpenCode Provider](https://opencode.ai/docs/providers/) · [OpenCode Server](https://opencode.ai/docs/server/)

**和 Claude Code、Codex 放在一起怎么答？** 三者可比的一层是模型调用与工具结果反馈。Claude Code 官方文档把工作描述为收集上下文、采取行动和验证结果，Codex 工程文章公开了提示组装、推理和工具回填。转到 MiMo 时，可以继续指出本地和远端 CLI 如何复用会话 API，以及具体在哪个模块收回执、推进循环、存 Tool Part。产品公开行为和 MiMo 的本地实现应各有证据。 [Claude Code 运行机制](https://code.claude.com/docs/en/how-claude-code-works) · [Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/)

## 怎样验证

读 HTTP Inbox 测试，把观察项放在响应码、回执与后续模型请求上。另有测试专门检查非入队操作的 `BusyError` 仍映射为 `409`。面试时可以用这一对用例解释为什么「忙」在不同接口上有不同语义。 [会话 HTTP 测试](../MiMo-Code/packages/cli/test/server/session-prompt-busy.test.ts#L183-L234)
