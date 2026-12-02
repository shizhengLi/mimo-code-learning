# 02. 模型说「完成了」，Agent 凭什么结束？

[返回目录](../README.md) · [01. 架构入口](01-architecture.md)

## 面试主问

模型发出一次读文件调用，然后 Provider 返回 `finish=stop`。这一轮是否结束？如果同一条消息里既有工具结果，又有完整答案呢？

## 60–90 秒口述答案

我会先把模型响应结束、会话轮次结束和任务验收分开。MiMo 收到用户输入后，由 `SessionPrompt.runLoop` 组织模型调用，`SessionProcessor` 更新 Assistant 消息和各个 Part。运行时再结合 finish reason、客户端工具状态和真实文本判断该继续还是退出。比如有本地工具仍在 `pending` 或 `running`，即使快照里有文本且 finish 是 `stop`，分类也会继续。工具已完成但还没有终答，循环也会继续，让下一次模型调用读到结果。工具已经完成、消息有终止标记和真实终答时，分类允许结束。至于修复目标真的达成没有，要看测试或其他验收证据；文本回答本身只够说明运行时可以结束这一轮。

## 关键源码

`preparePrompt` 先创建用户消息，有可用 Inbox 且请求符合条件时登记回执。执行进入 `runLoop` 后会读当前轮最近的 User、Assistant 及 Assistant 的 Parts。循环既会检查已有 Assistant，也会在本次流处理后再次分类。真正的判断集中在 `classifyAssistantStep`，调用方再决定退出、继续、提示模型重试或处理错误。 [请求准备](../MiMo-Code/packages/cli/src/session/prompt.ts#L3822-L3873) · [已有消息分类](../MiMo-Code/packages/cli/src/session/prompt.ts#L5423-L5488) · [处理流后的分类](../MiMo-Code/packages/cli/src/session/prompt.ts#L6377-L6445) · [分类函数](../MiMo-Code/packages/cli/src/session/classify.ts#L48-L153)

先看客户端工具分支的两条提前返回。 [源码](../MiMo-Code/packages/cli/src/session/classify.ts#L84-L87)

```ts
const terminalFinish = assistant.finish === "stop" || assistant.finish === "other"
if (inFlight) return { type: "continue" }
if (clientTools.some((part) => part.state.status !== "error") && !(terminalFinish && hasFinalText))
  return { type: "continue" }
```

下面的表只讨论分类器，输入假设属于当前用户轮次。

| Assistant 消息的可观察状态 | 分类 | 原因 |
| --- | --- | --- |
| `stop`、有可见文字、本地工具仍在 `pending` 或 `running` | `continue` | 未结算的客户端工具优先 |
| `stop`、本地工具已 `completed`、没有可见终答 | `continue` | 下一次模型调用仍应消费工具结果 |
| `stop`、本地工具已 `completed`、有可见终答 | `final` | 已结算的工具与终答可以出现在同一条 Assistant 消息 |
| `stop`、只有 Provider 执行的工具、没有文本或推理 | `invalid` | Provider 执行的 Tool Part 不计入客户端工具分支，随后命中空输出 |
| `content-filter`、没有优先处理的本地工具 | `filtered` | 外层循环走过滤处理 |
| `stop`、没有本地工具和可见文本、只有非空 reasoning | `final` | 当前分类器也接受这种完成形态 |

「可见终答」在工具分支有具体含义。分类器要求文本非空，且没有标记为 `synthetic` 或 `ignored`。检查已有 Assistant 时还会看它是不是早于当前 User，旧轮的结果不能直接为新轮划句号。 [工具优先级](../MiMo-Code/packages/cli/src/session/classify.ts#L58-L87) · [旧轮、过滤与空输出](../MiMo-Code/packages/cli/src/session/classify.ts#L120-L153)

## 用一条请求推演

假设用户说「找到订单导出的列定义并告诉我漏了哪列」。模型先调用 `read`，结果显示配置文件缺少「备注」。这次响应如果标成 `stop` 但没输出结论，工具结果已落盘，分类为 `continue`。后续请求带着这条观察，模型输出「缺少备注列，定义在导出字段配置中」，如果该步有终止标记，循环才有条件收尾。这个例子也解释了为什么具体实现要看 Tool Part，而不能只看模型的 finish 字段。

## 面试官追问

**检测到工具结果以后，为什么不能只查 `completed`？** 同一条 Assistant 可能同时携带已完成的工具和答案。只查工具是否存在会把已经结束的消息再次送进循环。回归测试对这两种输入只改一项，有终答时应为 `final`，无终答时应为 `continue`。 [终答存在的测试](../MiMo-Code/packages/cli/test/session/classify.test.ts#L387-L416) · [缺少终答的测试](../MiMo-Code/packages/cli/test/session/classify.test.ts#L417-L441)

**如果工具已经完成，流随后超时了呢？** 在失败恢复路径，用户未取消、错误可重试、有已完成工具且没有仍在途的工具时，处理器可以保留工具结果，从历史进入下一次采样。若已有终止标记和终答，后续传输错误不能触发同样的恢复。这里能区分「再问一次模型」和「重放上一轮并再执行一次工具」，详见第 05 篇。 [恢复判断](../MiMo-Code/packages/cli/src/session/processor.ts#L90-L117) · [恢复分支测试](../MiMo-Code/packages/cli/test/session/auto-resume-after-tools.test.ts)

## 怎样验证

从 `classify.test.ts` 的三组输入开始，固定 `finish=stop`，依次对比「工具完成且有终答」「工具完成且无终答」「工具仍在途且有终答」。预期分别是 `final`、`continue`、`continue`。要测集成行为，还要记录下一次模型请求是否真的带上上一轮工具结果。分类器单测只能验证第一个决策。 [三个分类用例](../MiMo-Code/packages/cli/test/session/classify.test.ts#L387-L467)
