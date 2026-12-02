# 14. 持久化的完整聊天记录，等于下一轮发给模型的消息吗？

[返回目录](../README.md) · [13. 项目规则加载](13-project-instruction-loading.md)

## 面试主问

用户还能在界面往上翻到旧日志，模型却只说它知道摘要。两边读的是同一会话，为什么表现不同？怎样判断数据还在，还是已经删掉？

## 60–90 秒口述答案

我会查三个读取面。SQLite 存的是 Session、Message 和 Part，消息带 Actor 归属，工具结果是 Part。历史接口按会话和 Actor 查库，用时间加 ID 做游标，再挂回 Parts。它可以读到压缩边界之前仍保存的记录。模型路径则先用 `filterCompactedEffect` 读取有效窗口，在 Checkpoint 或压缩边界停下，必要时应用压缩投影，再把内部 Part 转成模型协议。重建还有一个用于会话推进的视图，循环可以恢复部分原始尾部来判断当前 User 与 Assistant，但发送给模型的仍是重建后的窗口。因此 UI 能显示旧消息时，我会继续查这条消息是否真的被投影进下一轮请求，分别验证历史和出站请求。

## 从数据库到历史接口

`MessageTable` 单独存 session ID、actor ID、创建时间和消息数据。Part 则关联 Message 与 Session。会话更新经 `SyncEvent` 进入 projector。以 Assistant 更新为例，projector 将消息写入或按 ID 更新，并按 Actor 写入默认 main。工具 Part 在更新时还会校验消息归属、call ID 和已结算状态。 [表结构](../MiMo-Code/packages/cli/src/session/session.sql.ts#L87-L122) · [事件入口](../MiMo-Code/packages/cli/src/session/session.ts#L743-L748) · [消息与 Part 投影](../MiMo-Code/packages/cli/src/session/projectors.ts#L131-L191)

`MessageV2.page` 先按时间和 ID 倒序取 `limit + 1` 条，多出来的一条用于判断后面是否还有历史。向调用方返回前挂回 Parts，再把当前页翻成时间正序。下一页游标用当前页最旧的原始行生成，携带时间和 ID，避免同一毫秒的消息跨页丢失。默认查询主 Actor，传具体 ID 才查指定 Actor，`*` 能显式读取所有分片。HTTP 路由使用 `Link` 和 `X-Next-Cursor` 返回分页信息。 [复合游标与 Part 装载](../MiMo-Code/packages/cli/src/session/message-v2.ts#L888-L918) · [查询和生成下一页](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1417-L1458) · [HTTP 历史接口](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L761-L807)

## 从同一份历史到模型请求

| 读取目的 | 如何取数据 | 能否看到压缩前细节 |
| --- | --- | --- |
| 用户回看原始历史 | 按 Session、Actor 和游标查询保存的行 | 只要仍然保存且属于所选分片，就能往前查 |
| Agent 判断轮次推进 | 以当前边界为起点。重建场景下可为判断恢复部分原始尾部 | 可以读取用于轮次状态的原始消息 |
| 模型推理 | 过滤旧边界、应用压缩投影，将 Part 转成模型消息 | 通常收到摘要、重建内容和保留尾部。旧日志正文要另查 |

过滤函数从最新历史向旧消息读取，在边界停止，再恢复顺序并应用投影。这里的输入迭代器顺序很重要。 [源码](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1534-L1542)

```ts
export function filterCompacted(msgs: Iterable<WithParts>) {
  const result = [] as WithParts[]
  for (const msg of msgs) {
    result.push(msg)
    if (msg.info.role === "user" && msg.parts.some((p) => p.type === "checkpoint" || p.type === "compaction")) break
  }
  result.reverse()
  return compactionProjection(result)
}
```

重建后，循环在需要判断最近用户及 Assistant 状态时可把尾部还原到 `turnMsgs`。用于构造模型输入的 `msgs` 仍遵守重建边界。被继承的父会话上下文另有范围处理，先取父会话的 main 分片，并在找到指定水位时截取到该位置。 [轮次状态与模型窗口](../MiMo-Code/packages/cli/src/session/prompt.ts#L5274-L5289) · [父会话范围](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1601-L1625) · [模型消息组装](../MiMo-Code/packages/cli/src/session/llm-request-prefix.ts#L60-L90)

## 面试官追问

**压缩后还能在历史看到工具原文，有什么设计价值？** 可以用较小推理请求保持任务进展，需要具体错误码或文件名时再回查。比如 M5 有几千行编译日志，M20 摘要只写了「构建失败」。模型看到 M20 后应按消息、文件或关键词找证据。M5 能否找到仍取决于保存范围和工具当时的截断情况。

**怎样区分查错分片和压缩造成的差异？** 固定 `sessionID`，用默认分片和显式 Actor ID 分别查历史。再核对模型实际请求的边界和投影。历史查询只少了子 Agent 消息，先看 `agent_id`。原行存在但模型收到占位摘要，要继续查边界和模型消息转换。

## 怎样验证

分页测试已覆盖同一时间戳按 ID 排序、分页返回顺序和 Parts 装载。重建测试则断言模型输入带 Checkpoint 内容，或带压缩摘要、文件清单及被保留的尾部。可以固定一个 message ID，分别在历史读取和模型请求中做断言，同一条消息在两种视图的表现可以不同。 [分页测试](../MiMo-Code/packages/cli/test/session/messages-pagination.test.ts#L139-L192) · [同时间戳排序](../MiMo-Code/packages/cli/test/session/messages-pagination.test.ts#L284-L302) · [模型输入测试](../MiMo-Code/packages/cli/test/session/rebuild-boundary-model-context.test.ts#L98-L179)
