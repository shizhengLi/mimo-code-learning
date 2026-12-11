# 01. MiMo Code 的 Skill 加载原理与面试追问

本文以本仓库的 `MiMo-Code/packages/cli` 源码为准。千级与万级方案是面试中的架构设计，容量数字用于估算。

## 面试主问

**MiMo Code 怎么发现并加载 Skill？有 1,000 个或 10,000 个 Skill 时怎么办？它用了 RAG 吗？**

### 60–90 秒口述版

MiMo Code 先从内置包、用户和项目目录、配置路径与远程来源发现 `SKILL.md`。宿主解析 YAML 头部和 Markdown 正文，把它们存进按名称寻址的快照。会话第一次给模型发当前可调用 Skill 的名称、描述和路径，后续只追加变更。模型选定后调 `skill(name)`，通过权限检查才把正文作为工具结果给模型，引用文件再按需读取。这就是渐进式披露，省的是模型上下文，注册时宿主已经读过正文。

它还提供 `skill_search`。模型可以根据任务发一个查询，服务端优先匹配名称和别名，再用 BM25 排候选，最多返回三个。第一名达到阈值可以在同一次调用里加载正文。这属于词法检索辅助的 Skill 路由，链路中没有 embedding 或向量检索。

如果 1,000 个 Skill 都对会话可见，我会先限制目录的 token 预算，按项目、角色和任务筛选，只给模型少量候选，用预分词和倒排索引支撑搜索。到 10,000 个时，我会把注册与索引更新移出请求链路，按权限和版本筛选，由检索返回少量候选，再按 ID 与版本加载正文。如果离线评估表明同义改写召回差，再加入向量召回。

## 源码如何实现

### 1. 宿主发现文件并构建快照

