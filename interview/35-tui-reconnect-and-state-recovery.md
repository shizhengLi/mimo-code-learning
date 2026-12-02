# 35. TUI 断开后，任务状态与事件如何继续处理？

> 对应 README 第 35 题。面试主题是执行生命周期、SSE 和状态恢复。

## 面试主问

TUI 流式显示「正在修改文件」，网络断开后，有些 token 永远没收到。任务是否继续？客户端重连时，如何确认结果以及有没有必要重新提交？

## 60–90 秒口述答案

已经被接纳的 turn 归服务端执行器管理，HTTP 响应或 SSE 连接只负责传输。源码里的断连测试会取消 `/message` 响应流，再放行模型，最后查询 receipt 和会话消息确认任务完成。显式取消要走会话的 abort 接口。TUI 内置订阅用全局 SSE，迭代结束会退避重连，但服务端每连接有容量上限，消费太慢可能丢增量，也不会给每个普通 SSE 连接补发历史。恢复界面时，异步提交用 receipt 查这次 turn 的状态，会话用消息 API 查已落库的内容。尚未持久化的流式增量要等后续写入，连上 SSE 本身只能继续接收新事件。

## 任务、推送和查询各走哪条路

1. **先判断 turn 是否已经接纳。** 同步 `/message` 的响应流结束只拆掉传输连接，已接纳工作继续执行。异步 `/prompt_async` 接纳后返回 202 和 `receiptId`，可查询对应会话的 receipt。用户要主动中止时会调用 `/abort`。断连后拿得到 receipt 时先查询，避免把原 prompt 再投递一次。 [同步响应](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L1257-L1278) · [异步 receipt](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L1281-L1368) · [显式取消](../MiMo-Code/packages/cli/src/server/routes/instance/session.ts#L502-L528)
2. **SSE 提供实时更新。** 内置 TUI 调 `sdk.global.event`。服务端订阅 GlobalBus，向每连接队列写入事件，定期发心跳。默认可缓冲一万条，满后丢最旧的项，断流时解绑。TUI 在流迭代结束后用指数退避再连接。实验性 workspaces 模式还有单独的同步启动调用。 [全局订阅](../MiMo-Code/packages/cli/src/server/routes/global.ts#L136-L149) · [连接队列及心跳](../MiMo-Code/packages/cli/src/server/routes/global.ts#L23-L81) · [队列溢出](../MiMo-Code/packages/cli/src/util/queue.ts#L21-L34)
3. **已提交状态可重查。** 同步事件通过投影更新数据库，再安排发布。能否把同步事件也写入日志取决于 workspaces 开关和 replay 分支。文本的 `PartDelta` 直接走总线，持久化内容和实时增量有各自的写入路径。TUI 已有会话读取逻辑，但常规 `sync(sessionID)` 会跳过已同步的会话。需要补状态时，要触发真正的重查。 [投影与发布](../MiMo-Code/packages/cli/src/sync/index.ts#L116-L166) · [实时增量](../MiMo-Code/packages/cli/src/session/session.ts#L1067-L1075) · [会话读取与缓存](../MiMo-Code/packages/cli/src/cli/cmd/tui/context/sync.tsx#L1006-L1050)

```ts
    for await (const event of events.stream) {
      if (ctrl.signal.aborted) break
      handleEvent(event)
    }

    if (timer) clearTimeout(timer)
    if (queue.length > 0) flush()
    attempt += 1
    if (abort.signal.aborted || ctrl.signal.aborted) break

    // Exponential backoff
    const backoff = Math.min(retryDelay * 2 ** (attempt - 1), maxRetryDelay)
    await new Promise((resolve) => setTimeout(resolve, backoff))
  }
})().catch(() => {})
```

[TUI 在流结束后的重连循环](../MiMo-Code/packages/cli/src/cli/cmd/tui/context/sdk.tsx#L96-L110)

## 面试官追问

**客户端重连时怎样补齐 UI？** 保存 `sessionID` 和收到了的 `receiptId`，恢复订阅并查询当前消息及执行状态。用消息 ID 和 part ID 对齐已有组件，已落库的完整内容可以替换缺了中间增量的显示。若查询时任务仍在运行，继续等后续更新并在完成后核对持久化结果。重查与实时事件交错时，要防止旧快照覆盖更新的状态。

**断开的是服务端进程怎么办？** 上面的例子只切了客户端连接。服务端重启还要核对 receipt、队列和 Runner 的恢复条件，及第三方操作是否已执行。已持久化的会话内容可作为排查依据，进程内仍在运行的调用需要另行确认。

## 怎样验证

先看断连回归如何控制模型释放时间。取消响应流后，测试等待已接纳的 turn 完成，核对取消 epoch 未变化、原消息仅一份且最终文本可查。再加一个慢速 SSE 客户端，令事件量超过设置的队列容量，同时查询会话，验证推送允许有缺口，已经落库的最终结果仍能从查询接口读到。 [断流回归](../MiMo-Code/packages/cli/test/server/session-prompt-busy.test.ts#L555-L582)
