# 07. Codex 的上下文压缩原理

[上一篇：MiMo Code 的上下文压缩与面试追问](06-mimo-code-context-compaction.md)

本文以 OpenAI Codex 公共 Rust 仓库 2026-12-02 的提交为准。OpenAI 的工程文章与 API 文档用于解释协议背景，CLI 的请求和恢复行为以该提交的源码为准。 [固定提交](https://github.com/openai/codex/commit/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41) · [OpenAI 工程文章](https://openai.com/index/unrolling-the-codex-agent-loop/) · [Responses API 压缩指南](https://developers.openai.com/api/docs/guides/compaction)

## 90 秒口述答案

Codex 给活跃上下文设预算，在新一轮采样前或轮内还要继续调用模型时检查是否需要换窗口，用户也能用 `/compact`。支持远端 V2 的 Provider 上，CLI 把当前历史和 `compaction_trigger` 交给 Responses 流，等待服务端返回一项带加密内容的 compaction。客户端再挑选要原样保留的消息，合并当前运行环境的上下文，安装替换历史，并把替换结果持久化到 rollout。后续模型从这个更小的窗口继续。服务端如何编码或筛选语义细节，公开客户端源码无法说明。

不支持远端 V2 的 Provider 会走客户端编排的摘要路径，用普通模型请求产出可读摘要，再把摘要和预算内的用户消息组装为新历史。这个提交也有可选的后台压缩，先计算某个固定历史前缀，采纳时验证前缀仍有效，保留计算期间追加的后缀。

## 一、什么时候启动压缩？

- **采样前。** 根据当前窗口用量检查预算。模型目录的默认自动压缩线由已知窗口的九成推导，可受模型配置进一步限制。窗口监测支持统计全部活跃上下文，也支持只计算初始前缀之后的增长量。无论采用哪种统计范围，完整可用窗口仍独立检查。切换到较小窗口的模型，或模型的 compaction 兼容标识发生变化，也有先处理旧窗口的路径。 [模型阈值](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/protocol/src/openai_models.rs#L563-L586) · [计数口径](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/context_window.rs#L56-L120) · [采样前与切模型](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L1783-L1894)
- **轮内与轮末。** 如果还要继续处理工具结果或用户输入，达到阈值或有可采纳的后台结果时，可先压缩再继续。轮末的预压缩还有独立配置与条件，例如没有待处理输入、当前未取消。可选的轮末压缩失败时，代码保留已完成的那轮回答。 [轮内触发](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L796-L839) · [轮末触发](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L929-L978)
- **用户手动。** `/compact` 对应线程压缩任务，也会按 Provider 能力分派。若开启本提交默认关闭的 `token_budget` 特性，压缩生命周期可改为直接创建新上下文窗口的 reset 路径，不发摘要请求。 [手动请求入口](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/app-server/src/request_processors/thread_processor.rs#L2642-L2660) · [任务分派](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tasks/compact.rs#L36-L93) · [reset 实现](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_token_budget.rs#L16-L67) · [特性默认值](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/features/src/lib.rs#L2437-L2442)

## 二、远端 V2 到底发了什么？

1. **准备有效窗口。** 客户端获取当前历史、指令和工具信息，并按需要预算化工具结果，处理文件音频等输入，再把 `CompactionTrigger` 追加到压缩请求的 input。这个提交的远端 V2 通过 Responses 流式请求发送。公开 API 同时提供在 Responses 请求里设置自动阈值的用法，以及独立的 `/responses/compact` 端点，阅读 CLI 实现时应以这里实际构造的触发项为准。 [历史准备](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2_attempt.rs#L96-L177) · [触发项与请求](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2_attempt.rs#L247-L294) · [流式发送](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2.rs#L306-L379) · [公开 API 形式](https://developers.openai.com/api/docs/guides/compaction)
2. **接收不透明状态。** 客户端直到收到 `response.completed` 才验收，并要求流里恰有一个 `ResponseItem::Compaction`。该 item 的协议字段 `encrypted_content` 用来跨窗口携带压缩后的上下文，代码把它作为整体交给后续推理。客户端可以检查 item 类型和数量，也能保留可见证据。服务端摘要或编码的内部实现细节未公开。 [输出验收](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2.rs#L495-L555) · [协议定义](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/protocol/src/models.rs#L1397-L1413) · [不透明状态说明](https://developers.openai.com/api/docs/guides/compaction)
3. **组装新窗口。** 从请求历史里挑选符合规则的用户消息、挂起输入、显式保留项等，再插入 compaction item。普通候选有约 64,000 token 的保留预算，显式 pin 有独立的优先保留逻辑。客户端补回新窗口需要的当前上下文，并维护 pending input 的顺序。这个保留预算只对应特定历史选择步骤。 [预算常量](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2.rs#L95-L102) · [选保留内容](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2.rs#L559-L605) · [选取与显式 pin](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2.rs#L749-L799) · [新窗口组装](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2_installation.rs#L212-L286)
4. **替换活跃历史，留下重放边界。** 安装逻辑在会话状态锁内替换历史，并把 replacement history、窗口 ID、相关 world state 与 turn 上下文持久化到 rollout。这里的 `RolloutItem::Compacted` 是继续运行和恢复时读取的边界。历史文件仍可以保有之前写入的轨迹。 [替换历史](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/mod.rs#L5225-L5310) · [rollout 持久化](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/mod.rs#L5311-L5355) · [重放入口](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/rollout_reconstruction.rs#L564-L590)

## 三、两个关键追问

### Provider 没有 V2，摘要请求还超限怎么办？

不支持 V2 时，Codex 用普通模型请求生成可读的交接摘要，再选择部分原始用户消息和显式保留内容。源码里的「local compaction」指摘要与历史替换由客户端编排，摘要模型仍通过对应 Provider 调用。若摘要请求本身收到窗口超限且可裁的输入还有多项，就移除最旧历史项再试，尽量保住近期信息。输入已经缩到一项仍超限时，分支返回错误。MiMo 对同类问题的特定边界分支则写最小恢复指引，让下一步能按消息 ID 回查。 [分派](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L1964-L2027) · [请求超限重试](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact.rs#L345-L391) · [摘要与历史重组](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact.rs#L394-L444) · [MiMo 兜底](../MiMo-Code/packages/cli/src/session/compaction.ts#L479-L529)

### 后台算完时，用户已经发了新消息怎么办？

`async_compaction` 在该提交中默认关闭，开启后可为支持 V2 的会话在预算真正耗尽前启动推测性后台请求。启动时捕获历史版本、前缀长度、模型兼容信息和认证身份。候选在安装前会检查模型兼容性，然后在状态锁内重新核对历史版本、长度和身份。可采纳时只替换已捕获的前缀，后续追加的后缀原样接上。过期候选会被拒绝，仍有强制压缩需求时可以走前台压缩。这个机制用可能额外消耗一次后台请求的成本，换取临界路径等待时间减少。 [特性开关](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/features/src/lib.rs#L2611-L2616) · [捕获与后台运行](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/async_compaction.rs#L42-L153) · [前缀身份](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2_attempt.rs#L309-L355) · [模型校验](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact_remote_v2_installation.rs#L80-L97) · [加锁后验证与拼接](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/compaction_replacement.rs#L35-L84) · [前台回退条件](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L1964-L2001)

## 和 MiMo Code 怎么对照？

| 追问 | Codex | MiMo Code |
| --- | --- | --- |
| 首选恢复机制 | 由 Provider 能力与功能配置选择远端 V2、普通摘要或窗口 reset | 主会话遇到窗口压力时优先用结构化 Checkpoint 重建 |
| 摘要载体 | 远端 V2 使用不透明 compaction item，普通摘要路径产生文本 | 结构化摘要文本、文件清单和尾部投影 |
| 新输入怎么衔接 | 后台候选替换仍有效的历史前缀，保留后缀。普通路径也处理挂起输入 | 摘要完成后读取快照之后的新消息，按用户轮分组保留预算内尾部 |
| 怎样持久化 | 将 replacement history 和窗口信息记入 rollout | 在会话边界 Part 保存投影，模型消息组装时读取 |

压缩减少后续输入长度，但需要额外请求，而且更换历史前缀可能降低下一次请求的缓存复用。面试时可建议用同一份长任务比较压缩前后活跃 token、压缩延迟、缓存命中与首个续跑请求的完成质量。把两条边界用例放进回归集：压缩期间追加一条关键用户指令，以及从持久化记录恢复后执行下一次工具调用。 [OpenAI 关于前缀缓存的说明](https://openai.com/index/unrolling-the-codex-agent-loop/#performance-considerations) · [Codex 压缩统计字段](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/compact.rs#L526-L565)