发现顺序是内置包、用户目录、项目目录、MiMo 配置目录、`skills.paths`、`skills.urls`。`.agents/skills` 默认启用，`.claude`、`.codex`、`.opencode` 需要相应开关。遇到同名条目时，非内置版本覆盖内置版本，非内置条目之间以后扫描的为准。远程来源读取 `index.json`，把清单中列出的 Skill 文件下载到本地缓存，再参与扫描。 [扫描来源](../MiMo-Code/packages/cli/src/skill/index.ts#L181-L245) · [来源开关](../MiMo-Code/packages/cli/src/skill/index.ts#L22-L40) · [同名处理](../MiMo-Code/packages/cli/src/skill/index.ts#L300-L327) · [远程下载](../MiMo-Code/packages/cli/src/skill/discovery.ts#L54-L103)

`ConfigMarkdown.parse` 读取整个文件，由 `gray-matter` 拆出 YAML 元数据和 Markdown 正文。服务校验 `name`、`description` 等字段，保存位置、别名、正文和调用标记。解析缓存以路径、mtime 和大小识别可复用结果。因此刷新仍会枚举文件并检查状态，未变化的文件可以跳过重新读盘和解析。每个目录的刷新合并并发扫描，扫完再更新快照。 [Markdown 解析](../MiMo-Code/packages/cli/src/config/markdown.ts#L70-L88) · [字段定义](../MiMo-Code/packages/cli/src/skill/index.ts#L42-L62) · [缓存、快照与刷新](../MiMo-Code/packages/cli/src/skill/index.ts#L247-L377)

### 2. 会话把可调用目录放进模型上下文

新用户轮开始时，`announceSkillReminders` 触发刷新，用 Agent 与会话的运行时权限计算目录。`modelInvocable` 排除被 `skill` 权限拒绝和设置了 `disable-model-invocation` 的条目。模型首次获得完整的**可调用目录**，每项含名称、描述、文件位置。目录以用户消息里的合成 `<system-reminder>` 文本发送。后续比较这三个字段的指纹，只追加新增、变更、删除提醒。单改正文通常不会触发目录变化，后续激活从当时的快照取正文。 [权限过滤](../MiMo-Code/packages/cli/src/skill/index.ts#L396-L408) · [目录公告](../MiMo-Code/packages/cli/src/session/prompt.ts#L2398-L2434) · [指纹与差分](../MiMo-Code/packages/cli/src/session/skill-catalog.ts#L36-L90) · [目录字段](../MiMo-Code/packages/cli/src/skill/index.ts#L428-L442)

追问缓存时可以解释，目录更新发生在用户轮边界，避免在模型多步执行时回写前缀。已经发过的全量目录仍可能留在后续请求的历史上下文里，因此差分减的是新追加的内容，首轮成本和历史占用仍要算。 [轮边界检查](../MiMo-Code/packages/cli/src/session/prompt.ts#L2407-L2420) · [消息投影](../MiMo-Code/packages/cli/src/session/message-v2.ts#L1141-L1157)

### 3. 确定 Skill 后激活正文

- 模型已知道名字时调用 `skill({name})`，按名称查快照，未找到时刷新并重试。找到后检查模型调用标记，再请求 `skill` 权限。工具返回正文、Skill 根目录与最多 10 个附属文件路径，文件内容按需读。GPT/Codex 工具集通过 `exec` 转发嵌套工具结果。 [加载工具](../MiMo-Code/packages/cli/src/tool/skill.ts#L25-L77) · [正文与资源](../MiMo-Code/packages/cli/src/tool/skill-content.ts#L9-L39) · [常量](../MiMo-Code/packages/cli/src/flag/flag.ts#L259-L269) · [GPT/Codex 工具入口](../MiMo-Code/packages/cli/src/session/prompt/gpt.txt#L135-L144)
- 模型需要找候选时可以发起 `skill_search({query})`，搜索范围是可供模型调用的集合。低分时返回候选供模型判断，高分时经权限检查直接附上第一名正文。 [搜索入口](../MiMo-Code/packages/cli/src/tool/skill-search.ts#L19-L81)
- 用户显式输入 `/skill-name` 时，常规会话会从授权后的用户可用集合识别名称并注入正文。这条路径可以使用设置了 `disable-model-invocation` 的 Skill。正文提供操作流程，后续读取或执行附属资源通过相应工具完成。 [显式调用入口](../MiMo-Code/packages/cli/src/session/prompt.ts#L7018-L7024) · [正文注入](../MiMo-Code/packages/cli/src/session/prompt.ts#L1533-L1576) · [模型主动调用限制](../MiMo-Code/packages/cli/src/tool/skill.ts#L50-L66)

Agent Skills 规范把模型接触的内容分成目录、说明和附属资源三层。MiMo 的代码值得记住的一点是，**文件何时被宿主读入内存、正文何时被发送给模型，是两件事**。 [Agent Skills 规范](https://agentskills.io/specification#progressive-disclosure)

## 用了 RAG 吗？

**有词法检索。把当前实现称为「Skill 路由与按需激活」最具体。** 直接调用 `skill(name)` 是键查找。`skill_search` 会搜索名称、别名、本地化别名与描述，用精确命中和 BM25 找到候选，加载的是选中 Skill 的整篇操作说明。这条链路没有向量索引，也没有把 Skill 正文切块后做相似度检索。按广义的「检索内容进入模型上下文」来讲，搜索后激活有检索增强的性质。做架构题时可以进一步区分检索目标：知识 RAG 通常按问题取事实或证据，Skill 搜索按任务选操作流程，同一个 Skill 也可以规定何时调用知识 RAG。 [词法排序源码](../MiMo-Code/packages/cli/src/skill/search.ts#L64-L132) · [面经中的 Skill 与 RAG 问法](https://www.agent-journey.cn/interview/alibaba-ai-13)

## 1,000 和 10,000 个 Skill 怎么办？

先问清楚数字代表的是**平台注册量**还是**一个会话同时可见的数量**。若平台有 10,000 个，当前项目只有 20 个可用，模型端的目录预算应按 20 个算。反过来，假设每项摘要连路径平均 80 token，1,000 个可见条目约占 8 万 token，10,000 个约占 80 万 token。这是估算，实际要用目标模型的 tokenizer 测量。现有搜索最多返回三个候选，但首轮目录代码会公告当前的完整可调用集合。 [目录公告与差分](../MiMo-Code/packages/cli/src/session/skill-catalog.ts#L73-L89) · [搜索结果上限](../MiMo-Code/packages/cli/src/flag/flag.ts#L259-L269) · [Agent Skills 客户端指南](https://agentskills.io/client-implementation/adding-skills-support)

| 场景 | 面试设计 | 怎样验证 |
| --- | --- | --- |
| 约 1,000 个 | 用项目、角色、权限先缩小候选池。目录超预算时，仅暴露常用条目与统一搜索入口。显式 ID 或无歧义别名走直接查找，任务描述走 BM25。预分词并缓存词频，必要时用内存倒排索引。给模型少量候选，按需加载正文。 | 对比改造前后的首轮输入 token、搜索 P95、Recall@K 和错选率。用冷启动与热缓存分别测。 |
| 约 10,000 个 | 把元数据注册表与正文存储拆开。变更时增量更新索引，搜索请求按权限、项目、兼容性与启用版本筛选。根据实测考虑索引持久化；若词法召回在同义表达上有缺口，再加向量召回与候选重排。用 ID 和版本加载正文，加载时重查权限。 | 加入别名冲突、相似 Skill、无匹配、跨项目隔离及更新删除样本。量化索引更新时间、误自动加载率和端到端任务成功率。 |

目录长度主要影响输入成本，文件遍历和解析影响宿主延迟，搜索算法影响路由延迟与准确率。三条链路要分别测量。即使接入向量库，只要首轮目录仍全量发送，输入 token 问题就还在。千级和万级也无需预设基础设施，实际分界由可见规模、更新率和延迟目标决定。 [现有扫描与解析](../MiMo-Code/packages/cli/src/skill/index.ts#L247-L291) · [现有搜索热路径](../MiMo-Code/packages/cli/src/skill/search.ts#L64-L114)

## 常见追问

- **两个 Skill 描述很像，模型总选错怎么办？** 先看正确 Skill 有没有进入候选。没进入就检查描述用词、别名和召回；进入后选错就补齐适用条件、输入产物和职责边界，针对近似候选做重排。建立相似 Skill 的对照样本，分别量召回和误激活。 [实在智能 Agent 面经](https://mj.mianlingai.com/interview/shizai-agent-second-round-2945408/)
- **超过阈值就是高置信度吗？** 当前阈值是内部启发式，不代表真实成功概率。精确名称与别名匹配得 1，BM25 第一名在查询覆盖率足够时也可能超过 0.85。面试设计中可对歧义别名、分数接近的候选推迟自动激活。 [阈值代码](../MiMo-Code/packages/cli/src/tool/skill-search.ts#L53-L75) · [BM25 达到阈值的测试](../MiMo-Code/packages/cli/test/skill/search.test.ts#L65-L73)
- **长对话压缩后怎样保住关键约束？** 在设计上保留目标、硬约束以及已激活 Skill 的 ID 与版本，在需要时重新加载，并在实际工具执行前落实硬规则。目录提醒只描述可用能力，不能替代任务状态。 [阿里淘天 Agent 面经](https://www.agent-journey.cn/interview/alibaba-ai-13)

搜索算法、阈值和复杂度详见 [02. MiMo Code 的 Skill 检索与路由](02-mimo-code-skill-search.md)。
