# 27. MCP 服务器很多，工具描述要每轮都发给模型吗？

[返回目录](../README.md) · [26. 代码搜索与局部编辑](26-grep-read-edit.md)

## 面试主问

应用接了多个 MCP 服务器，工具定义就占了大段上下文。如果有一台服务器首轮还没连上，Agent 怎样发现工具？找到 schema 后能直接按工具名调用吗？

## 60–90 秒口述答案

MiMo 可以延迟暴露 MCP 工具。先收已连接客户端的工具定义，再按权限、Agent 白名单和请求配置建立目录。常规工具模式下，延迟时让模型看到固定搜索和执行入口。搜索返回匹配工具的 schema，真正调用通过 `mcp_tool_use` 分派，不把这项工具动态追加成一个顶层定义。首轮等连接有时间上限，慢的服务器留给后续步发现。就绪状态与工具集合分开，提示更新也顾及当前轮是否已经开始，避免改写正在使用的历史。连接被替换时，已有执行会持有对应客户端，直到引用释放再清理。

## 工具从连接到被调用

1. **有界等待。** `MCP.tools()` 等启动连接的完成信号，最多等 3 秒。然后只读取当前 connected 客户端的已缓存工具定义。工具名用服务器名和本地工具名拼接，减少不同服务器之间撞名。`readiness()` 则能立即返回状态快照，供提示和搜索诊断使用。 [等待常量](../MiMo-Code/packages/cli/src/mcp/index.ts#L44-L45) · [就绪工具与引用](../MiMo-Code/packages/cli/src/mcp/index.ts#L1210-L1264) · [就绪快照](../MiMo-Code/packages/cli/src/mcp/index.ts#L1266-L1287)
2. **构造本轮的目录。** `resolveTools` 处理本地工具撞名、Provider schema、会话工具开关、权限和白名单。配置为 always-direct 的可用工具可以加入顶层列表。延迟模式能按工具定义相对上下文的估算占比选择。已经有延迟公告或调用的窗口会保持该策略，除非模式明确为 never。 [目录过滤](../MiMo-Code/packages/cli/src/session/prompt.ts#L2060-L2084) · [历史证据与活跃工具选择](../MiMo-Code/packages/cli/src/session/prompt.ts#L2315-L2380) · [源码](../MiMo-Code/packages/cli/src/tool/mcp-tool-search.ts#L375-L386)

```ts
export function shouldDeferMcpTools(
  mode: McpToolSearchMode,
  entries: McpToolSearchEntry[],
  context: number,
  deferredEarlier = false,
) {
  if (mode.type === "never") return false
  if (deferredEarlier || entries.length === 0) return true
  if (mode.type === "always") return true
  const window = context > 0 ? context : MCP_TOOL_SEARCH_FALLBACK_CONTEXT
  return mcpToolDefinitionTokens(entries) > window * (mode.percent / 100)
}
```

3. **搜索与调用分开。** 在支持工具调用且暴露这两个入口的常规模式，`mcp_tool_search` 返回匹配的完整参数定义。模型再用准确名字和参数通过 `mcp_tool_use` 查本轮调度表。旧名称已经不在调度表时返回可恢复错误。MiMo 还存在 Codex harness 的 exec 路径，顶层入口和普通模式有差异。 [搜索输出](../MiMo-Code/packages/cli/src/tool/mcp-tool-search.ts#L666-L699) · [分派表与诊断](../MiMo-Code/packages/cli/src/session/prompt.ts#L2339-L2366) · [常规与 exec 调用入口](../MiMo-Code/packages/cli/src/session/prompt.ts#L2126-L2136)

## 面试官追问

**慢服务器后来连上，模型会在旧请求里突然多出一个工具吗？** 已生成的请求保持当时的工具集合。随后构造工具集合的步骤可以看到新的连接。持久化的 MCP 状态提醒在用户消息仍是尾部时才追加，当前用户后面已经有 Assistant 消息，就等新的用户轮更新提示。搜索诊断依然能利用当时的就绪快照。 [首轮等待与后续工具获取](../MiMo-Code/packages/cli/src/mcp/index.ts#L1210-L1235) · [提醒的轮次边界](../MiMo-Code/packages/cli/src/session/prompt.ts#L2439-L2478)

**服务器被替换时，正在使用的工具会不会立刻断开？** `ManagedClient` 对请求和 turn 绑定做引用计数，替换时把旧客户端标为待回收，最后一个引用释放后再清理。真实网络掉线仍可能令当前调用失败，引用计数管的是本地生命周期。对于下一次请求，工具表按最新连接与权限重新构造。 [引用计数](../MiMo-Code/packages/cli/src/mcp/managed-client.ts#L5-L53) · [轮次绑定](../MiMo-Code/packages/cli/src/mcp/index.ts#L1237-L1261)

## 怎样验证

首轮测试让快、慢两个服务使用不同的连接时机，验证第一次只返回已就绪工具，慢服务随后出现。另一组测试让旧连接晚到，断言它不能替代新的配置世代。要验证延迟模式的收益，可以比较每轮发给模型的顶层 schema 大小和首轮等待时间，同时观察搜索后调用能否成功。 [首轮连接测试](../MiMo-Code/packages/cli/test/mcp/first-turn-wait.test.ts#L14) · [旧连接晚到测试](../MiMo-Code/packages/cli/test/mcp/admission-late-host-connect.test.ts#L13)
