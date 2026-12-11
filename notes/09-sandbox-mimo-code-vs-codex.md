# 09. 什么是沙箱？MiMo Code 和 Codex 如何实现

[上一篇：MiMo Code 与 Codex 的多 Agent 架构](08-mimo-code-vs-codex-multi-agent.md)

**沙箱（sandbox）给代码一个受限的执行环境，并由代码之外的机制强制执行限制。** 对 Coding Agent 来说，核心问题是命令能读什么、改什么、启动哪些进程、访问哪些网络资源。一个安装依赖或跑测试的命令可能执行仓库里的脚本，所以限制要覆盖实际运行的工作负载。本文对照仓库里的 MiMo Code CLI 与 Codex 2026-12-02 的公开提交，重点看本地执行。 [Codex 固定提交](https://github.com/openai/codex/commit/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41) · [官方沙箱说明](https://learn.chatgpt.com/docs/sandboxing?surface=cli)

## 先区分四种边界

| 机制 | 回答的问题 | 举例 |
| --- | --- | --- |
| 工具门控 | 模型当前能调用哪些工具，哪些调用允许进入执行？ | 只给探索 Agent 文件阅读工具 |
| 审批 | 这个动作是否需要用户或策略授权？ | 申请写入额外的目录 |
| 执行沙箱 | 工具实际运行时，谁来强制资源访问边界？ | 内核拒绝命令写入只读挂载，或解释器只向脚本暴露选定的宿主函数 |
| 工作区隔离 | 多个任务的代码修改分别落在哪里？ | 每个写任务使用不同的 Git worktree |

例如「在项目里跑测试」可以自动获批，测试子进程的读写和联网仍受执行环境的限制。工作目录只决定相对路径从哪里开始解析，worktree 让两个任务有各自的检出目录。真正的资源边界还要看沙箱策略和执行后端。 [Codex 的审批与沙箱](https://learn.chatgpt.com/docs/sandboxing?surface=cli) · [MiMo worktree 绑定](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L908-L957)

## 沙箱原理

- **语言运行时隔离。** 让脚本在独立解释器上下文中运行，只给必需的宿主接口。脚本自己的内存与运行时间可以被限制。宿主接口执行的动作由宿主校验，因此暴露一个文件接口时，还要说明它能访问哪些对象。MiMo Workflow 的 QuickJS/WASM 属于这一类。 [MiMo 运行时](../MiMo-Code/packages/cli/src/workflow/sandbox.ts#L107-L159) · [宿主接口桥接](../MiMo-Code/packages/cli/src/workflow/sandbox.ts#L297-L339)
- **操作系统进程隔离。** 以 Linux 为例，namespace 控制进程看见的系统资源视图，mount namespace 可以给进程不同的文件系统挂载，network namespace 提供独立的网络栈。seccomp 由内核过滤系统调用，Landlock 可给进程增加文件等对象的访问限制。几种机制分工不同，实际沙箱通常组合使用。操作系统授权仍影响最终访问结果。 [Linux namespace 手册](https://man7.org/linux/man-pages/man7/namespaces.7.html) · [Linux seccomp 文档](https://docs.kernel.org/userspace-api/seccomp_filter.html) · [Linux Landlock 文档](https://www.kernel.org/doc/html/v6.8/userspace-api/landlock.html)
- **资源预算。** 超时、内存上限和输出预算控制任务能消耗多少资源。比如脚本可以同时处于「禁止直接读宿主文件」和「最多用一定内存」两条限制下。文件或网络授权也要分别定义。 [MiMo 内存和时间限制](../MiMo-Code/packages/cli/src/workflow/sandbox.ts#L107-L141)

## MiMo Code：工具授权与 Workflow 脚本沙箱

### 普通 Bash 与文件工具

MiMo 的 Bash 会解析命令，收集应用能识别的命令模式和外部目录，根据对应的权限类型向 `Permission` 服务请求授权。某些删除操作有单独的确认类型。规则匹配使用最后一条命中的规则，权限服务优先处理当前规则集的拒绝，再考虑已有批准。普通非交互 Bash 在通过检查后，由 `ChildProcessSpawner` 按指定 cwd 和环境启动宿主 Shell。这条代码路径属于应用层的运行前授权，子进程的实际资源边界取决于外部运行环境和操作系统。 [Bash 审批与 Shell 构造](../MiMo-Code/packages/cli/src/tool/bash.ts#L392-L453) · [命令扫描与执行入口](../MiMo-Code/packages/cli/src/tool/bash.ts#L908-L943) · [普通子进程启动](../MiMo-Code/packages/cli/src/tool/bash.ts#L707-L724) · [权限规则](../MiMo-Code/packages/cli/src/permission/evaluate.ts#L9-L15) · [权限决策顺序](../MiMo-Code/packages/cli/src/permission/index.ts#L246-L276)

`read` 单独检查外部目录与读权限，文件写入工具有外部目录和记忆路径的门控。检查发生在对应工具调用这层，因此应沿具体操作入口判断适用的权限规则。 [Read 工具](../MiMo-Code/packages/cli/src/tool/read.ts#L119-L147) · [文件写入门控](../MiMo-Code/packages/cli/src/tool/external-directory.ts#L92-L141)

### Workflow 的 QuickJS/WASM

Workflow 脚本运行在新建的 QuickJS/WASM runtime 和 context，设置内存预算与中断期限。guest 使用宿主注入的 `agent`、`workflow`、`readFile`、`writeFile` 等接口，宿主执行这些函数并把结果返回给 JS。文件 hooks 按 workspace 根检查路径，源码明确把该检查定义为词法边界，符号链接与真实文件对象解析仍是单独的安全问题。脚本启动的子 Agent 走自己的工具与授权路径。 [QuickJS 执行](../MiMo-Code/packages/cli/src/workflow/sandbox.ts#L107-L159) · [接口注册与运行](../MiMo-Code/packages/cli/src/workflow/runtime.ts#L1379-L1409) · [workspace 路径策略](../MiMo-Code/packages/cli/src/workflow/workspace.ts#L5-L44)

这样设计允许 Workflow 脚本专注编排，通过几个函数完成派发与文件操作，还能控制脚本的资源消耗。普通 Bash 要兼容本机命令与工具链，应用层审批可以给用户明确的操作确认。若部署还需要统一限制所有 Shell 子进程的文件和网络访问，该约束要由宿主执行环境提供。

## Codex：审批加操作系统沙箱

1. **解析权限。** 现代配置可用 `PermissionProfile` 表达文件与网络规则。旧式 `read-only`、`workspace-write`、`danger-full-access` 模式也见于本地 CLI。只读表示写权限受限，读范围仍由文件系统策略决定。工作区写入模式允许选定工作区内的常规修改，显式规则与受保护子路径仍参与判断。 [权限文档](https://learn.chatgpt.com/docs/permissions) · [工作区策略](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/protocol/src/permissions.rs#L847-L918)
2. **先判断审批，再确定执行环境。** 工具编排器先计算跳过审批、需要审批或禁止，之后按有效权限和执行平台选择沙箱。本来被允许的命令也可以在受限沙箱内运行。只有满足对应策略时才考虑经授权重试；普通命令失败与沙箱拒绝有专门的区分。 [审批要求](https://learn.chatgpt.com/docs/agent-approvals-security) · [审批分支](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/orchestrator.rs#L180-L219) · [选择沙箱](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/orchestrator.rs#L295-L325) · [拒绝与重试条件](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/orchestrator.rs#L355-L445)
3. **让平台落实策略。** `SandboxManager` 把策略和命令转成执行平台所需的启动形式。Linux 路径用 bubblewrap 构造文件系统和 namespace 视图，建立只读视图后按规则开放写入根、保护子路径，再加 seccomp 等进程限制。macOS 用 Seatbelt 配置启动命令。Windows 有原生 MXC 与受限令牌等后端，取决于配置与可用性。WSL2 使用 Linux 路径。 [后端分派](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/sandboxing/src/manager.rs#L614-L667) · [Linux 设计](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/linux-sandbox/README.md#L67-L101) · [macOS Seatbelt](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/sandboxing/src/seatbelt.rs#L24-L63) · [Windows MXC](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/mxc-sandbox/README.md#L1-L26) · [WSL 官方说明](https://learn.chatgpt.com/docs/windows/wsl)

Codex 把权限描述与平台后端分开，主要收益是让相同的工作区权限意图落到不同操作系统的执行机制。它也为 `apply_patch` 等非 Shell 工具构造显式的文件系统沙箱上下文。命令网络策略、内置网页搜索与 MCP／连接器各有自己的控制入口，权限判断应先明确动作在哪个执行主体里发生。 [apply_patch 的文件沙箱上下文](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/runtimes/apply_patch.rs#L91-L116) · [官方适用范围](https://learn.chatgpt.com/docs/permissions#scope-and-enforcement)

## 面试怎么答？

**一句话比较。** MiMo 普通工具的这条链路以应用层规则和审批为主，Workflow 为编排脚本提供 QuickJS/WASM 沙箱。Codex 本地命令把审批和进程沙箱配合起来，使用操作系统机制落实文件与网络权限。比较时先指出正在运行的是脚本 guest、Shell 子进程，还是外部服务。

**为什么光看命令文本不够？** 一条测试命令可以执行依赖和仓库配置，最终动作由进程运行时决定。命令通过审批后，内核沙箱仍能约束该任务的实际资源访问。设计面向脚本 guest 的接口时，同理要在宿主接口处校验，而不能依赖模型的文字指令。

**如何验证边界？** 用临时工作区和人工准备的无敏感数据夹具，分别验证工作区读写、只读文件写入拒绝、明确拒读的文件以及网络限制。同时记录「工具没暴露」「申请被拒绝」「执行时被沙箱拒绝」三种结果。对 Workflow 另测 guest 内存或时间限制，以及宿主接口的路径权限。 [MiMo Workflow 测试](../MiMo-Code/packages/cli/test/workflow/sandbox.test.ts#L97-L113) · [Codex Linux 工作区写入测试](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/linux-sandbox/tests/suite/sandbox.rs#L685-L702)
