# 08. MiMo Code 和 Codex 的 Subagent 与 Multi-agent 架构

本文以本仓库的 MiMo Code CLI 和 Codex 2026-12-02 的公开 Rust 提交为准。源码用于说明运行机制，设计动机从这些机制的收益与成本推导。Codex 部分讨论本地客户端与运行时，线上托管 API 有独立的配置与并发规则。 [Codex 固定提交](https://github.com/openai/codex/commit/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41) · [Codex 官方 Subagents 文档](https://learn.chatgpt.com/docs/agent-configuration/subagents)

## 90 秒面试口述

MiMo Code 把角色和实例拆开。Agent 定义指令、模型和工具，Actor 是一次可独立调度的执行。普通子 Agent 留在父 Session，按 Actor ID 隔离历史和运行状态，默认只接收委派文本。长生命周期的 peer 可以另起子 Session。结果通过 Inbox 回到父 Actor，Task Registry 记录任务与负责人，Team 保存会话成员关系。需要可重放的批量并行或隔离写代码时，Workflow 负责编排，还可以给写任务分配独立 worktree。

Codex 把每个子 Agent 建成自己的线程。父线程指定新任务、角色和历史 fork 方式，子线程独立运行和恢复。V1 主要通过线程 ID 发输入、查终态；V2/V3 加入树形 Agent 路径与邮箱通信，普通消息、启动后续任务和中断有各自的语义。线程隔离能让子 Agent 自己管理上下文，也能让用户打开该线程看过程。常驻线程和并发执行需要配额，线程独立后也要处理消息路由、唤醒和恢复。

用一句话说原因：MiMo 的同会话 Actor 便于在一项工作里查询协作轨迹与任务状态，Codex 的子线程适合把每条委派当成可独立管理的执行单元。两个设计都需要额外决定工具权限和文件工作区。

## MiMo Code：Session 内的 Actor 与跨会话协作

### 1. 角色、执行、任务、成员是不同对象

| 对象 | 保存什么 | 用途 |
| --- | --- | --- |
| Agent | 角色名、提示、模型、权限和工具白名单 | 配置能力，同一个 `explore` 可以启动多个实例 |
| Actor | `sessionID + actorID`、父 Actor、状态、生命周期、结果消息 | 定位和控制一次执行。普通 subagent 复用父 Session，peer 建子 Session |
| Task | Session 内的任务 ID、归属、父任务、状态和事件 | 记录工作和负责人。worker 退出后还能继续跟踪待验收的工作 |
| Team | 以 Session 为成员的 `members.json` | 记录谁加入团队。具体执行等待与任务更新各有入口 |

[角色定义](../MiMo-Code/packages/cli/src/agent/agent.ts#L33-L65) · [Actor schema](../MiMo-Code/packages/cli/src/actor/schema.ts#L10-L51) · [subagent 注册](../MiMo-Code/packages/cli/src/actor/spawn.ts#L771-L802) · [peer 创建](../MiMo-Code/packages/cli/src/actor/spawn.ts#L703-L735) · [Task 状态](../MiMo-Code/packages/cli/src/task/registry.ts#L269-L335) · [Team 成员](../MiMo-Code/packages/cli/src/team/index.ts#L55-L101)

这种拆法让「给 T1 换一个执行者」和「重开某个 Actor」成为不同动作。比如两个 `explore` 分别查入口和测试，它们可以同属一个会话，各自有独立消息、结果和 Task 负责人。同一项工作重试时，任务的历史和完成标准可以延续。已完成任务也不会因为收到一个旧 `task_id` 就被自动重新启动。 [启动绑定](../MiMo-Code/packages/cli/src/actor/spawn.ts#L394-L407) · [任务状态守卫](../MiMo-Code/packages/cli/src/task/registry.ts#L269-L309)

### 2. 从发任务到收到结果

1. **创建。** `actor.spawn` 发布后台任务并返回 Actor ID。`actor.run` 仍把执行放在后台，由前台可中断地等结果。常规模型入口固定传 `context: "none"`，带上委派文本、角色白名单和可选的 Task ID。普通子 Agent 的工具面限制再次派发，部分执行入口允许它用 `actor.send` 汇报。 [创建与返回](../MiMo-Code/packages/cli/src/tool/actor.ts#L538-L579) · [工具过滤](../MiMo-Code/packages/cli/src/agent/config.ts#L9-L21) · [嵌套入口约束](../MiMo-Code/packages/cli/src/tool/actor.ts#L235-L249)
2. **隔离。** 同 Session 的 Actor 使用自己的执行与历史分片。需要完整上下文的内部调用会显式捕获 `ForkContext`，以冻结的父历史前缀拼接该 Actor 在水位之后的新消息。父会话随后追加的消息要通过显式投递传达。角色白名单决定工具面，工具执行时仍会计算权限和授权继承。普通后台子 Agent 可以走交互批准，系统角色走非交互分支。 [Actor 注册与水位](../MiMo-Code/packages/cli/src/actor/spawn.ts#L771-L801) · [fork 请求拼装](../MiMo-Code/packages/cli/src/session/prompt.ts#L5945-L5975) · [授权继承](../MiMo-Code/packages/cli/src/agent/config.ts#L23-L48) · [工具问权](../MiMo-Code/packages/cli/src/session/prompt.ts#L1887-L1900)
3. **通信和收尾。** 后台终态通知进入父 Actor 的 Inbox。Inbox 对接收通道持久化 receipt，运行时凭 run ID 与 epoch 在事务中领取，旧运行的回报可以被拒绝。group join 等指定的 Actor 集合都结算，支持超时并返回汇总。主会话在正常收尾路径也会检查同会话普通子 Agent，有活跃执行时等待。结果到达之后，最终代码与任务是否通过验收由父 Agent 判断。 [终态通知](../MiMo-Code/packages/cli/src/actor/notification.ts#L26-L57) · [Inbox 接收](../MiMo-Code/packages/cli/src/inbox/controller.ts#L292-L328) · [事务领取](../MiMo-Code/packages/cli/src/inbox/controller.ts#L351-L409) · [组等待](../MiMo-Code/packages/cli/src/actor/group.ts#L125-L184) · [主循环收尾](../MiMo-Code/packages/cli/src/session/prompt.ts#L5469-L5485)

### 3. Workflow 解决什么？

一次读代码或复查可以直接委派 Actor。反复运行的扫描、批量验证和集成流程可交给 Workflow。程序指定步骤与并行关系，运行时有跨 Workflow 的并发许可和单次运行的限制。选择 `isolation: "worktree"` 时，运行时创建独立 Git worktree 并绑定子 Agent 的文件操作。成功且有改动的工作区返回给调用方做集成。这样可避免两个 Agent 改到同一份物理文件，集成后的接口语义仍要用测试确认。 [Workflow 并发预算](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L384-L409) · [工作区绑定](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L908-L957) · [返回交付物](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1026-L1043) · [工作区与集成走读](../interview/23-worktree-isolation-and-integration.md)

## Codex：独立线程、树形寻址和邮箱

### 1. 每次委派创建子线程

V2 的 `spawn_agent` 把任务和角色交给共用的线程创建服务。运行时生成 `ThreadId`，把子任务名字拼到父 Agent 路径下，例如 `/root/tests`，并记录父 thread、父 turn 与 root turn。创建历史分支时，运行时先把父历史持久化到可用的边界，再加载可供 fork 的模型上下文。空历史分支仍然继承相应运行配置。不同子线程后来各自追加历史，父子可以通过邮件共享必要结论。 [工具入口](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L90-L158) · [树形身份与关联信息](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/thread_spawn.rs#L142-L229) · [fork 与新历史](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/control/spawn.rs#L875-L902) · [父历史快照](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/history.rs#L349-L416)

所读提交中，V1 支持 `fork_context`，未开启时可从新历史开始。V2 工具解析器用 `fork_turns: "none" | "all"`，省略时按 `"all"`。接受历史正整数参数是兼容行为，仍走完整历史分支。具体暴露哪套工具由配置和模型能力决定，因此面试应给出所谈版本。 [V1 fork 参数](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents/spawn.rs#L74-L121) · [V2 fork 参数](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/spawn.rs#L198-L237) · [版本解析](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/config/mod.rs#L1859-L1911)

### 2. 等待的是终态还是邮箱？

| 版本 | 通信和等待 |
| --- | --- |
| V1 | 以 Agent 对应的线程 ID 为主。用 `send_input` 给子线程输入，用 `wait_agent` 在一组目标里等至少一个终态，再收集已经可用的终态。另有恢复与关闭工具 |
| V2 | `send_message` 仅入队，`followup_task` 会启动或恢复对方的一轮工作。`wait_agent` 等调用者自身邮箱、用户 steering 或超时。子线程正常结束时，运行时可将结果排入父邮箱 |
| V3 相关分支 | 复用 V2 运行时。成功结果由 worker 主动用 `send_message` 上报。消息可唤醒非 root worker，送到 root 时仅入队。代码还为 worker 提供主动停止的能力 |

[V1 等待实现](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents/wait.rs#L128-L197) · [版本工具声明](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/spec_plan.rs#L761-L810) · [V2 等待返回原因](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/wait.rs#L49-L107) · [后续任务](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/followup_task.rs#L30-L47) · [V2/V3 发消息](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/multi_agents_v2/send_message.rs#L30-L47) · [唤醒模式](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/control/delivery.rs#L11-L24) · [结果路由](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/control/completion.rs#L95-L129) · [worker 停止](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/worker_stop.rs#L52-L85)

把「送达一条消息」和「启动一次模型调用」拆开，主要是为了给调度方控制唤醒和成本的空间。两个子线程可以多次回报，一次 wait 醒来后，父线程还要看是谁发来的、任务是否完成、是否需要继续等。V1 等终态和 MiMo group join 也有区别，等待任意成员完成可尽快重新调度，等待整组完成适合有明确汇合点的阶段。

### 3. 权限与资源怎么收住？

Codex 以当前父 turn 捕获的配置作为子 Agent 基础，包含 sandbox、批准策略和 cwd。角色能够定制指令、模型与受支持的工具能力。工作目录和环境会被传给派发入口，创建子线程本身不会为它分配独立 Git worktree。资源也拆成两件事：允许多少子线程留在内存，和允许多少执行同时推进。V2 运行时可在常驻压力下卸载符合条件的空闲子线程，后续需要继续时可从持久化状态恢复。V1 的 `max_depth` 也不宜直接套用到 V2/V3 的树形派发。 [角色与运行权限](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/child_config.rs#L57-L100) · [父 turn 权限快照](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/child_config.rs#L213-L237) · [环境继承](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/thread_spawn.rs#L215-L230) · [执行容量检查](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/control/execution.rs#L33-L60) · [常驻配额与卸载](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/control/residency.rs#L156-L169) · [卸载条件](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/agent/control/residency.rs#L330-L355) · [深度与模型能力](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/spec_plan.rs#L751-L779) · [官方权限说明](https://learn.chatgpt.com/docs/agent-configuration/subagents#approvals-and-sandbox-controls)

## 面试追问：为什么这么设计？

| 追问 | 可以怎样回答 |
| --- | --- |
| 为什么要隔离子 Agent 上下文？ | 两个探索任务可以各自保存大量工具结果，父 Agent 只消费可验证的摘要。选择继承方式时看任务需要多少已确认约束。小查询传简短委派，接手一项复杂工作时 fork 能减少重复调查，也可能多带无关历史与旧假设。 |
| 为什么要让父 Agent 决定何时收尾？ | 子 Agent 的成功只表示它完成了所收到的范围。接口修改与调用方改动可以各自通过单测，组合起来仍可能失败。父 Agent 应核对任务清单、必要结果和集成测试。 |
| 为什么有了多 Agent 还要 Workflow？ | 模型适合动态拆题，固定步骤适合由程序控制，并发上限、超时、重试和交付物都能更稳定地复现。MiMo 给两种入口，有独立步骤的任务可用 Workflow，依赖反馈不断调整的排查可由主 Agent 动态委派。 |
| 两个 Agent 要改同一文件怎么办？ | 默认用一个写入者，其他 Agent 做只读调查或复查。确实要并行写时，先约定接口和可写范围，分开工作区，最后由一个集成者负责合并并验证。线程 ID、Actor ID、工具白名单与 worktree 各解决不同的隔离问题。 |
| 如何证明并行有效？ | 固定初始提交、任务、模型和验收标准，对比单 Agent、并行只读探索、隔离并行写。测从接单到集成通过的端到端时间、父子总 token、重复读取、冲突和任务成功率。耗时下界取决于依赖链的最长路径，还要计入派发、等待和集成成本。 |

举例时可以用一个导出功能回归。主 Agent 给 A 查字段映射、B 查测试遗漏，两人只提交文件位置和证据，主 Agent 统一写补丁并跑集成测试。如果 A 和 B 的代码改动都依赖尚未确定的返回格式，先由一个 Agent 定下契约，再并行做可独立验收的部分。
