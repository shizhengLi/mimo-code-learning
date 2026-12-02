# 13. AGENTS.md 是怎么进入模型上下文的？

[返回目录](../README.md) · [12. 提示前缀与缓存](12-prompt-prefix-and-cache.md)

## 面试主问

仓库根目录要求运行全量测试，`packages/api/AGENTS.md` 要求只跑 API 测试。Agent 从仓库根启动后读了 API 文件，这两条要求各从哪里进入模型？改了根规则为什么有时还像没改？

## 60–90 秒口述答案

MiMo 有两条规则加载路径。组装系统提示时，`Instruction.system` 读取从当前工作目录向工作树根找到的项目指令、首个匹配的全局文件，以及配置额外声明的文件或 URL。项目策略优先查 `AGENTS.md`，内容短时可以补 `CLAUDE.md`。从根开始时，模块文件可能直到读到模块源码才进入上下文。`read` 会向上找附近指令，把它附在工具结果的提醒中，并按路径去重。这样模型可能先收到根目录约定，后来从工具结果得到局部约定。文件内容仍是提示文本，代码的加载顺序不会替模型逐条消解冲突。正在进行的会话还有冻结前缀，定位问题要看实际请求里的系统提示和工具结果。

## 第一次请求收集什么

1. **配置与项目文件分别收集。** 配置合并对 `instructions` 数组做合并去重。运行时由 `Instruction.systemPaths` 读取最终值，并处理绝对路径、相对模式和 home 路径。URL 在 `Instruction.system` 另取。 [配置合并](../MiMo-Code/packages/cli/src/config/config.ts#L49-L56) · [配置附加规则](../MiMo-Code/packages/cli/src/session/instruction.ts#L161-L198)
2. **项目文件按文件名选择。** 先查 `AGENTS.md`。底层 `findUp` 从当前目录走向工作树边界，会收集这个范围内所有同名匹配。代码注释里的优先匹配应按文件名策略理解。有 `AGENTS.md` 且合并内容去掉首尾空白后不足 500 字符时，在兼容开关允许的情况下还会补 `CLAUDE.md`。没有 `AGENTS.md` 时按备选文件名查找。全局来源则只取首个存在的候选。 [文件名与全局候选](../MiMo-Code/packages/cli/src/session/instruction.ts#L17-L37) · [项目及全局扫描](../MiMo-Code/packages/cli/src/session/instruction.ts#L124-L159) · [查找多个祖先](../MiMo-Code/packages/shared/src/filesystem.ts#L117-L129)
3. **组装进系统提示。** 普通会话在构建新的前缀时取 `instruction.system()`，把规则内容加入环境和格式要求之后，再由 `LLM.buildSystemArray` 放到系统提示后部。可以单独关闭这一处指令注入。已有可复用的冻结系统提示时，本轮可能跳过重新读取。 [调用与开关](../MiMo-Code/packages/cli/src/session/prompt.ts#L6170-L6209) · [系统提示拼装](../MiMo-Code/packages/cli/src/session/llm.ts#L373-L391)

## 第一次读模块文件发生什么

从仓库根启动，读取 `packages/api/routes.ts` 时，`Instruction.resolve` 从文件的父目录往上走，找每层的第一个支持的规则文件。已经是系统指令、已经通过历史 read 加载、或同一 Assistant 已声明过的文件会跳过。`read` 把命中的内容加到工具输出末尾，并在元数据记录这些文件名。即使这个片段叫 `<system-reminder>`，在这条路径它仍由读文件工具结果携带。 [局部查找和去重](../MiMo-Code/packages/cli/src/session/instruction.ts#L200-L248) · [源码](../MiMo-Code/packages/cli/src/tool/read.ts#L218-L229)

```ts
if (loaded.length > 0) {
  output += `\n\n<system-reminder>\n${loaded.map((item) => item.content).join("\n\n")}\n</system-reminder>`
}

return {
  title,
  output,
  metadata: {
    preview: file.raw.slice(0, 20).join("\n"),
    truncated,
    loaded: loaded.map((item) => item.filepath),
  },
```

## 面试官追问

**根目录和模块规则冲突，哪个赢？** 这段实现选择来源、传递内容，不含逐条解释并消解冲突的逻辑。如果根规则说「禁止新增数据库迁移」，局部说明要求执行迁移，我会先确认局部规则适用范围，以及它是否真的授权改变架构边界。对于必须执行的约束，应该还能指到独立的权限检查或 CI 断言。产品对照时，Claude Code 官方也区分项目指令、路径特定规则和自动记忆，具体加载条件以对应版本的公开文档为准。 [Claude Code 项目规则文档](https://code.claude.com/docs/en/memory)

**如何定位修改规则没有生效？** 先对照启动目录和工作树边界，再看规则应在系统提示还是读文件的 Tool Part 中出现。若修改的是初始系统提示里的文件，接着检查同一前缀快照是否复用。只看磁盘上最新的规则文本无法判断老轮次的请求。 [前缀重用条件](../MiMo-Code/packages/cli/src/session/prompt.ts#L6202-L6239)

## 怎样验证

已有测试覆盖根规则已在系统路径时不重挂、读子目录文件时附加局部规则，以及同一 Assistant 不重复加载。可以再设置一组根和局部文件，用两个不同标记，分别断言出站请求的 system 和对应读工具的结果出现预期标记。 [指令加载测试](../MiMo-Code/packages/cli/test/session/instruction.test.ts#L55-L165)
