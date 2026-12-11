# 06. MiMo Code 的上下文压缩与面试追问

[上一篇：MiMo Code 的三层记忆](04-mimo-code-memory.md)

## 90 秒口述答案

MiMo Code 的上下文管理有两个触发信号：上一轮 token 用量到了工作窗口的阈值，或者本轮请求已经被 Provider 拒绝。常规主会话优先尝试 Checkpoint 重建，用结构化任务状态和边界后的消息继续。Checkpoint 关闭、禁止写入或 writer 失败时，可以回退到真正的摘要压缩。子 Agent 有自己的压缩边界，用户也可以用 `/compact` 直接要求摘要。

摘要压缩先写一条带 `compaction` Part 的用户边界，然后让压缩模型根据边界前的有效历史生成续跑摘要。成功后，当前模型窗口变成摘要、近期文件清单、压缩期间到达并能装入预算的尾部消息，再加之后的新消息。原会话记录还能通过历史工具追查。Provider 已经报超限时，生成摘要前还会先缩减大型工具输出和内联媒体。如果连摘要都超限，带有效边界的路径会留下最小的历史回查指引，让续跑请求先缩下来。

## 1. 什么时候触发？

| 入口 | 源码判断 | 后续动作 |
| --- | --- | --- |
| 主动检测 | 以最近一次完成的 Assistant 用量比较阈值，优先用 `tokens.total`，缺少时加总普通输入、输出和缓存读写 | 主会话先尝试 Checkpoint 重建。普通子 Agent 创建自己的压缩边界 |
| Provider 报窗口超限 | 请求处理器返回 `overflow` | 同样优先重建，走摘要压缩时携带 `overflow: true`，做额外的输入瘦身 |
| 手动 `/compact` | TUI 调会话 summarize 接口，校验模型后创建 `auto: false` 的边界 | 会话循环执行摘要。应以投影写入成功为完成标准 |

