# 32. 子任务该换小模型吗？

> 对应 README 第 32 题。面试主题是路由配置、降级与任务集评测。

## 面试主问

一个代码 Agent 要做检索摘要、代码修改和结果验证。MiMo Code 的 Workflow 怎样给子 Agent 选模型？你怎么证明换小模型能节约成本？

## 60–90 秒口述答案

Workflow 脚本在 `agent()` 上可以传模型引用。填 `provider/model` 就查具体模型，填组名就查配置的默认成员。省略引用时，子 Agent 继承本次工作流模型。引用拼错时，解析失败会退回运行默认模型，同一个引用每次运行只告警一次。这里有个容易踩的坑，没配置的内置 `lite` 会走 Provider 的默认模型，名字本身并不保证调用便宜。我会先记录真正调用的模型 ID，再用同一批任务比较完成率、延迟和总成本。摘要看事实保留，改代码看测试和改动范围，验证先以确定性检查为准，模型负责解释和归纳证据。

## 子 Agent 用哪个模型

1. **目录负责让模型可查。** 目录实现决定使用哪份实体集合，再给共有条目补字段。显式目录损坏有单独的失败分支，缺少缓存也有单独的回退。MiMo 家族映射处理区域入口、Provider 凭据 ID 与默认 URL。工具或附件是否适用要再查能力注册表。 [模型目录合并](../MiMo-Code/packages/cli/src/provider/models-catalog.ts#L25-L44) · [目录加载](../MiMo-Code/packages/cli/src/provider/models-catalog.ts#L73-L101) · [家族路由](../MiMo-Code/packages/cli/src/provider/xiaomi-family.ts#L6-L35)
2. **Provider 解析具体引用。** `resolveModelRef` 支持字面量和模型组。提供 `contextProviderID` 的调用方可以优先匹配同一个 Provider 的可用成员。Workflow 调用未传这个参数，因此这里按组默认成员取模型。未配置的 `ultra`、`standard`、`lite` 共用默认模型兜底。 [引用解析](../MiMo-Code/packages/cli/src/provider/provider.ts#L1865-L1904) · [Workflow 解析与降级](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L347-L379)
3. **先判断恢复能否复用，实际启动时才解析模型。** 日志键用脚本传入的原始 `o.model`。例如上次用 `lite` 完成了摘要，中途改了该组的默认成员，恢复时旧摘要仍可能命中；新启动的节点才使用当时能解析到的配置。 [日志键与命中分支](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1080-L1098) · [子 Agent 启动](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1119-L1129)

```ts
const def = typeof group === "string" ? group : group.default
const members = typeof group === "string" ? [group] : (group.models ?? [group.default])

// Provider-aware: prefer a member on the caller's provider.
if (contextProviderID) {
  for (const member of members) {
    const parsed = parseModel(member)
    if (parsed.providerID !== contextProviderID) continue
    const resolved = yield* getModel(parsed.providerID, parsed.modelID).pipe(Effect.exit)
    if (resolved._tag === "Success") return resolved.value
  }
}

// Fall back to the group default.
const parsedDefault = parseModel(def)
return yield* getModel(parsedDefault.providerID, parsedDefault.modelID)
```

[模型组成员选择源码](../MiMo-Code/packages/cli/src/provider/provider.ts#L1888-L1903)

## 面试官追问

**小模型一次便宜一半，整体也会便宜一半吗？** 要计入多轮调用、重试和升级后的模型调用。固定仓库快照、任务集、工具权限和预算，分别跑默认模型组和分任务模型组。按同一个验收标准报告通过率、P95 延迟、每题总成本，以及每个通过任务的平均成本。这个评测是面试里可以提出的方案，源码里的 Workflow 路由负责解析配置和兜底。

**摘要、编辑、验证各看什么指标？** 摘要核对事实、引用和遗漏，编辑跑隐藏测试并检查无关文件改动，验证先运行预设检查，再测模型能否引用失败证据并提出正确归因。把改错一处和漏报一个真实缺陷的成本预先写进任务评分。

## 怎样验证

先读路由测试里的两个分支，内置 `lite` 和未知组名都可以完成工作流。要测实际命中模型，再给组默认值和运行默认值配不同的假上游模型 ID，检查每次 spawn 发送的 ID 和降级日志。评测时把恢复复用与重新调用分别统计，避免把复用结果当成新模型的效果。 [现有模型路由测试](../MiMo-Code/packages/cli/test/workflow/model-routing.test.ts#L17-L67)
