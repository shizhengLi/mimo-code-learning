# 16. 自动提炼记忆，如何防止把一次性猜测当成长期事实？

[返回目录](../README.md) · [15. 长期记忆检索](15-long-term-memory-search.md)

## 面试主问

用户昨天说「这次先用 npm」，今天在另一个会话说「项目默认用 Bun」。如果后台 Agent 自动整理记忆，怎样避免把临时要求升级成项目规范？

## 60–90 秒口述答案

MiMo 的 Auto Dream 是随会话执行触发的后台整理。顶层会话进入第一步时，运行时检查是否允许写记忆、是否显式开启 Dream，再按最近整理会话和时间间隔判断。触发后创建单独会话，以 dream 角色读取记忆与原始轨迹。角色提示要求用明确用户声明、设计决定或跨会话证据确认事实，保留来源，删掉被较新证据推翻的条目。代码能控制触发和文件写入范围，事实是否可靠仍由模型根据证据判断。我的设计会把「这次」保留在会话范围，把有证据的项目默认值写入项目记忆，然后再测下一轮 Agent 会不会采纳正确规则。

## 从触发到索引

1. **触发是机会式检查。** 主循环在 `step === 1` 且没有父 Session 时做判断。默认整理间隔 7 天，另有 10 秒进程内检查间隔。判断读取名为 `Auto Dream` 的最近会话时间，首次则参考最早顶层会话。这些 SQL 条件没有按项目 ID 过滤，也没有记录上次是否整理成功。要诊断频率，需要把会话创建时间和实际执行结果分开看。 [主循环调用点](../MiMo-Code/packages/cli/src/session/prompt.ts#L5489-L5515) · [调度常量与查询](../MiMo-Code/packages/cli/src/session/auto-dream.ts#L8-L13) · [最近运行与首次触发](../MiMo-Code/packages/cli/src/session/auto-dream.ts#L45-L100)
2. **整理在独立会话运行。** AppRuntime 创建 `Auto Dream` Session，使用触发方用户消息的模型引用，以 `source: "hook"` 提交给隐藏的 `dream` 角色。调用方记录异步失败，普通请求不用等本次整理结果。 [后台会话](../MiMo-Code/packages/cli/src/session/prompt.ts#L5493-L5515) · [角色配置](../MiMo-Code/packages/cli/src/agent/agent.ts#L350-L388)
3. **写入约束和内容审核各司其职。** `write`、`edit` 等文件工具通过写入门控检查目录和记忆归属。角色提示要求先用原始轨迹核实候选，再合并重复、标明日期与来源、处理过时结论。Markdown 写入后，记忆索引的对账路径会观察文件变更。索引同步能反映文件更新，内容是否真实要回到证据验证。 [角色写入边界](../MiMo-Code/packages/cli/src/tool/memory-path-guard.ts#L23-L56) · [证据和合并规则](../MiMo-Code/packages/cli/src/agent/prompt/dream.txt#L98-L144) · [索引对账](../MiMo-Code/packages/cli/src/memory/service.ts#L54-L66)

写入开关在更新进程内检查时间之前生效。 [源码](../MiMo-Code/packages/cli/src/session/auto-dream.ts#L110-L121)

```ts
export function shouldAutoDream(cfg: Config.Info) {
  // Memory writing off → the consolidation pass that rewrites project memory
  // must not run either.
  if (!isMemoryWriteEnabled(cfg)) return Effect.succeed(false)
  const enabled = cfg.dream?.auto === true
  if (!enabled) return Effect.succeed(false)
  const now = Date.now()
  if (now - lastDreamSpawnTime < MIN_SPAWN_GAP_MS) return Effect.succeed(false)
  lastDreamSpawnTime = now
  const intervalDays = cfg.dream?.interval_days ?? DEFAULT_DREAM_INTERVAL_DAYS
  return shouldAutoRun({ enabled, intervalDays, title: AUTO_DREAM_TITLE, label: "dream" })
}
```

## 面试官追问

**怎么处理相反的偏好？** 我会先找陈述的作用域、时间和证据。「这次用 npm」只覆盖当前任务。「此项目默认用 Bun」才是项目级候选。若两条都明确是项目默认值，就结合更新的声明、当前锁文件和 CI 验证是否真的改了约定。可以保留旧决定作为带日期的历史，给未来 Agent 的当前规则只应保留有效结论。

**为什么不能把出现在三次会话中的说法都当事实？** 三次复述可能都源于同一个错误摘要。角色提示把重复证据列为可提升条件之一，但可靠性取决于原始证据是否相互独立。面试设计题里，我会要求至少一种独立来源，例如用户确认、当前配置或通过的测试，并将不可验证内容标成待确认。 [角色提示的验证与标注](../MiMo-Code/packages/cli/src/agent/prompt/dream.txt#L129-L144)

## 怎样验证

已有测试覆盖显式启用 Dream 但关闭记忆写入时，触发仍被拒绝。内容质量可另做场景评测。准备两段带时间和来源的相反陈述，断言整理后项目记忆没有把一次性要求写成常规规则，再启动新会话验证它是否选择正确命令。门控测试和行为评测回答的是不同问题。 [写入门控测试](../MiMo-Code/packages/cli/test/session/auto-dream-memory-write.test.ts#L55-L83)