自动判断优先使用模型的专用 input cap，否则用模型 context cap，再应用有效的 `compaction.max_context`。默认触发比例是工作窗口的 90%。例如窗口是 128,000 且没有额外设置，触发线是 115,200。这个比较使用已有用量，新上传的大文件仍可能让下一轮突增，所以运行时保留了 Provider 错误恢复路径。缓存读写可能减少价格或预填充延迟，仍然占用可见上下文。 [阈值计算](../MiMo-Code/packages/cli/src/session/overflow.ts#L34-L106) · [默认比例](../MiMo-Code/packages/cli/src/flag/flag.ts#L165-L167) · [主动触发](../MiMo-Code/packages/cli/src/session/prompt.ts#L5606-L5667) · [被动溢出](../MiMo-Code/packages/cli/src/session/prompt.ts#L6446-L6515) · [手动入口](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L575-L644)

**Checkpoint 和摘要压缩各保留什么？** Checkpoint writer 平时随阈值生成恢复点，重建时组合结构化任务状态、记忆和未覆盖消息。Compaction 则用模型从现有窗口生成可读摘要。可以用「恢复正在执行的工单」和「把旧轨迹压成一份交接说明」来说明两条路径的目标。重建插入失败但已有有效 checkpoint 时有单独的失败分支，不能笼统说任何重建失败都会降级成摘要。 [Checkpoint 笔记](04-mimo-code-memory.md) · [重建与等待](../MiMo-Code/packages/cli/src/session/prompt.ts#L1005-L1109) · [回退条件](../MiMo-Code/packages/cli/src/session/prompt.ts#L5683-L5724)

## 2. 摘要请求吃什么，下一轮看见什么？

1. **写边界。** `SessionCompaction.create` 生成合成用户消息和 `compaction` Part，记录是否自动、是否 Provider 超限、所属 Actor。循环识别边界后调用 `compaction.process`。摘要输入使用这个边界之前的有效历史，前一次压缩或 Checkpoint 已移出窗口的旧轨迹不会整段回灌。 [创建标记](../MiMo-Code/packages/cli/src/session/compaction.ts#L727-L763) · [循环分派](../MiMo-Code/packages/cli/src/session/prompt.ts#L5553-L5576) · [历史切片](../MiMo-Code/packages/cli/src/session/compaction.ts#L318-L354)
2. **生成交接摘要。** 代码把摘要指令放在有效历史末尾，建议保留目标、已完成与未完成工作、关键约束、发现和定位信息。若父会话有前缀快照，可复用其 system 和工具声明。普通路径继续用父模型，overflow 路径才会在配置有压缩专用模型时换模型，并缩减大型工具输出、把内联媒体置换为文本提示。 [摘要提示](../MiMo-Code/packages/cli/src/agent/prompt/compaction.txt#L1-L24) · [模型选择与输入转换](../MiMo-Code/packages/cli/src/session/compaction.ts#L380-L417) · [请求组装](../MiMo-Code/packages/cli/src/session/compaction.ts#L449-L477)
3. **保留压缩期间的新消息。** 摘要结束后重新读同一 Actor 的历史，以开始时的快照长度定位新增消息。尾部按用户消息分组，从最新组往前估算模型输入，整组纳入，默认上限 40,000 token。组内完成的工具结果估算超过 8,000 token 时，用带调用身份的占位信息代替正文。这个尾部针对摘要开始后新到的消息，旧历史主要由摘要表示。最新一组本身超预算时，尾部可能为空。 [默认常量](../MiMo-Code/packages/cli/src/session/compaction.ts#L53-L56) · [结果瘦身和整组估算](../MiMo-Code/packages/cli/src/session/compaction.ts#L158-L213) · [新增消息切片](../MiMo-Code/packages/cli/src/session/compaction.ts#L540-L551)
4. **落库并投影。** 边界保存投影版本、摘要与摘要消息 ID、触发原因、最多五个文件的操作清单，以及尾部范围和被缩减的 call ID。下一次构造模型消息时，按该投影重排摘要与尾部，再接上后续消息。摘要在会话记录里是 Assistant 产物，在模型输入里作为用户上下文传递。 [文件清单上限](../MiMo-Code/packages/cli/src/session/compaction.ts#L53-L56) · [投影写入](../MiMo-Code/packages/cli/src/session/compaction.ts#L594-L614) · [投影读取](../MiMo-Code/packages/cli/src/session/message-v2.ts#L772-L830) · [模型消息转换](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1127-L1136)

这里有两个不同的工具输出处理时机。工具第一次返回时，例如 Bash 可以把截断的全文保存在外部文件并附路径。压缩时，运行时也可以在当前消息视图里把已完成的大结果替换成占位符。需要旧参数或日志时，先按 Part 找当时保存的证据，必要时再沿全文路径读取。对于有副作用的工具调用，恢复时要核对执行状态再决定下一步。 [Bash 全文指针](../MiMo-Code/packages/cli/src/tool/bash.ts#L849-L876) · [历史回查](../MiMo-Code/packages/cli/src/history/service.ts#L329-L344)

## 3. 连压缩请求也失败怎么办？

带 `compaction` Part 的摘要流程再次收到窗口超限时，会保存最小恢复说明，给出 session ID 和源用户消息 ID，指引模型从 `history` 找片段。自动续跑时不会把导致溢出的大附件完整重放。若整轮没有可用摘要、提前失败或重复输出，代码会回滚合成边界和失败摘要。自动压缩成功后也会检查期间是否已有新的用户输入，以避免再加一条抢占性的「继续」指令。 [摘要失败与兜底](../MiMo-Code/packages/cli/src/session/compaction.ts#L479-L538) · [新用户输入判断](../MiMo-Code/packages/cli/src/session/compaction.ts#L552-L593) · [自动继续](../MiMo-Code/packages/cli/src/session/compaction.ts#L617-L668) · [异常清理](../MiMo-Code/packages/cli/src/session/compaction.ts#L682-L718)

## 大厂面试常怎么问？

下面是根据公开面经改写的问法。口述时先讲触发线、保留的信息和失败后如何继续，再落到数字与边界条件。

- **百度式追问：对话快超过窗口了，你会先压什么？** 我会先削减可回读的大工具输出，把源路径或调用 ID 留下，再整理已结束阶段的旧轨迹。当前目标、用户硬约束、尚待确认的结论与未完成项要能追溯。MiMo 里主会话还可以先使用已经准备好的 checkpoint 降低临界时的摘要成本。 [百度上下文压缩面经](https://mj.mianlingai.com/interview/baidu-ai-agent-developer-05-931706698258010112/)
- **腾讯式追问：工具返回很长，怎样防止压完就找不到证据？** 工具结果中保留关键字段和全文地址，模型需要原文时按范围回查。用工具名或特征文本搜索历史，再用命中的 Part ID 查详情。回调、审批或外部副作用也要保留已经执行的状态。 [腾讯长工具结果面经](https://mj.mianlingai.com/interview/tencent-marketing-backend-2916638/)
- **字节式追问：百轮会话压了几次，怎样知道 Agent 真能继续？** 在最早一轮埋一个硬约束，后续加入工具大输出和压缩期间的新指令。比较压缩前后的 token、首个续跑请求延迟、约束保留率、重复工具调用率与任务完成率。再模拟 Provider 溢出、无可用摘要和最新尾部超预算。MiMo 仓库已有整组尾部与超大结果占位测试。 [字节长会话面经](https://mj.mianlingai.com/interview/bytedance-agent-first-round-931893943342465024/) · [MiMo 投影测试](../MiMo-Code/packages/cli/test/session/compaction-projection.test.ts#L111-L151)

[下一篇：Codex 的上下文压缩原理](07-codex-context-compaction.md)
