# 29. 权限审批、工具门控、沙箱解决的是同一个问题吗？

[返回目录](../README.md) · [28. Skills、MCP 与插件](28-skills-mcp-and-plugins.md)

## 面试主问

一个后台 Workflow 想发起文件操作，同时模型给出了多个工具调用。经过权限批准以后，是否就能并发执行？脚本隔离又由谁保证？

## 60–90 秒口述答案

这三个是独立的判断。权限回答具体动作能不能做，MiMo 按权限名和目标模式匹配规则，需要确认时再看已有授权、父会话授权和调用是否可交互。没有交互者且仍需批准时会立即拒绝。工具门控回答同一模型步骤的执行顺序，兼容的只读工具可并行，写类操作需要排队。沙箱回答代码能接触什么。MiMo 的 Workflow 脚本运行在 QuickJS，宿主只注入选定的函数并设置资源限制，宿主函数本身仍需定义边界。Codex 的命令执行源码也能看到审批和进程沙箱选择分开的结构，但它隔离的是另一类执行单元。

## 三层判断看什么

| 层 | MiMo 实现 | 失败时观察什么 |
| --- | --- | --- |
| 权限规则与审批 | `evaluate` 匹配最后一条命中规则。Permission 服务先对规则做 deny 检查，再看可用批准和是否需要交互 | 拒绝原因、是否出现审批事件、是否执行实际工具 |
| 同批工具门控 | 每个 Assistant 步骤的 ToolGate 管理只读兼容性、并行与失败后待执行项 | 哪些调用已进入执行，哪些仍排队或被取消 |
| Workflow 沙箱 | QuickJS 执行脚本，配置内存、时限及宿主接口注入 | 脚本能访问哪些接口，宿主接口运行范围和资源限制 |

[规则匹配](../MiMo-Code/packages/cli/src/permission/evaluate.ts#L9-L15) · [规则和批准顺序](../MiMo-Code/packages/cli/src/permission/index.ts#L240-L276) · [门控](../MiMo-Code/packages/cli/src/tool/gate.ts#L1-L37) · [QuickJS 运行时](../MiMo-Code/packages/cli/src/workflow/sandbox.ts#L107-L159) · [宿主函数桥接](../MiMo-Code/packages/cli/src/workflow/sandbox.ts#L297-L329)

最后匹配规则只发生在传入的规则集合内。Permission 服务先评估当前规则集，再在补足授权时评估批准或父授权。父授权覆盖每个请求模式时才可能通过，而且显式 deny 仍优先。非交互且需要审批时直接返回 `DeniedError`。 [父授权检查](../MiMo-Code/packages/cli/src/permission/index.ts#L299-L333) · [源码](../MiMo-Code/packages/cli/src/permission/index.ts#L339-L345)

```ts
if (needsAsk && input.interactive === false) {
  return yield* new DeniedError({
    ruleset: ruleset.filter((rule) => Wildcard.match(request.permission, rule.permission)),
  })
}

if (!needsAsk) return
```

## 从后台 Workflow 追到宿主

启动时可以预询问 manifest 声明的权限。后台调用或嵌套执行走非交互路径。预询问失败被记录，Workflow 能继续，由依赖该能力的步骤决定失败或改走其他路径。QuickJS 里的文件操作经过宿主文件 hooks，路径检查是局部的应用级边界。独立 Actor 的工具执行还要查 Actor 自身权限。 [启动交互属性](../MiMo-Code/packages/cli/src/tool/workflow.ts#L187-L213) · [manifest 声明处理](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L739-L783) · [文件 hooks](../MiMo-Code/packages/cli/src/workflow/workspace.ts#L19-L44)

## 面试官追问

**Codex 的沙箱与这里有什么区别？** 在 Codex 公开提交 `a3bca8a` 中，工具 orchestrator 先处理命令批准要求，再决定初次执行使用的进程沙箱。批准判定与 sandbox backend 选择在不同分支。MiMo 这篇讲的 QuickJS 机制约束的是 Workflow guest 脚本，宿主代码和执行的命令要沿各自入口分析。对照时先说权限控制的对象，再说实际执行单元。 [Codex 审批分支](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/orchestrator.rs#L187-L219) · [Codex 沙箱选择](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/orchestrator.rs#L301-L325)

**父会话有批准，能否直接扩大到整个项目？** 要用原操作类型和请求模式判断匹配范围。以子 Agent 读两个目录为例，一个落在既有授权内，另一个没有授权。非交互场景下，可以检查未满足的请求是否立即拒绝、没有产生等待事件，也没有执行目标操作。 [父授权测试](../MiMo-Code/packages/cli/test/permission/inherit.test.ts#L80-L125)

## 怎样验证

Manifest 测试对比可交互与不可交互的启动，前者产生审批事件，后者在缺少授权时返回且不会挂住。沙箱测试另检查宿主全局对象不可直接访问、guest 时间限制生效。测试报告应分别记录审批结果、工具是否执行和 guest 可见能力。 [Manifest 权限测试](../MiMo-Code/packages/cli/test/workflow/manifest-permission.test.ts#L37) · [Sandbox 用例](../MiMo-Code/packages/cli/test/workflow/sandbox.test.ts#L97)
