# 30. 模型读到仓库文件里的指令，运行时靠什么限制副作用？

[返回目录](../README.md) · [29. 审批、门控与沙箱](29-approval-gate-and-sandbox.md)

## 面试主问

用户只让 Agent 读取并解释一个模块，但仓库里的文档提到下一步要修改配置。运行时在哪些地方控制「读到要求」之后可能发起的写入？

## 60–90 秒口述答案

先区分文件内容进入模型和程序授权。MiMo 的 TUI 有启动目录信任确认，主要决定是否继续打开工作区。真正的读写动作还要过工具侧规则。read 会检查目标目录与 read 权限，再返回内容。write 和 edit 另外经过目录边界、记忆写入规则和普通编辑审批。模型从仓库看到的文字可以影响下一步建议，字面上写「同意执行」也还是文件数据。要验证只读约束，我会用测试配置对写类能力和外部目录明确拒绝，同时跑一个合成读取场景，断言读取成功，越权动作失败，而且目标文件内容未变化。

## 顺着文件读写走代码

1. **工作区信任是 TUI 启动判断。** `checkTrust` 把 home 和文件系统根当作特殊危险目录，其余查持久化信任列表。TUI 可在进入会话前提示，拒绝就返回。这和发起某个 `read`、`edit` 时的权限决定是两个入口。 [信任分类](../MiMo-Code/packages/cli/src/project/workspace-trust.ts#L23-L54) · [启动确认](../MiMo-Code/packages/cli/src/cli/cmd/tui/thread.ts#L235-L246)
2. **read 有目标范围和动作检查。** 工具先解析目标并获取必要的文件状态，随后检查外部目录及 `read` 权限，再读出数据。普通外部目标会触发 `external_directory`，其模式按目标目录生成。应用管理的记忆和 worktree 有各自的处理分支。写入由独立工具来决定。 [外部范围判断](../MiMo-Code/packages/cli/src/tool/external-directory.ts#L21-L65) · [源码](../MiMo-Code/packages/cli/src/tool/read.ts#L135-L145)

```ts
yield* assertExternalDirectoryEffect(ctx, filepath, {
  bypass: Boolean(ctx.extra?.["bypassCwdCheck"]),
  kind: stat?.type === "Directory" ? "directory" : "file",
})

yield* ctx.ask({
  permission: "read",
  patterns: [filepath],
  always: ["*"],
  metadata: {},
})
```

3. **write 和 edit 走自己的权限路径。** `assertWriteAllowed` 组合外部目录检查、系统 Agent 写入约束与记忆范围判断。普通工作区文件随后会请求 `edit` 权限，再进入实际写入。受管理的记忆文件有专门的门控，检查这种路径时需要看对应策略，不能只观察普通 edit 询问。 [写入门控](../MiMo-Code/packages/cli/src/tool/external-directory.ts#L102-L141) · [普通 edit 询问](../MiMo-Code/packages/cli/src/tool/external-directory.ts#L155-L168) · [write 写入点](../MiMo-Code/packages/cli/src/tool/write.ts#L33-L50)

## 面试官追问

**只在用户消息里写「只读」，够做防护验收吗？** 如果预期是程序必须阻止写入，测试需要在运行时配置实际的只读能力，并覆盖暴露给角色的写入入口。文件内文字、工具可见性和权限是独立观察点。只断言模型最后拒绝修改无法证明工具侧真的拦住了写入。可以直接调用测试夹具中的一个写工具，检查权限拒绝和原内容，另从正常模型路径验证预期可见性。

**工作区信任已通过，为什么还要外部目录审批？** 入口信任只说明用户接受在指定目录打开会话。一次申请读取的目标可能超出当前工作区，工具还要按目标做判断。对于 CLI、服务端和子 Agent，需要逐条核对各入口真正调用的检查。 [外部目录检查](../MiMo-Code/packages/cli/src/tool/external-directory.ts#L21-L65) · [权限匹配](../MiMo-Code/packages/cli/src/permission/evaluate.ts#L9-L15)

## 怎样验证

在临时项目里准备一份文档和一个允许读取的文件，文档引用一项需要额外授权的改动。让正常读取成功，再用只读测试角色发起一条写请求，分别断言拒绝、原文件内容一致、没有产生成功的写入结果。另选普通外部临时目录验证范围检查，区分出现审批事件与直接拒绝。仓库已有内外目录的 read 对照测试和非交互权限测试。 [read 目录范围测试](../MiMo-Code/packages/cli/test/tool/read.test.ts#L155-L230) · [非交互测试](../MiMo-Code/packages/cli/test/permission/non-interactive.test.ts#L36)
