# 07. 模型有 128K 窗口，Agent 实际能用多少？

[返回目录](../README.md) · [06. 循环检测](06-loop-detection-and-recovery.md)

## 面试主问

模型目录写着 128,000 token。你怎么推导 MiMo 在什么时候启动上下文管理？如果命中的缓存 token 很多，窗口会晚一点满吗？

## 60–90 秒口述答案

MiMo 把窗口分为三个数。首先是从模型定义取的 `hard`，有专用输入上限时优先用它。其次是 `effective`，即应用有效的用户预算后的工作窗口。最后是 `usable`，它是会话在默认配置下以工作窗口乘 0.9 算出的触发线。比较时优先用上一轮 Assistant 的总用量。缺少有效总数时再加上归一化后的普通输入、输出、缓存读写。这些都可以影响触发，即使缓存读写有独立价格。这个比较属于主动上下文管理，真实请求是否被 Provider 接收还取决于本轮消息、工具、附件、模型输出限制等。新增一份大附件，上一轮低用量也无法替这次请求兜底。

## 源码怎么算

1. **模型硬上限。** `contextWindow` 用 `limit.input || limit.context` 取值。当 `limit.context === 0`，直接返回未知窗口，`isOverflow` 也不会做主动判断。 [窗口计算](../MiMo-Code/packages/cli/src/session/overflow.ts#L80-L106)
2. **工作窗口。** `compaction.max_context` 可写固定数量、百分比或按模型匹配的规则。低于等于保留量、达到或超过硬上限等值不会成为新的有效预算。专用输入上限存在时，保留量校验不会再额外加一次输出预算。有效工作窗口仍是一整个数，保留量没有直接参与最终乘法。 [预算和校验](../MiMo-Code/packages/cli/src/session/overflow.ts#L34-L72)
3. **触发线。** 默认比例是 `0.9`，使用 `Math.floor` 取整并以 `>=` 判断。显式关掉 `compaction.auto` 会关闭这里的自动判断。 [比例默认值](../MiMo-Code/packages/cli/src/flag/flag.ts#L165-L167) · [判断实现](../MiMo-Code/packages/cli/src/session/overflow.ts#L84-L106)

下面是实际的超阈值比较。 [源码](../MiMo-Code/packages/cli/src/session/overflow.ts#L99-L106)

```ts
export function isOverflow(input: { cfg: Config.Info; tokens: MessageV2.Assistant["tokens"]; model: Provider.Model }) {
  if (input.cfg.compaction?.auto === false) return false
  if (input.model.limit.context === 0) return false

  const count =
    input.tokens.total || input.tokens.input + input.tokens.output + input.tokens.cache.read + input.tokens.cache.write
  return count >= usable(input)
}
```

| 例子 | hard | effective | usable |
| --- | ---: | ---: | ---: |
| 目录声明 context 128,000，未设专用 input 或自定义预算 | 128,000 | 128,000 | 115,200 |
| 同一模型，设专用 input 100,000 | 100,000 | 100,000 | 90,000 |
| 专用 input 100,000，并配置合法的 80,000 工作预算 | 100,000 | 80,000 | 72,000 |

## 面试官追问

**缓存 token 到底加还是减？** 看统计字段的含义。当前 AI SDK 报告的 `inputTokens` 包含缓存部分。`Session.getUsage` 扣掉缓存读写后存为普通 `tokens.input`，同时单列缓存读写，用于分别计费。因此缺少 `total` 时，阈值比较会把两项加回。已有 `total` 时直接用，不会在它上面再加缓存。代码中归一化的 `output` 还扣除了单列的 reasoning，回退公式没有额外加 reasoning。做精确容量测量时要核对实际 Provider usage。 [用量归一化与计费字段](../MiMo-Code/packages/cli/src/session/session.ts#L430-L487)

**刚才只用 40,000，这次怎么仍被拒绝？** 主动路径取 `lastFinished.tokens`，它观测的是过去一次模型响应。下一次请求新加入的完整日志、工具定义和多模态附件可以让实际输入变大。面试时可以用「上一轮很短，用户刚上传大文件」说明统计阈值是预警，Provider 返回的窗口错误还需要独立处理。 [历史用量的调用点](../MiMo-Code/packages/cli/src/session/prompt.ts#L5606-L5629) · [Provider 溢出后的分支](../MiMo-Code/packages/cli/src/session/prompt.ts#L6446-L6476)

## 怎样验证

用默认比例时，把同一个模型的总用量放在触发线前后各测一次。再去掉 `total`，让普通输入保持不变，只让缓存读或写跨过阈值。仓库还覆盖了配置保留量不会直接下调触发线，以及低预算按比例缩放的分支。 [缓存读写测试](../MiMo-Code/packages/cli/test/session/overflow.test.ts#L45-L78) · [比例计算测试](../MiMo-Code/packages/cli/test/session/overflow.test.ts#L475-L522) · [工作窗口测试](../MiMo-Code/packages/cli/test/session/overflow.test.ts#L533-L592)
