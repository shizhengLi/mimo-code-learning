# 37. 怎么证明一次改动让 Agent 更能完成任务？

> 对应 README 第 37 题。面试主题是机制回归、任务级验收和因果归因。

## 面试主问

你修了 Agent 在长会话里超出上下文后停住的问题。PR 的回归测试已绿，怎么证明更大比例的修 Bug 任务真的能完成？

## 60–90 秒口述答案

我会先用可控模型输出证明溢出进入预期分支。仓库里的 Processor 回归用假上游返回 100 个输入 token，把上下文设得更小，断言返回 `overflow`，同时保留文本和 `step-finish`。它检查了进入恢复分支前的状态。再做整任务评测，给旧版和新版相同的长会话前缀、仓库提交、模型、工具权限与时间预算，跑同一批修复任务。用隐藏测试、允许变更范围和回归测试判定成功，再记录轮数、成本和超时率。失败时落一份轨迹，确认是恢复没有发生、恢复后漏了约束，还是最后代码本身有错。模型和运行时如果同时换了，就做两组模型分别跑新旧运行时，观察两项改动各自和共同的影响。

## 源码里已有的三种证据

1. **用确定性测试钉住机制。** `processor-effect.test.ts` 控制上游用量和模型窗口，稳定触发溢出。断言 Processor 的返回值与已持久化的 part，可以定位控制流或写入回归。整轮是否重新构建上下文、是否最终修好了 Bug，需要额外的循环与任务验收。 [溢出回归](../MiMo-Code/packages/cli/test/session/processor-effect.test.ts#L551-L595)
2. **用真实模型测试覆盖组件接缝。** `verify-wow.test.ts` 默认跳过真实调用，启用后检查父 Workflow 调用两个保存的子 Workflow、经共享文件传递分类产物并并行分发。断言同时覆盖运行状态、输出计数和文件可见性。这个用例的子任务只要求回复短文本，代码迁移还得由编译、测试和 diff 验收。 [开关和编排](../MiMo-Code/packages/cli/test/workflow/verify-wow.test.ts#L25-L100) · [运行后断言](../MiMo-Code/packages/cli/test/workflow/verify-wow.test.ts#L120-L138)
3. **用轨迹给失败归因。** `serializeTrajectoryMessages` 保留传入消息及 part 的字段，调用方负责传对范围。评测落盘时可取模型实际看到的窗口，同时记录每步用量、工具结果和最终 diff。做不到固定模型输出时，轨迹仍能帮助复查哪一步丢了约束。 [轨迹序列化](../MiMo-Code/packages/cli/src/session/trajectory.ts#L65-L87) · [用量与变更记录](../MiMo-Code/packages/cli/src/session/processor.ts#L748-L790)

```ts
const parts = MessageV2.parts(msg.id)

expect(value).toBe("overflow")
expect(parts.some((part) => part.type === "text" && part.text === "after")).toBe(true)
expect(parts.some((part) => part.type === "step-finish")).toBe(true)
```

[Processor 回归的三个断言](../MiMo-Code/packages/cli/test/session/processor-effect.test.ts#L587-L591)

## 面试官追问

**如何防止靠增加预算刷成功率？** 为同一任务固定超时、可用工具和成本预算，超时与超预算都计为失败。按配对任务统计通过率及变化区间，同时报告每个通过任务的平均成本。给任务多跑几次，减少一次模型采样对结论的影响。

**成功率没变，怎么判断这次优化有没有价值？** 按是否触发溢出分组，比较溢出后的恢复成功率、约束保留和剩余调用次数，再用全量任务检查回归。比如新版长任务恢复更多，短任务却多了一次无需执行的压缩，两边的数据都应纳入结论。

## 怎样验证

给任务集准备一个可复现 Bug 和几份固定长会话前缀。前缀里加入一个必须保留的不变量，例如「旧字段映射保持兼容」。对照运行后同时核对 Bug 修复、兼容性、无关文件以及调用开销。给每次失败标一个可复查的主因，并保留对应断言和源码位置。
