# 28. Skills、MCP、Plugin 分别该用在什么地方？

[返回目录](../README.md) · [27. MCP 工具发现](27-mcp-deferred-tool-discovery.md)

## 面试主问

团队想给 Agent 增加三项能力：按仓库标准做发布检查、读取外部工单、在工具执行前收集审计数据。三个需求分别该放在哪一层？什么会占模型上下文？

## 60–90 秒口述答案

我会用 Skill 交付给模型执行的操作规范，用 MCP 接外部服务，用 Plugin 做运行时事件处理。MiMo 的 Skill 服务扫描并解析 `SKILL.md`，会话提示展示可调用目录，模型需要时调用 skill 工具才拿到正文和相关文件线索。MCP 则通过客户端拿服务端工具定义，调用后把结果带回会话，工具 schema 可能直出也可能按需检索。Plugin 是宿主里的程序扩展，加载后可以注册 hooks，例如工具前置事件可以标记取消。这三者可以合作，Skill 告诉模型什么时候查工单，MCP 提供查询能力，Plugin 处理运行时审计。

## 按执行位置区分

| 机制 | 可用内容怎么发现 | 模型能看到什么 |
| --- | --- | --- |
| Skill | 从内置、项目、用户或配置来源收集 `SKILL.md`，解析 frontmatter | 用户轮的 Skill 目录提示。调用后获得正文、基本目录和抽样文件列表 |
| MCP | 客户端连接配置的服务器，读取其工具定义 | 当前可见的工具 schema、按需搜索结果及实际调用输出 |
| Plugin | 宿主加载内置或外部模块，收集服务端 hooks | 只有 hook 显式写进提示、消息或工具输出的内容才会影响对应模型输入 |

[Skill 来源](../MiMo-Code/packages/cli/src/skill/index.ts#L181-L244) · [Skill 字段](../MiMo-Code/packages/cli/src/skill/index.ts#L300-L327) · [MCP 已连接工具](../MiMo-Code/packages/cli/src/mcp/index.ts#L1227-L1264) · [插件加载](../MiMo-Code/packages/cli/src/plugin/index.ts#L279-L343)

## 顺着一个发布检查走读

1. **把发布规范做成 Skill。** Skill 目录提醒按模型可调用集合比较变化，第一次附上目录，后续可以只发送变化。配置的远程 Skill 来源走 `Discovery.pull`，扫描下载的目录。调用 skill 工具时按名称查找，缺失会尝试刷新。确认模型可发起该调用并通过权限检查后，正文才作为工具结果返回。 [远程来源](../MiMo-Code/packages/cli/src/skill/discovery.ts#L54-L101) · [目录变化提醒](../MiMo-Code/packages/cli/src/session/prompt.ts#L2400-L2434) · [调用与权限](../MiMo-Code/packages/cli/src/tool/skill.ts#L25-L77)
2. **把工单读取做成 MCP。** MiMo 的本地服务走 stdio，远程连接有 Streamable HTTP 等传输实现。模型看到的是工具契约，通过 MiMo 调度到对应客户端，工具输出仍要按会话需要裁剪。读写权限、目标服务授权与模型收到的说明是不同边界。 [远程传输](../MiMo-Code/packages/cli/src/mcp/index.ts#L563-L614) · [本地传输](../MiMo-Code/packages/cli/src/mcp/index.ts#L684-L718) · [工具注册](../MiMo-Code/packages/cli/src/session/prompt.ts#L2060-L2087)
3. **把审计事件接到 Plugin。** Plugin 的 `trigger` 按事件名调用已注册 hooks。以工具前置事件为例，宿主在工具实现前把参数交给 hook，并读取可取消字段。相同的行为若只写入 Skill，就是模型可以参考的流程要求。 [Hook 触发](../MiMo-Code/packages/cli/src/plugin/index.ts#L627-L645) · [工具前置事件](../MiMo-Code/packages/cli/src/session/prompt.ts#L1954-L1980)

Skill 可见性也有两层，角色权限和 `disable-model-invocation` 分别影响可用集合。 [源码](../MiMo-Code/packages/cli/src/skill/index.ts#L398-L408)

```ts
const available = Effect.fn("Skill.available")(function* (agent?: Agent.Info) {
  const list = Object.values((yield* snapshot()).skills).toSorted((a, b) => a.name.localeCompare(b.name))
  if (!agent) return list
  return list.filter((skill) => Permission.evaluate("skill", skill.name, agent.permission).action !== "deny")
})

// Everything the model is allowed to see or act on. Anything the model can
// reach must come from here, never from `available` or `all`.
const modelInvocable = Effect.fn("Skill.modelInvocable")(function* (agent?: Agent.Info) {
  return (yield* available(agent)).filter((skill) => !skill.disable_model_invocation)
})
```

## 面试官追问

**联网下载的 Skill 会自动执行里面的脚本吗？** 这里的加载链路读取并渲染 Markdown，返回正文和文件线索。若正文描述了某条命令，后续还需要模型发起相应工具调用，并走该工具权限。插件 hook 本身则是应用装入并执行的代码。 [Skill 内容渲染](../MiMo-Code/packages/cli/src/tool/skill-content.ts#L9-L41) · [插件模块注册](../MiMo-Code/packages/cli/src/plugin/index.ts#L205-L224)

**为什么已有 Skill 还要写 CI 或 hook？** Skill 让模型理解流程，可以结合任务判断要跑哪些检查。若团队要求某类提交一律经过测试，把验收放在 CI 或明确的程序边界上会产生可观测结果。面试时我会分别说明哪一步指导模型，哪一步负责拦截。

## 怎样验证

仓库测试覆盖项目 Skill 扫描、缺失 frontmatter，以及新增、编辑、删除后的刷新。可以在同一个会话记录工具调用前后的模型请求，确认第一次只有目录内容，调用后正文才进入工具结果。Plugin 审计另用一个测试 hook 检查事件参数和执行顺序。 [项目 Skill 测试](../MiMo-Code/packages/cli/test/skill/skill.test.ts#L77) · [刷新测试](../MiMo-Code/packages/cli/test/skill/skill.test.ts#L278-L319)
