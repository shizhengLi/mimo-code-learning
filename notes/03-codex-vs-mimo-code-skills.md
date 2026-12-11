# 03. Codex 和 MiMo Code 的 Skill 加载设计对比

[MiMo Code 加载原理](01-mimo-code-skill-loading.md) · [MiMo Code 搜索实现](02-mimo-code-skill-search.md)

Codex 以 OpenAI 公共仓库 2026-12-02 的 Rust 源码快照为准，重点看本地 CLI 的 Host Skill 链路，同时注明执行环境和云端扩展在什么条件下出现。MiMo Code 以本仓库收录的 CLI 源码为准。两边的结论来自静态走读。 [Codex 固定提交](https://github.com/openai/codex/commit/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41) · [Codex 官方使用说明](https://learn.chatgpt.com/docs/build-skills)

## 面试口述版

两者都用渐进式披露，把 Skill 目录、操作说明和附属资源分批交给模型。Codex 在本地发现时读 `SKILL.md` 提取元数据，快照主要保存元数据和路径。用户点名时，运行时按已登记的路径找到 Skill，把说明作为本轮用户上下文注入。模型隐式选择时，通常先看到名称、描述和路径，再自己打开文件。Codex 给目录设了预算，描述放不下就缩短，最短的目录仍超预算就省略一些条目。

MiMo Code 在发现阶段就把解析后的正文存进快照，会话首轮公告全部可调用条目的摘要，后续公告变化。模型能按名称调 `skill`，也能先用 `skill_search` 做精确匹配和 BM25 召回。简言之，Codex 这个提交已有目录预算和定位机制，MiMo 有显式的词法排序。面对 1,000 或 10,000 个 Skill，目录预算控制每轮要带多少信息，搜索决定被省略的尾部能力能否被自然语言找到。

## 沿 Codex 源码走一遍

### 1. 从工作目录和配置推导扫描根

Host Skill 来自项目、用户、管理员、系统内置和插件等来源。项目范围包含从当前目录向项目根查找的 `.agents/skills`。用户目录有 `$HOME/.agents/skills`，源码仍兼容 `$CODEX_HOME/skills`。根目录解析之后，文件遍历带深度、目录数和条目数限制，触限会发出扫描警告。对独立的本地目录，限制是每个根最多遍历 2,000 个目录、20,000 个条目，递归模式最大深度为 6。 [根目录解析](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/host_roots.rs#L91-L205) · [遍历常量](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/loader/mod.rs#L21-L27) · [遍历与告警](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/loader/discovery.rs#L55-L118) · [条目上限](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/loader/discovery.rs#L15-L18)

扫描阶段会读文件文本，再提取 YAML 头部，另读可选的 `agents/openai.yaml`。`SkillMetadata` 保存名称、描述、路径、范围、策略和依赖等字段，激活时再读取文件。这意味着 Codex 的首次扫描仍有读盘成本。它按路径去重，两个不同路径下的同名 Skill 可以同时保留。宿主服务按工作目录或有效配置复用快照，app-server 的文件监听事件可清缓存并发出 `SkillsChanged`。 [读取与解析](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/loader/host.rs#L347-L395) · [元数据结构](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/skills/src/model.rs#L6-L20) · [按路径归并](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/loader/host_merge.rs#L198-L247) · [快照缓存](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/host_service.rs#L325-L416) · [监听与失效](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/app-server/src/skills_watcher.rs#L145-L167)

### 2. 给模型渲染一份有预算的目录

目录条目包含名称、描述和资源定位信息。Host 路径可用根别名缩短。默认元数据预算是模型上下文窗口的 **2%**，窗口未知时用 **8,000 字符**。配置 `skills.max_context_tokens` 可覆盖默认值，配置值最高按 **10,000 token** 计算。源码按近似 token 成本分配预算。整份目录超预算时，先尝试保留所有名称与定位信息并压缩描述。若名称与定位信息本身也放不下，则按目录遍历顺序保留能放下的条目，同时报告省略情况。此处判断依据是可见性和预算，分配过程没有使用用户问题的相关性分数。 [别名与使用指导](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/catalog_prompt.rs#L3-L31) · [预算计算](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/render.rs#L169-L234) · [目录分配](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/render.rs#L380-L421) · [省略告警](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/render.rs#L134-L156) · [官方目录预算说明](https://learn.chatgpt.com/docs/build-skills)

Host 目录的扩展实现可以发出 `developer` 角色的目录片段，显式选中的说明片段是 `user` 角色。这个提交已有按会话世界状态维护目录差分的分支，`skill_catalog_deltas` 标记为开发中、默认关闭。MiMo 的用户轮目录差分则直接出现在所读会话路径里。 [Codex 消息角色](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/fragments.rs#L42-L105) · [Codex 差分分支](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/world_state_catalogs.rs#L414-L463) · [Codex 特性开关](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/features/src/lib.rs#L2269-L2274) · [MiMo 目录公告](../MiMo-Code/packages/cli/src/session/prompt.ts#L2398-L2434)

### 3. 用户点名和模型判断走不同入口

- **用户点名**。CLI 可以用 `/skills` 选择，也可以输入 `$skill-name`。运行时先解析结构化的 `UserInput::Skill` 路径，再解析文本提及。路径可以匹配登记的规范身份或发现路径，纯名称只在无歧义时匹配。找到后，Host 运行时从对应文件系统读取正文，构造本轮的 `<skill>` 片段。目录渲染与显式匹配使用不同的数据范围，所以仅因预算省略的 Skill 仍可由明确的用户提及激活。 [用户入口](https://learn.chatgpt.com/docs/build-skills#how-chatgpt-and-codex-use-skills) · [输入选择](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/skills/src/selection.rs#L25-L199) · [Turn 接入](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/session/turn.rs#L1540-L1590) · [正文加载](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/host_prompt.rs#L61-L114)
- **模型隐式判断**。提示让模型根据描述选能力。Host 文件按目录给出的路径读取。若是执行环境或云端包，满足启用条件时可使用 `skills.read`，按 package 定位主说明或附属资源，输出过长可沿游标继续。部分扩展的显式注入路径会截断主说明到 8,000 字节并发出警告，普通本地 Host 读取与插件截断分支应分别理解。 [Codex 提示](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/catalog_prompt.rs#L7-L31) · [工具启用条件](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/preparation.rs#L40-L55) · [分页读取工具](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/tools/read.rs#L95-L112) · [扩展显式注入](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/extension.rs#L386-L412) · [截断常量](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/render.rs#L23-L29)

Codex 可通过 `agents/openai.yaml` 的 `allow_implicit_invocation: false` 隐藏隐式调用条目，用户仍能显式选择。配置中的 `enabled = false` 会影响显式匹配。仓库 Skill 在激活时使用当前可用的原文件系统访问器重新读文件，已有目录记录本身不授予读权限。 [隐式可见性](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/provider/host.rs#L151-L174) · [启用过滤](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/skills/src/selection.rs#L25-L31) · [读取权限](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/host_outcome.rs#L150-L176) · [配置说明](https://learn.chatgpt.com/docs/build-skills#enable-or-disable-local-codex-skills)

## 逐项对比

| 维度 | Codex | MiMo Code |
| --- | --- | --- |
| 文件身份与冲突 | 按路径保留不同来源的同名 Skill，纯名称有歧义时需要路径选择。 | 快照按名称寻址，同名非内置覆盖内置，其余按扫描顺序处理。 |
| 宿主快照 | 读取文件提取元数据，保留路径，激活时读取说明。 | 解析后保存元数据与正文，文件未变化时复用解析结果。 |
| 模型看到的目录 | 名称、描述、路径或包定位符，支持路径别名和预算内裁剪。 | 用户轮里的名称、描述和路径。首次完整公告可调用集合，后续发变更。 |
| 模型主动加载 | 对本地路径按需读文件，执行环境或云包可用条件启用的读取工具。 | 按名称调 `skill`，未知名称时可用 `skill_search` 查候选。 |
| 用户主动加载 | `$skill` 或结构化路径。 | 常规会话通过 `/skill-name` 触发。 |
| 可见与授权 | 有启用规则、隐式调用策略和实际文件系统访问检查。 | `disable-model-invocation` 隔离模型主动调用，`skill` 权限规则控制授权，模型工具执行时再检查。 |

MiMo 对照入口见 [快照与覆盖规则](../MiMo-Code/packages/cli/src/skill/index.ts#L282-L331) · [可见与权限](../MiMo-Code/packages/cli/src/skill/index.ts#L396-L408) · [按名称加载](../MiMo-Code/packages/cli/src/tool/skill.ts#L25-L77) · [用户显式调用](../MiMo-Code/packages/cli/src/session/prompt.ts#L1533-L1576)。

## Codex 有 RAG 吗？1,000 个、10,000 个会怎样？

就这个 Codex 提交的 **Skill 激活路径**而言，主要机制是预算内目录、模型选择、用户显式匹配和资源按需读。源码中的 `skill_search` feature 被标为 `Removed`。Provider 接口仍保留 `search` 方法，但所读 Host provider 返回默认空结果，模型工具注册的是条件启用的 `skills.list`、`skills.read`，以及对应条件下的 `skills.installations`。`skills.list` 按来源和游标分页，每页最多 20 项，参数中没有自然语言查询。另有使用 BM25 的 `tool_search`，它搜索延迟暴露的工具元数据。MiMo 的 `skill_search` 则确实按查询对 Skill 元数据做词法排序。这两条 Skill 主路径均未看到向量召回。 [Codex 特性状态](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/features/src/lib.rs#L2263-L2274) · [Host provider](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/provider/host.rs#L95-L105) · [工具注册](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/tools/mod.rs#L53-L103) · [分页参数](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/ext/skills/src/tools/list.rs#L31-L59) · [Codex 工具搜索](https://github.com/openai/codex/blob/a3bca8a1b5f78c745e5a68c78b0aaabf493bea41/codex-rs/core/src/tools/handlers/tool_search_spec.rs#L81-L99) · [MiMo 词法搜索](../MiMo-Code/packages/cli/src/skill/search.ts#L64-L132)

面试里可以把规模拆成三道题：

1. **能否注册？** 1,000 个实际可见条目与 10,000 个安装条目是不同的负载。Codex 单个 Host 根的目录遍历上限意味着 10,000 个独立 Skill 目录放在同一根下会触限。多来源部署仍要测扫描、缓存失效和冷启动。
2. **能否展示？** 例如 200,000 token 上下文的 2% 是约 4,000 token 的目录预算。上千条目录会被缩短或省略，实际保留量取决于名称、描述和定位信息的长度。MiMo 当前首次公告可用集合，规模增长时应单独给目录加预算。
3. **能否找到？** 被 Codex 预算省略的 Skill 仍可能通过用户明确指定的路径或唯一名称激活。对只给自然语言意图的任务，我会给两套系统的扩展设计都加一个按权限和项目筛选的候选召回入口，先做精确 ID 与倒排 BM25，按漏召回样本决定是否加向量。评测分别看首轮目录 token、搜索 P95、Recall@K 和误激活率。
