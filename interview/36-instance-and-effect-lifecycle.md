# 36. 为什么服务端同一份代码，还要考虑实例与 Effect 的生命周期？

> 对应 README 第 36 题。面试主题是多项目服务的状态隔离、资源所有权和退出顺序。

## 面试主问

同一个服务进程打开仓库 A 和 B。A 的请求结束时，后台 Agent 还在运行，用户又刷新了配置。目录状态、后台执行和 HTTP 监听器应由谁负责释放？

## 60–90 秒口述答案

我会把生命周期讲成三个范围。进程级由 `AppRuntime` 装配服务。目录级由 `Instance` 按解析后的目录复用实例，Effect 服务再用 `InstanceState` 缓存每目录状态和关联资源。请求出栈会减少请求计数，后台 Runner 有独立的执行占用，只有相关计数归零，待处理的实例清理才会开始。网络层通过 Adapter 停 HTTP 监听，目录资源则走自己的失效和 finalizer。最容易出错的是同一进程里回调从 B 的异步上下文触发，但实际属于 A。MiMo Code 优先用 Effect fiber 上的 `InstanceRef`，再回退到请求上下文。验证时，我会让 A 在后台保持活跃，先刷新 A，然后检查 B 还能读取自己的状态，最后放行 A，确认它的资源只释放一次。

## 从请求上下文走到资源释放

1. **同目录复用初始化。** `Instance.provide` 先解析目录，再进入计数门。缓存放的是初始化 Promise，所以同目录并发请求可共用一次初始化。调用方可以带 `expected` 校验所用实例，避免旧上下文拿到重载后的实例。请求离开时在 `finally` 归还计数。 [请求与实例缓存](../MiMo-Code/packages/cli/src/project/instance.ts#L173-L201)
2. **后台执行持有单独的占用。** Runner 启动时调用 `Instance.claim`，返回幂等释放函数。需要清理时，调度检查 requests、executions 和 closing，等目录没有使用者再启动 disposer。异步 HTTP 已经返回的场景也能保护后台工作。 [清理门槛](../MiMo-Code/packages/cli/src/project/instance.ts#L43-L67) · [执行占用](../MiMo-Code/packages/cli/src/project/instance.ts#L214-L225) · [Runner 绑定](../MiMo-Code/packages/cli/src/session/run-state.ts#L95-L107)
3. **Effect 图与目录级资源分别管理。** AppLayer 把有状态服务装入共享的 `ManagedRuntime`。`InstanceState` 用目录取带 Scope 的缓存，目录销毁时失效对应项。初始化运行在缓存项的 Scope 中，所以即使第一个等待者取消，其他等待者仍可得到这次初始化的结果。 [应用服务装配](../MiMo-Code/packages/cli/src/effect/app-runtime.ts#L118-L149) · [目录状态与 Scope](../MiMo-Code/packages/cli/src/effect/instance-state.ts#L39-L83)
4. **监听器停机有独立入口。** Hono 路由经 Adapter 进入 Bun 或 Node 的监听实现。接口返回实际端口和 `stop`，Node 侧复用关闭 Promise，Bun 侧调用 `server.stop(close)`。验证进程退出时，需要分别检查监听器、目录资源和应用 Runtime 所持有的资源。 [Adapter 接口](../MiMo-Code/packages/cli/src/server/adapter.ts#L9-L21) · [Node](../MiMo-Code/packages/cli/src/server/adapter.node.ts#L40-L63) · [Bun](../MiMo-Code/packages/cli/src/server/adapter.bun.ts#L24-L37)

```ts
export const bind = <F extends (...args: any[]) => any>(fn: F): F => {
  const fiber = Fiber.getCurrent()
  const ctx = fiber ? Context.getReferenceUnsafe(fiber.context, InstanceRef) : undefined
  // Match context's precedence: resumed fibers can run under another instance's ALS.
  if (ctx) return ((...args: any[]) => Instance.restore(ctx, () => fn(...args))) as F
  try {
    return Instance.bind(fn)
  } catch (err) {
    if (!(err instanceof LocalContext.NotFound)) throw err
  }
  return fn
}

export const context = Effect.gen(function* () {
  return (yield* InstanceRef) ?? Instance.current
})
```

[Effect 回调的实例上下文选择](../MiMo-Code/packages/cli/src/effect/instance-state.ts#L16-L31)

## 面试官追问

**为什么不用一个全局变量记录当前仓库？** 两个请求的异步操作可以交错，后一个请求会覆盖前一个请求的目录。这里请求上下文由 AsyncLocalStorage传递，Effect 执行再以 fiber 上的实例引用为准。测试可以故意让两者指向不同目录，检查消息和事件最终归到哪里。 [跨实例事件回归](../MiMo-Code/packages/cli/test/effect/instance-state.test.ts#L75-L153)

**怎样抓到子进程泄漏？** 在测试环境给 A 和 B 各起一个受管进程，记下 PID 和 finalizer 次数。A 持有执行占用时发起刷新，确认仍能工作。释放占用后，等 A 的 finalizer 完成，核对对应 PID 已退出、B 仍可用。单独关监听器，再验证新连接已被拒绝。

## 怎样验证

先读逐目录隔离、重载失效和 detached Runner 的回归。并发测试用屏障固定顺序，分别观察 A 的释放、B 的读写、A 重载后新一代状态，记录每一代初始化和清理次数。 [目录隔离与重载](../MiMo-Code/packages/cli/test/effect/instance-state.test.ts#L239-L289) · [后台 Runner 占用](../MiMo-Code/packages/cli/test/project/instance-dispose.test.ts#L120-L151)
