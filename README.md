# AI 应用开发

你好，我是 [JavaGuide](https://javaguide.cn/) 的作者。最近这段时间，我一直在补 AI 应用开发、AI 编程实战和 AI 面试这几块内容。

这份开源指南写给所有想系统学习 **AI 应用开发与 AI 工程化落地** 的同学：后端、前端、测试、架构师、技术管理者、产品技术同学都可以看。你不需要先转算法岗，也不需要一上来就啃训练框架和论文公式；这里重点放在 LLM、Agent、RAG、MCP、Prompt、评测、系统设计、Claude Code、Codex 这些做应用时会真正用到的东西。

如果你本来是 Java / Go 后端，会更容易把高并发、缓存、数据库、消息队列、可观测性这些经验迁移过来；如果你是前端、测试或产品技术方向，也可以从 Prompt、RAG、Agent、AI Coding、评测和系统设计切入，理解一个 AI 功能从 Demo 到上线到底要补哪些环节。

- **项目地址**：<https://github.com/Snailclimb/AIGuide>
- **AI 应用开发专题（在线阅读）**：<https://javaguide.cn/ai/>
- **AI 编程专题**：<https://javaguide.cn/ai-coding/>

目前每篇文章都会尽量配上真实工程场景、关键参数、踩坑点和图解。内容还在持续更新，有帮助的话欢迎 Star，也欢迎提 Issue 一起补充。

![AIGuide 内容概览，大量配图](https://oss.javaguide.cn/github/aiguide/aiguide-overview.png)

发布之后，收到了不少读者朋友的反馈和推荐。感谢大家，我会继续维护。

![AIGuide 收到了很多读者朋友的好评和推荐](https://oss.javaguide.cn/github/aiguide/ai-guide-received-many-positive-reviews-and-recommendations-from-readers.png)

## Agent Skills

我平时写技术文章用的两个配图 Skill 放在 [xg-tech-diagrams](https://github.com/Snailclimb/xg-tech-diagrams) 一起维护。想直接给文章配图、对比画风，可以用 `xg-tech-diagrams`。想保留源文件，后续自己拖动节点、修改连线，可以用 `xg-drawio`。

```bash
npx skills add Snailclimb/xg-tech-diagrams --skill xg-drawio
```

原来的 [drawio-chart](./skills/drawio-chart/README.md) 已改名为 `xg-drawio`，更新后请用 `$xg-drawio` 调用。Java 编码规范 [java-coding-standards](./skills/java-coding-standards) 继续在本仓库维护。

```bash
npx skills add Snailclimb/AIGuide --skill java-coding-standards
```

更多用法见 [Skills 安装说明](./skills/README.md#如何安装)。

## 怎么读

如果你是第一次系统学 AI 应用开发，建议按这个顺序走：

1. 先看 **大模型基础**：把 Token、上下文窗口、采样参数、API 调用、结构化输出和评测搞清楚。
2. 再看 **RAG**：企业知识库问答最常见，坑也最多，文档处理、向量检索、更新链路和评测都得补。
3. 接着看 **AI Agent**：从工具调用和记忆入手，再看上下文工程、MCP、Skills、工作流编排和 Harness Engineering。
4. 用 Java 开发时，可以先看 **Java AI 框架**里的 Spring AI 实战，把检索、会话记忆和工具调用接进同一条业务链路。
5. 最后看 **AI 系统设计**：把 Demo 放进生产环境，处理网关、限流、fallback、成本、观测、安全和灰度。

AI Coding 不是另一条完全独立的线。它更像是日常研发方式的升级，写业务代码、改前端页面、补测试、做重构、查线上问题都能用。建议一边学 AI 应用开发，一边用 Claude Code、Codex、Cursor、Trae 这类工具练起来。

## 学习路线与建议

- [学习路线合集（2026 最新版）](https://javaguide.cn/roadmap/)：统一整理 Java 后端、AI 应用开发、AI Agent 和全栈方向的系统学习建议。
- [Java/Go 开发者 AI 应用开发与 Agent 学习路线（2026 最新版）](https://javaguide.cn/roadmap/java-to-ai-roadmap.html)：面向后端开发者，按大模型基础、LLM API、Prompt、RAG、Agent、工程化和项目实战拆解学习路径。
- [后端开发者转型 AI Agent 学习建议（2026 最新版）](https://javaguide.cn/roadmap/backend-to-ai-agent-roadmap.html)：先判断是否适合转型，再看 Java AI 与 Python AI 怎么选、能投什么岗位、应该如何学习。
- [后端开发者全栈学习路线（2026 最新版）：AI 时代如何补齐前端和交付能力](https://javaguide.cn/roadmap/full-stack-roadmap.html)：结合 AI 编程工具，补齐前端、接口联调、权限、部署和独立交付能力。
- [AI 核心概念总览：LLM、Agent、RAG、MCP 与系统设计](https://javaguide.cn/ai/ai-core-concepts.html)：串联大模型、Agent、RAG、MCP、评测与系统设计，建立整体知识框架。

## 面试题

- [AI 应用开发面试题专题](https://javaguide.cn/ai/interview-questions/)：按大模型基础、AI Agent、RAG 和 AI 系统设计组织复习路线。
- [AI 应用开发面试指南](https://javaguide.cn/ai/interview-questions/ai-interview-guide.html)：把 LLM、RAG、Agent、系统设计这几条线串起来，适合系统复盘。
- [大模型基础面试题总结](https://javaguide.cn/ai/interview-questions/llm-interview-questions.html)：覆盖上下文窗口、API 调用、结构化输出，以及怎么核验合成的评测题和参考答案。
- [AI Agent 面试题总结](https://javaguide.cn/ai/interview-questions/agent-interview-questions.html)：从工具调用、记忆和 MCP 讲到上下文压缩核验、Skill 版本管理、Graph 选型与失败处理。
- [RAG 面试题总结](https://javaguide.cn/ai/interview-questions/rag-interview-questions.html)：覆盖文档切分、混合检索、GraphRAG 和评测，也讲怎么分别比较 Embedding 与 Reranker。
- [AI 系统设计面试题总结](https://javaguide.cn/ai/interview-questions/ai-system-design-interview-questions.html)：覆盖 Spring AI、Java 与 Python Agent 服务协作、任务状态恢复、网关和 Trace 排查。
- [Agent 项目面试怎么讲？从系统架构、技术选型到 Badcase 复盘](https://javaguide.cn/ai/interview-questions/agent-project-interview-guide.html)：从系统架构、技术选型、工具治理和评测指标讲到 Badcase 复盘，准备 Agent 项目深挖。

## 大模型基础

- [大模型基础专题](https://javaguide.cn/ai/llm-basis/)：从模型运行机制、API 调用、结构化输出到 AI 应用评测，先把调用链路看明白。
- [LLM 运行机制：Token、上下文窗口与采样参数怎么影响输出](https://javaguide.cn/ai/llm-basis/llm-operation-mechanism.html)：把 Token、上下文窗口、Temperature、Top-p、Max Tokens 这些基础概念讲透。
- [大模型 API 调用工程实践：流式输出、重试、限流与结构化返回](https://javaguide.cn/ai/llm-basis/llm-api-engineering.html)：从一次后端请求入手，拆解 SSE 流式返回、超时与取消、重试边界和调用观测。
- [大模型结构化输出：从 JSON 契约到 Function Calling 落地](https://javaguide.cn/ai/llm-basis/structured-output-function-calling.html)：分清 JSON Mode、JSON Schema 和 Structured Outputs，再看工具调用参数如何在服务端校验。
- [AI 应用评测体系：从 Golden Set 构建到线上灰度闭环](https://javaguide.cn/ai/llm-basis/llm-evaluation.html)：从构建评测集、核验合成题和参考答案，讲到 LLM-as-Judge、Trace 回放和 CI 回归。

## AI Agent

- [AI Agent 专题](https://javaguide.cn/ai/agent/)：从 Agent 基础概念、Memory、Prompt、Context 到 MCP、Skills 和 Harness Engineering。
- [AI Agent 核心概念：Agent Loop、Plan-and-Execute、结构化任务契约、Agentic Workflows、Tools 注册](https://javaguide.cn/ai/agent/agent-basis.html)：从一次工具调用认识 Agent Loop，再比较几种常见范式和固定工作流的适用场景。
- [AI Agent 记忆系统：短期记忆、长期记忆与记忆演化机制](https://javaguide.cn/ai/agent/agent-memory.html)：拆解记忆的写入、检索和清理，比较 Markdown 与向量检索的用法，并说明怎么用 Trace 排查记忆问题。
- [大模型提示词工程（Prompt Engineering）是什么？提示词技巧有哪些？](https://javaguide.cn/ai/agent/prompt-engineering.html)：从提示词四要素讲到少样本、任务分解和结构化输出，并用回归集验证提示词修改。
- [上下文工程(Context Engineering) 是什么？和 Prompt Engineering 有什么区别？](https://javaguide.cn/ai/agent/context-engineering.html)：一次模型调用前怎么组装上下文、分配 Token 预算，以及压缩后怎么核对任务约束和未完成事项。
- [Agent Skills 是什么？和 Prompt、MCP 到底差在哪？](https://javaguide.cn/ai/agent/skills.html)：从 `SKILL.md` 的组织、按需加载和工作流设计，讲到运行中的任务如何绑定 Skill 版本。
- [什么是 Model Context Protocol (MCP)？和 Function Calling、Agent 什么关系？](https://javaguide.cn/ai/agent/mcp.html)：沿一次调用梳理 Host、Client 和 Server 的分工，并比较 stdio 与 Streamable HTTP 的接入方式。
- [Harness 是什么？Harness Engineering 六层架构与 Agent 工程实践](https://javaguide.cn/ai/agent/harness-engineering.html)：从 Agent = Model + Harness 出发，结合团队实践讲清上下文、工具、状态、验证和故障恢复。
- [AI 工作流中的 Workflow、Graph 与 Loop：从概念到实现](https://javaguide.cn/ai/agent/workflow-graph-loop.html)：结合 Spring AI Alibaba Graph 的文章审核案例，说明节点、条件边、状态与循环怎么配合。
- [多 Agent 协作系统设计：任务拆分、状态共享、冲突处理与失败恢复](https://javaguide.cn/ai/agent/multi-agent.html)：怎样把任务拆成可验收的契约，处理并行冲突，并在部分失败后恢复或降级。
- [Loop Engineering 是什么？为什么说它是新瓶装旧酒？](https://javaguide.cn/ai/agent/loop-engineering.html)：用代码 Agent 的外层循环说明每轮怎么触发、拿什么验证，以及何时该停止或转人工。

## RAG（检索增强生成）

- [RAG 专题](https://javaguide.cn/ai/rag/)：围绕企业知识库问答，梳理文档处理、向量数据库、GraphRAG、检索优化和知识库更新。
- [RAG 基础概念：检索、生成与工程取舍](https://javaguide.cn/ai/rag/rag-basis.html)：从一次检索和生成看 RAG 怎么工作，再比较它与传统搜索、长上下文、微调的适用场景。
- [RAG 文档处理与切分策略：从解析、清洗、Chunking 到多模态内容处理](https://javaguide.cn/ai/rag/rag-document-processing.html)：沿文档入库链路看解析、清洗、分块和分层校验，处理 PDF、表格和图片里的信息。
- [RAG 向量索引算法和向量数据库](https://javaguide.cn/ai/rag/rag-vector-store.html)：HNSW、IVFFLAT、pgvector、Milvus、Elasticsearch 等怎么选。
- [RAG 知识库文档如何更新：增量更新、版本控制、去重与全量重建](https://javaguide.cn/ai/rag/rag-knowledge-update.html)：文档变更后怎么同步、去重、回滚、灰度和监控。
- [GraphRAG：用图结构补充向量检索](https://javaguide.cn/ai/rag/graphrag.html)：看实体、关系与社区摘要怎样支持不同问题，并了解引入图结构的成本。
- [RAG 优化：从召回、重排到上下文工程](https://javaguide.cn/ai/rag/rag-optimization.html)：用失败样本定位问题，再判断该改查询、召回、重排还是上下文。
- [RAG 评测：从离线数据集到线上可观测性](https://javaguide.cn/ai/rag/rag-evaluation.html)：构建评测集，分别检查检索、生成和拒答质量，并结合版本比较与线上观测指导优化。
- [Embedding 与 Reranker 怎么选？从候选约束到逐题比较](https://javaguide.cn/ai/rag/embedding-reranker.html)：筛选候选模型，分别比较召回与重排，并结合逐题结果和成本决定是否更换。

## Java AI 框架

- [Java AI 框架专题](https://javaguide.cn/ai/framework/)：沿业务请求理解 Java AI 组件与应用职责。
- [Spring AI 应用实践：从知识库问答到工具调用](https://javaguide.cn/ai/framework/spring-ai.html)：以售后助手为例，讲解 ChatClient、Advisor、会话记忆、检索、工具调用与流式返回。

## AI 系统设计

- [AI 系统设计专题](https://javaguide.cn/ai/system-design/)：把 Prompt Demo 放进真实后端系统里看，重点关注架构、模型网关、语音链路、可观测、评测和安全治理。
- [AI 应用系统设计：从 Prompt Demo 到生产级架构](https://javaguide.cn/ai/system-design/ai-application-architecture.html)：拆解模型网关、检索、记忆和工具调用在生产链路里的分工，以及 Java 业务服务如何与 Python Agent 服务协作。
- [大模型网关详解：多模型路由、Fallback、限流与成本控制](https://javaguide.cn/ai/system-design/llm-gateway.html)：多供应商适配、模型路由、fallback、限流配额、Token 预算、成本归因和审计。
- [AI 语音技术详解：从 ASR、TTS 到实时语音 Agent 的工程化落地](https://javaguide.cn/ai/system-design/ai-voice.html)：ASR、TTS、VAD、打断处理、低延迟优化和实时语音 Agent。
- [AI 可观测性与 Trace：如何还原 Agent 的完整执行过程](https://javaguide.cn/ai/system-design/ai-observability.html)：用 Trace 排查答错或变慢的请求，区分上下文增长、模型调用次数、工具耗时和重试带来的影响。
- [LLM/Agent 安全实战：从 Prompt Injection、工具越权到沙箱隔离](https://javaguide.cn/ai/system-design/llm-security.html)：覆盖 Prompt Injection、工具越权、MCP 授权、敏感数据、沙箱隔离和安全评测。

## AI 编程

- [AI 编程实践指南](https://javaguide.cn/ai-coding/)：系统整理 Claude Code、Codex、AI IDE、CLI Agent、上下文管理和 AI 辅助开发工作流。
- [AI 编程面试题（10 道）](https://javaguide.cn/ai-coding/practices/ai-ide.html)：Cursor、Claude Code、Skills、Spec Coding、AI 对开发工作的影响等问题。

### 工具与工作流

- [Vibe Coding 实用技巧](https://javaguide.cn/ai-coding/practices/the-cool-tricks-for-vibe-coding.html)：从 Git、Spec、上下文、任务拆分和多 Agent 协作几个角度讲怎么少踩坑。
- [Claude Code 使用指南](https://javaguide.cn/ai-coding/practices/claudecode-tips.html)：Claude Code 的配置、常用工作流、Sub-Agent、多实例协作和上下文管理。
- [CLAUDE.md 最佳实践](https://javaguide.cn/ai-coding/practices/claude-md-best-practices.html)：把项目规则写给 AI 看，避免每次都从零解释仓库。
- [Claude Code 常用命令](https://javaguide.cn/ai-coding/practices/claudecode-commands.html)：按代码审查、周期检查、目标验收和批量修改选命令。
- [AI 编程 Skills 选型清单](https://javaguide.cn/ai-coding/practices/programmer-essential-skills.html)：按手头任务挑 Skill，判断哪些值得常备，哪些碰到具体技术栈时再装。
- [Codex 使用指南](https://javaguide.cn/ai-coding/practices/codex-best-practices.html)：Codex 的配置、AGENTS.md、任务拆解、验证和安全边界。
- [AI 编程选 CLI 还是 IDE？](https://javaguide.cn/ai-coding/practices/cli-vs-ide.html)：从改接口、调页面和审 Diff 三件事看 CLI 与 IDE 各自适合什么任务。
- [15 个 Gemini 和 Antigravity 实用技巧](https://javaguide.cn/ai-coding/practices/gemini-antigravity-tips.html)：用订单和评论审核场景说明怎么审方案、批注代码、验收页面和维护项目规则。
- [DeepSeek Harness 使用指南与原理](https://javaguide.cn/ai-coding/practices/deepseek-harness-guide.html)：从证据验收、会话搜索和上下文排查等用法，讲到 Cordis 插件机制。
- [10 个值得装的 DeepSeek Harness 插件](https://javaguide.cn/ai-coding/practices/deepseek-harness-plugins.html)：按终端切换、计划批注、上下文分析和手机接续等需求选插件或客户端。
- [Claude Code Agent View：多会话并行管理实战](https://javaguide.cn/ai-coding/practices/claudecode-agentview.html)：多个 Agent 会话并行时，怎么管理状态、权限确认和任务进度。
- [Spec Coding 规范驱动编程实战：从 Vibe Coding 到 AI 代码规范](https://javaguide.cn/ai-coding/practices/spec-coding.html)：用 Spec 把需求、约束、验收标准写清楚，再让 AI 动手。
- [Ghostty 终端配置](https://javaguide.cn/ai-coding/practices/ghostty.html)：配置字体主题、分屏、Quick Terminal 和 Shell Integration，搭好 CLI Agent 的终端工作台。
- [oh-my-pi 终端编码代理](https://javaguide.cn/ai-coding/practices/oh-my-pi.html)：了解 Hashline、LSP/DAP、内置工具、多模型路由和安装配置。
- [AI 编程 Skills 的选型与精简](https://javaguide.cn/ai-coding/practices/skill-selection-and-pruning.html)：结合实际使用判断哪些 Skill 值得保留，以及如何精简 Skill 列表。
- [mattpocock/skills 使用指南](https://javaguide.cn/ai-coding/practices/mattpocock-skills.html)：用知识库面试、SDK 升级和订单导出的例子，说明需求访谈、资料核实、故障诊断和代码审查分别适合用哪个 Skill。
- [用 draw.io Skill 画技术图](https://javaguide.cn/ai-coding/practices/drawio-chart-skill.html)：用 Agent 生成可编辑的流程图、架构图和模块关系图，保留可维护的 draw.io 源文件。
- [在 IDEA 中使用 Claude Code 和 Codex](https://javaguide.cn/ai-coding/project/cc-guide.html)：以 CC GUI v0.4.7 为例，介绍插件安装、认证、Diff 查看和常用能力。

### Claude Code 原理进阶

- [Claude Code 上下文管理](https://javaguide.cn/ai-coding/principles/claude-code-context-management.html)：窗口预算、Context Rot、渐进式压缩、Sub-agent 隔离与长任务状态管理。
- [Claude Code 记忆系统](https://javaguide.cn/ai-coding/principles/claude-code-memory.html)：梳理 CLAUDE.md、规则文件、Auto Memory、Subagent Memory 和第三方记忆插件的分工。
- [Claude Code Skills 加载机制](https://javaguide.cn/ai-coding/principles/claude-code-skills.html)：理解 Skills 的文件结构、发现加载、动态上下文、安全限制和 Subagent 配合方式。
- [Claude Code Hooks 与自动化工作流](https://javaguide.cn/ai-coding/principles/claude-code-hooks.html)：通过生命周期钩子实现风险拦截、自动格式化、通知与可审计的自动化工作流。
- [Claude Code 多 Agent 协作机制](https://javaguide.cn/ai-coding/principles/claude-code-multi-agent.html)：区分 Subagent、Subtask、Fork 与 Agent Teams，理解上下文隔离、权限回流和协作成本。

### 项目实战

- [IDEA + Qoder：接口优化与代码重构](https://javaguide.cn/ai-coding/cases/idea-qoder-plugin.html)：JetBrains 用户怎么在 IDEA 里用 AI 做接口优化和代码重构。
- [Trae + MiniMax：Redis 排障与跨语言重构](https://javaguide.cn/ai-coding/cases/trae-m2.7.html)：用 Trae 接入大模型，处理 Redis 问题和跨语言改造。
- [Claude Code + GLM-5.1：JVM 诊断与慢查询治理](https://javaguide.cn/ai-coding/cases/cc-glm5.1.html)：Claude Code 接入 GLM-5.1，做 JVM 诊断和慢 SQL 治理。
- [Claude Code + DeepSeek V4：代码审计与数据库迁移](https://javaguide.cn/ai-coding/cases/deepseek-v4-claude-code.html)：看 DeepSeek V4 在代码审计、数据库迁移、多模型协作里的表现。
- [Claude Code + MiniMax M3：Redis 排障与监控面板](https://javaguide.cn/ai-coding/cases/cc-m3.html)：用长上下文和编码模型处理更完整的工程任务。
- [Kimi K3：全栈项目、Java 改造与游戏 Demo](https://javaguide.cn/ai-coding/cases/kimi-k3.html)：通过全栈热点追踪系统、Java 项目改造和游戏 Demo，观察长程任务与复杂工程交付表现。
