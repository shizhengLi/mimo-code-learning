# 34. Goal 怎么判断「任务达成」，如何避免为了目标无限跑？

> 对应 README 第 34 题。面试主题是主会话停机门槛、模型验收和重入预算。

## 面试主问

Agent 说「测试都过了」，但你发现需求里有一项完全没实现。MiMo Code 的 Goal 怎么发现这种情况？评估器一直说「还没完成」会怎样？

## 60–90 秒口述答案

用户可以用 `/goal` 写明验收条件。主循环走到调用 Goal 门槛的收尾点时，会把主 Agent 的有效会话上下文和条件交给一次独立评估。评估给出是否达成、是否不可达以及原因。达成或不可达都会清掉 Goal 并允许停止。未达成时，运行时把缺口写进一条 synthetic 用户消息，让主循环接着处理。同一个 Goal 最多这样重入 12 次，第 13 次未达成会停止。评估只从会话看到证据，所以「旧测试通过」和「新需求通过」必须用不同的断言来证明。被错误处理分支捕获的评估失败也会允许停止，事件里会带错误标记。

## 从设置目标走到停机

1. **Goal 绑定会话 ID。** `/goal` 设置或清除条件，状态服务用 `condition` 保存目标、用 `react` 计重入，设置时重新计数，结果通过事件发布。 [命令处理](../MiMo-Code/packages/cli/src/session/prompt.ts#L6769-L6790) · [状态操作](../MiMo-Code/packages/cli/src/session/goal.ts#L111-L142)
2. **主循环准备评估输入。** `goalGate` 仅作用于主 Agent。它根据 `contextFrom`、`contextWatermark` 等条件取有效上下文，将 verdict 关联到被评估的最后一条 assistant 消息。评估用最近用户消息指定的模型，执行结构化输出调用。证据要先出现在会话里，评估调用没有工具步骤去重新跑测试。 [评估入口](../MiMo-Code/packages/cli/src/session/prompt.ts#L4665-L4693) · [模型评估](../MiMo-Code/packages/cli/src/session/goal.ts#L144-L235)
3. **评估结果控制是否重入。** 达成或不可达走清理分支，未达成则先增加计数，再决定继续还是清除。继续时，把原因放进一条合成消息，原任务使用的模型和工具配置仍随消息传入主循环。达到上限允许退出，最终事件保留未达成的 verdict。 [上限常量](../MiMo-Code/packages/cli/src/session/prompt.ts#L266-L275) · [收尾与重入](../MiMo-Code/packages/cli/src/session/prompt.ts#L4695-L4766)

```ts
const count = yield* goal.bumpReact(sessionID)
if (count > MAX_GOAL_REACT) {
  yield* slog.warn("goal hit MAX_GOAL_REACT cap; allowing stop", {
    sessionID,
    condition: active.condition,
    count,
  })
  yield* bus.publish(Goal.Event.Updated, {
    sessionID,
    goal: undefined,
    lastVerdict: { ...verdict, attempt: count, messageID: judgedMessageID },
  })
  yield* goal.clear(sessionID)
  return false
}
```

[未达成后的重入次数检查](../MiMo-Code/packages/cli/src/session/prompt.ts#L4717-L4731)

## 面试官追问

**测试过了，Goal 为什么还可能给出未达成？** 比如需求要导出备注列，且空值导出为空字符串。旧测试只验证能导出 CSV。我要补两项断言，分别验证表头和空值行，把失败的数据与断言写进会话。评估即可引用具体缺口，主循环收到原因后也知道补哪项。

**这里的 12 次能当作系统成本上限吗？** 这个数字限制单个 Goal 的重入次数。每次重入还可能经历多次模型调用和工具执行，预算评估应另外统计 token、时间和实际调用次数。

## 怎样验证

先读现有状态测试，核对 set、get、清除和计数。要覆盖停机逻辑，再用可控的评估结果依次喂给主循环，验收达成、不可达、捕获的评估错误、持续未达成四条路径。持续未达成时核对第 12 次仍添加合成消息，第 13 次清除且保留未达成原因。 [Goal 状态测试](../MiMo-Code/packages/cli/test/session/goal.test.ts#L41-L105)
