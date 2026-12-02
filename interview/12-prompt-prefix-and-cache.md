# 12. 换一个工具定义，为什么可能让下一轮缓存失效？

[返回目录](../README.md) · [11. Checkpoint 与代码快照](11-checkpoint-and-snapshot.md)

## 面试主问

只改了一个工具的参数说明，用户问题一句没变，为什么下轮可能出现大量缓存写入？MiMo 保存的前缀快照和 Provider 的 Prompt Cache 有什么关系？

## 60–90 秒口述答案

我会先分客户端状态与服务端复用。MiMo 的普通会话路径按 session 和 profile 查前缀快照，profile 纳入模型、Agent、harness、会话系统提示和权限。初次把系统提示和工具定义记录下来，后续活跃工具哈希一致时复用冻结的系统提示，历史仍会按本轮消息构造。活跃工具的名称、描述或输入 schema 变了，会重新构造前缀并轮换快照。本地快照保存的是可复用的输入材料，服务端能否复用要看实际发送的序列化前缀、断点和 Provider 条件。权限变化时要先用当前权限重新选工具，旧前缀只提供可复用的数据。是否省钱要看 Provider 返回的缓存读写用量。

## 一次工具变更如何影响请求

1. **决定复用哪一份快照。** 主循环先计算 `Agent.runtimePermission`，用 Provider、模型、Agent 名称和 Actor ID、harness、会话 system 字符串、systemMode 和权限生成 profile。按 `sessionID + profileKey` 查入库前缀。首次出现的 profile 会 pin。 [profile 的构造](../MiMo-Code/packages/cli/src/session/prompt.ts#L6154-L6169) · [首次 pin](../MiMo-Code/packages/cli/src/session/prompt.ts#L6218-L6232)
2. **计算工具变化。** 哈希前会对活跃工具名排序。每个存在的工具把名字、描述与 schema 放进哈希材料。系统提示数组也有独立哈希。同一工具在对象里的插入顺序变化时，工具哈希仍可保持稳定。这个哈希只能证明这套判定材料一致，真正发给 Provider 的顺序还要检查请求。 [签名与快照内容](../MiMo-Code/packages/cli/src/session/prefix-snapshot.ts#L25-L91)
3. **选择重用或轮换。** 工具快照存在且工具哈希相同，就走已有快照。否则重新读取环境及项目指令，更新快照与 revision。后续推进水位时匹配原 revision，旧完成结果无法更新已经轮换的一版。快照的水位也不会把主循环当前的工具历史切掉。 [重用与轮换](../MiMo-Code/packages/cli/src/session/prompt.ts#L6197-L6257) · [revision 更新](../MiMo-Code/packages/cli/src/session/prefix-snapshot.ts#L141-L174) · [水位推进守卫](../MiMo-Code/packages/cli/src/session/prefix-snapshot.ts#L224-L245)
4. **Provider 适配才进入缓存复用阶段。** 对支持相应标记的模型，`ProviderTransform` 在最后一条 system、最近两条非 system 消息上选择断点，按 Provider/SDK 转换字段。Anthropic 的 Messages API 说明可对请求前缀设置缓存断点。Codex 的工程文章也把稳定提示前缀与追加历史作为提高命中的设计考虑。判断某次请求是否命中，仍要看服务端 usage。 [断点选择](../MiMo-Code/packages/cli/src/provider/transform.ts#L550-L609) · [缓存适配入口](../MiMo-Code/packages/cli/src/provider/transform.ts#L1027-L1036) · [Anthropic API Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · [Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/)

这里是实际取工具定义参与哈希的代码。 [源码](../MiMo-Code/packages/cli/src/session/prefix-snapshot.ts#L52-L61)

```ts
export function toolsHash(tools: Record<string, AITool>, activeTools: string[]) {
  return hash(
    activeTools.toSorted().flatMap((name) => {
      const item = tools[name]
      return item
        ? [{ name, description: item.description, inputSchema: item.inputSchema }]
        : []
    }),
  )
}
```

## 面试官追问

**权限收紧后，为了命中率还会沿用原工具定义吗？** 普通会话路径以当前权限参与 profile，并以 `resolveTools` 产出的实时工具执行闭包发起请求，LLM 层还会按工具可用性过滤。数据库里存的描述和 schema 是可重建的声明，单凭一份旧快照拿不到执行能力。面试里我会用同一会话撤销一个工具再抓请求，确认它退出可用集合，同时用授权测试核对实际执行边界。 [主循环里的工具与快照分工](../MiMo-Code/packages/cli/src/session/prompt.ts#L6191-L6201) · [LLM 工具筛选](../MiMo-Code/packages/cli/src/session/llm.ts#L1045-L1060)

**只改根目录 AGENTS.md，会自动轮换吗？** 在普通会话这条分支，已有冻结系统提示且工具哈希一样时，`currentAdditions` 直接跳过。项目规则变了，也可能沿用同一 profile 冻结的版本。想让规则更新立刻生效，需要验证新会话、新 profile 或明确刷新路径。离线看文件变更无法代表实际请求内容。 [冻结系统提示的用法](../MiMo-Code/packages/cli/src/session/prompt.ts#L6170-L6239)

## 怎样验证

仓库测试覆盖 pin、rotate、advance 和 key 顺序稳定。我会再设计两次请求。先只把同一个工具对象的键顺序打乱，确认哈希稳定。随后改工具描述，确认快照轮换。若要验证服务端效果，在同一个 Provider、模型和缓存有效期内抓出站请求，并对比 `tokens.cache.read` 与 `tokens.cache.write`。 [快照测试](../MiMo-Code/packages/cli/test/session/prefix-snapshot.test.ts#L11-L138) · [缓存用量提取](../MiMo-Code/packages/cli/src/session/session.ts#L430-L471)
