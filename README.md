# <img src="assets/brand/logo.svg" width="44" height="44" align="absmiddle" alt=""> AIGuide · AI 应用开发与 AI 编程

你好，我是 [JavaGuide](https://javaguide.cn/) 的作者。这里整理了我做 AI 应用和用 AI 写代码时积累的实战经验、原理解析和面试题。想给现有项目接入大模型，或是想用 Claude Code、Codex 改好手头的项目，都可以从这里开始。

- **AI 应用开发**：<https://javaguide.cn/ai/>
- **AI 编程实战**：<https://ai.javaguide.cn/>

## 目录

| 栏目 | 直达专题 |
| --- | --- |
| [AI 应用开发](#ai-应用开发) | [入门总览](#入门总览) · [学习路线](#学习路线与建议) · [面试题](#面试题) · [大模型基础](#大模型基础) · [AI Agent](#ai-agent) · [RAG](#rag检索增强生成) · [应用框架](#ai-应用框架) · [系统设计](#ai-系统设计) |
| [AI 编程技巧](#ai-编程技巧) | [AI 编程工具](#ai-编程工具) · [编辑器与开发工具](#编辑器与开发工具) · [Skills 与扩展](#skills-与扩展) |
| [AI 编程原理](#ai-编程原理) | [Claude Code 原理](#claude-code-原理) · [Pi 原理](#pi-原理) |
| [AI 编程实战](#ai-编程实战) | 老项目改造、全栈开发、性能排查与重构 · [补充阅读](#javaguide-主站补充阅读) |
| 项目资源 | [Agent Skills 安装](./skills/README.md#如何安装) · [内容概览与读者反馈](#内容概览与读者反馈) |

## AI 应用开发

### 入门总览

第一次接触大模型，建议先读 [AI 核心概念总览](https://javaguide.cn/ai/ai-core-concepts.html)。接下来可以试着给商城做一个售后助手，按下面的顺序边学边做。

1. **接入模型。** 从[大模型基础](#大模型基础)开始，让助手能流式回答问题，处理超时和输出截断。
2. **查退货规定。** 用 [RAG](#rag检索增强生成) 检索售后文档，让回答附上对应条款。
3. **查用户订单。** 给 [Agent](#ai-agent) 提供查单工具，让它在缺少订单号时先追问用户。
4. **接进现有项目。** 根据技术栈选择 [Java](#java) 或 [Python](#python) 框架，把检索、工具调用和会话记忆串起来。
5. **上线前做检查。** 对照 [AI 系统设计](#ai-系统设计)，看看怎么防止越权查单、控制调用成本、排查慢请求。

#### 学习路线与建议

- [2026 学习路线合集](https://javaguide.cn/roadmap/)
- [Java / Go 开发者的 AI 应用开发与 Agent 学习路线](https://javaguide.cn/roadmap/java-to-ai-roadmap.html)
- [后端开发者转型 AI Agent 学习建议](https://javaguide.cn/roadmap/backend-to-ai-agent-roadmap.html)
- [后端开发者的全栈学习路线](https://javaguide.cn/roadmap/full-stack-roadmap.html)

### [面试题](https://javaguide.cn/ai/interview-questions/)

| 文章 | 复习重点 |
| --- | --- |
| [AI 应用开发面试指南](https://javaguide.cn/ai/interview-questions/ai-interview-guide.html) | 怎样把大模型、RAG、Agent 和系统设计串成一条复习路线？ |
| [大模型基础面试题](https://javaguide.cn/ai/interview-questions/llm-interview-questions.html) | 如何处理上下文超限、校验结构化输出、核对评测答案？ |
| [AI Agent 面试题](https://javaguide.cn/ai/interview-questions/agent-interview-questions.html) | 为什么要用 Agent？怎么管理记忆、工具和任务状态？ |
| [Agent 项目面试实战](https://javaguide.cn/ai/interview-questions/agent-project-interview-guide.html) | 如何讲清架构选型、评测指标和一次失败案例的复盘？ |
| [RAG 面试题](https://javaguide.cn/ai/interview-questions/rag-interview-questions.html) | 如何确定切分策略，分别评估召回和重排效果？ |
| [AI 系统设计面试题](https://javaguide.cn/ai/interview-questions/ai-system-design-interview-questions.html) | Java 和 Python 服务如何协作？中断的任务怎么恢复？ |

### [大模型基础](https://javaguide.cn/ai/llm-basis/)

| 文章 | 关键问题 |
| --- | --- |
| [LLM 运行机制](https://javaguide.cn/ai/llm-basis/llm-operation-mechanism.html) | Token、上下文窗口和采样参数怎么影响输出？ |
| [大模型 API 调用](https://javaguide.cn/ai/llm-basis/llm-api-engineering.html) | SSE 连接中断后怎么取消请求？哪些失败可以重试？ |
| [结构化输出与 Function Calling](https://javaguide.cn/ai/llm-basis/structured-output-function-calling.html) | 如何约束 JSON 格式，校验模型传来的工具参数？ |
| [AI 应用评测体系](https://javaguide.cn/ai/llm-basis/llm-evaluation.html) | 怎么构建评测集，判断一次改动有没有提高回答质量？ |
| [大模型怎么选？](https://javaguide.cn/ai/llm-basis/llm-model-selection.html) | 同一批售后问题，为什么按实际用户提问的比例加权后，选型结论会变？ |

### [AI Agent](https://javaguide.cn/ai/agent/)

| 文章 | 关键问题 |
| --- | --- |
| [AI Agent 核心概念](https://javaguide.cn/ai/agent/agent-basis.html) | Agent Loop 如何决定下一步？什么时候用固定工作流就够了？ |
| [Agent 记忆系统](https://javaguide.cn/ai/agent/agent-memory.html) | 短期和长期记忆分别存什么？如何检索和清理？ |
| [多 Agent 协作](https://javaguide.cn/ai/agent/multi-agent.html) | 并行任务怎么拆分、共享状态和处理冲突？ |
| [提示词工程](https://javaguide.cn/ai/agent/prompt-engineering.html) | 如何用示例和任务分解改善输出，再用回归集验证效果？ |
| [上下文工程](https://javaguide.cn/ai/agent/context-engineering.html) | 如何分配 Token 预算，压缩后怎么找回任务约束？ |
| [Agent Skills](https://javaguide.cn/ai/agent/skills.html) | SKILL.md 如何按需加载？执行中怎么管理 Skill 版本？ |
| [MCP 协议](https://javaguide.cn/ai/agent/mcp.html) | Host、Client 和 Server 怎么配合？和 Function Calling 有什么关系？ |
| [Harness Engineering](https://javaguide.cn/ai/agent/harness-engineering.html) | 模型之外，谁负责工具、状态、验证和故障恢复？ |
| [Workflow、Graph 与 Loop](https://javaguide.cn/ai/agent/workflow-graph-loop.html) | 文章审核流程里的节点、条件分支和循环怎么设计？ |
| [Loop Engineering](https://javaguide.cn/ai/agent/loop-engineering.html) | 代码改了几轮还没通过测试，什么时候该停下来？ |

### [RAG（检索增强生成）](https://javaguide.cn/ai/rag/)

| 文章 | 关键问题 |
| --- | --- |
| [RAG 基础概念](https://javaguide.cn/ai/rag/rag-basis.html) | 知识库问答什么时候用检索、长上下文或微调？ |
| [文档处理与切分](https://javaguide.cn/ai/rag/rag-document-processing.html) | 怎样切分 PDF、表格和图片，才能保留完整语义？ |
| [向量索引与向量数据库](https://javaguide.cn/ai/rag/rag-vector-store.html) | HNSW 和 IVFFLAT 怎么选？什么时候需要单独部署向量库？ |
| [知识库文档更新](https://javaguide.cn/ai/rag/rag-knowledge-update.html) | 文档改版后，怎样增量更新、去重和回滚？ |
| [GraphRAG](https://javaguide.cn/ai/rag/graphrag.html) | 哪些问题需要借助实体关系和社区摘要来回答？ |
| [检索优化](https://javaguide.cn/ai/rag/rag-optimization.html) | 答非所问时，该改查询、召回、重排还是上下文？ |
| [RAG 评测与线上观测](https://javaguide.cn/ai/rag/rag-evaluation.html) | 怎样分别衡量检索、生成和拒答质量？ |
| [Embedding 与 Reranker 选型](https://javaguide.cn/ai/rag/embedding-reranker.html) | 如何逐题比较候选模型，判断效果提升是否值得增加成本？ |

### [AI 应用框架](https://javaguide.cn/ai/framework/)

先读 [AI 应用框架核心概念与选型](https://javaguide.cn/ai/framework/ai-framework-selection.html)，了解直接调用模型 SDK 和使用框架的区别。已经选好技术栈，可以直接看对应的实现。

#### Java

| 框架 | 阅读重点 |
| --- | --- |
| [Spring AI](https://javaguide.cn/ai/framework/spring-ai.html) | ChatClient 和 Advisor 怎样组织检索、会话记忆和工具调用？ |
| [LangChain4j](https://javaguide.cn/ai/framework/langchain4j.html) | AI Services 怎样通过动态代理把 Java 接口调用变成模型请求？ |
| [Spring AI Alibaba](https://javaguide.cn/ai/framework/spring-ai-alibaba.html) | 如何用 ReactAgent 和图编排实现并行处理与人工审批？ |
| [AgentScope Java](https://javaguide.cn/ai/framework/agentscope-java.html) | 同一个 ReActAgent 服务多个会话时，怎么中断指定的一次调用？ |

#### Python

| 框架 | 阅读重点 |
| --- | --- |
| [LangChain](https://javaguide.cn/ai/framework/langchain.html) | Runnable 如何串起提示词、模型和输出解析器？ |
| [LangGraph](https://javaguide.cn/ai/framework/langgraph.html) | 并行节点如何合并状态？任务中断后怎么从检查点恢复？ |
| [LlamaIndex](https://javaguide.cn/ai/framework/llamaindex.html) | 从文档索引到答案合成，怎么根据引用编号找回原文？ |
| [OpenAI Agents SDK](https://javaguide.cn/ai/framework/openai-agents-sdk.html) | Runner 如何执行工具？任务移交和把 Agent 当作工具调用有什么区别？ |

### [AI 系统设计](https://javaguide.cn/ai/system-design/)

| 文章 | 关键问题 |
| --- | --- |
| [AI 应用系统设计](https://javaguide.cn/ai/system-design/ai-application-architecture.html) | 从 Demo 到生产环境，模型、检索和业务服务怎么分工？ |
| [LLM 与 Agent 安全实战](https://javaguide.cn/ai/system-design/llm-security.html) | 如何防范提示词注入、工具越权和敏感数据泄露？ |
| [大模型网关](https://javaguide.cn/ai/system-design/llm-gateway.html) | 如何路由到不同模型，处理限流、降级和成本控制？ |
| [AI 可观测性与 Trace](https://javaguide.cn/ai/system-design/ai-observability.html) | 请求变慢时，怎样定位到具体的模型调用、工具或重试？ |
| [AI 语音技术](https://javaguide.cn/ai/system-design/ai-voice.html) | 怎样串起 ASR、TTS 和实时语音 Agent，处理打断和延迟？ |

[返回目录](#目录)

## AI 编程

[AI 编程实战指南](https://ai.javaguide.cn/) · [全部文章](https://ai.javaguide.cn/articles/) · [命令速查](https://ai.javaguide.cn/commands/)

### [AI 编程技巧](https://ai.javaguide.cn/tools/)

#### AI 编程工具

| 文章 | 可以跟着做什么 |
| --- | --- |
| [Claude Code 使用指南](https://ai.javaguide.cn/tools/claude-code/guide/) | 配置项目权限，用 [Agent View](https://ai.javaguide.cn/tools/claude-code/guide/#用-agent-view-管理多个后台会话) 管理多个后台会话。 |
| [Claude Code 常用命令](https://ai.javaguide.cn/tools/claude-code/commands/) | 用 `/simplify`、`/loop` 和 `/batch` 审查改动、定期检查和批量重构。 |
| [CLAUDE.md 和 AGENTS.md](https://ai.javaguide.cn/tools/claude-code/claude-md/) | 把项目规则写进仓库，按目录拆分不同模块的要求。 |
| [Codex 使用指南](https://ai.javaguide.cn/tools/codex/guide/) | 从第一条任务描述开始，练习拆解需求、配置工具和验收代码。 |
| [Gemini 与 Antigravity](https://ai.javaguide.cn/tools/gemini/) | 跟着知识书架案例练习审方案、批注代码和验收页面等 15 个技巧。 |
| [DeepSeek Harness 使用指南](https://ai.javaguide.cn/tools/deepseek/guide/) | 搜索历史会话、排查上下文、拆分并行任务，了解 Cordis 插件机制。 |
| [oh-my-pi 使用指南](https://ai.javaguide.cn/tools/oh-my-pi/) | 安装终端编程助手，试用 Hashline、语言服务和多模型路由。 |
| [Vibe Coding 实用技巧](https://ai.javaguide.cn/tools/the-cool-tricks-for-vibe-coding/) | 用 Git 和任务拆分减少多轮修改后的返工。 |
| [Spec Coding 规范驱动编程](https://ai.javaguide.cn/tools/spec-coding/) | 写代码前先约定需求、约束和验收条件。 |

#### 编辑器与开发工具

| 文章 | 使用场景 |
| --- | --- |
| [OpenIDEA 的 8 个 Java 开发技巧](https://ai.javaguide.cn/tools/openidea/) | 用 IDEA 快捷键查接口、调试代码，审查 AI 对分页接口的修改。 |
| [T3 Code 和 Orca 怎么选？](https://ai.javaguide.cn/tools/t3-code/) | 用两个项目对比会话接力和分屏调试。 |
| [Ghostty 终端配置](https://ai.javaguide.cn/tools/ghostty/) | 配置字体、分屏、快速唤起和 SSH，搭配 Claude Code 和 Codex 使用。 |
| [在 IDEA 中使用 Claude Code 和 Codex](https://ai.javaguide.cn/tools/cc-guide/) | 通过 CC GUI 连接编程助手，在编辑器里查看代码差异。 |
| [用 Obsidian 和 Codex 搭建知识库](https://ai.javaguide.cn/tools/obsidian/) | 整理技术笔记、核对新资料，再根据笔记模拟面试。 |

#### Skills 与扩展

| 文章 | 使用场景 |
| --- | --- |
| [AI 编程 Skills 推荐](https://ai.javaguide.cn/tools/programmer-essential-skills/) | 按需求分析、测试驱动开发、代码审查和前端设计挑选 Skill。 |
| [Skills 的选型与精简](https://ai.javaguide.cn/tools/skill-selection-and-pruning/) | 根据使用频率和重复程度决定哪些 Skill 值得保留。 |
| [mattpocock/skills 使用指南](https://ai.javaguide.cn/tools/mattpocock-skills/) | 用需求访谈、SDK 升级和订单导出案例练习资料核实和故障诊断。 |
| [用 3 个 Skill 画技术图](https://ai.javaguide.cn/tools/xg-tech-diagrams/) | 按用途选择 draw.io、SVG 或 AI 生图，附样图、源文件和提示词。 |
| [10 款 DeepSeek Harness 插件与客户端](https://ai.javaguide.cn/tools/deepseek/plugins/) | 切换模型、批注计划、分析上下文或在手机上接着工作。 |

### [AI 编程原理](https://ai.javaguide.cn/principles/)

#### Claude Code 原理

1. [上下文管理](https://ai.javaguide.cn/principles/claude-code/context-management/) — 上下文窗口的预算花在哪里，什么时候会触发压缩？
2. [记忆系统](https://ai.javaguide.cn/principles/claude-code/memory/) — CLAUDE.md、Auto Memory 和子代理记忆各自保留哪些信息？
3. [Skills 加载机制](https://ai.javaguide.cn/principles/claude-code/skills/) — 一条 Skill 指令如何被发现并进入上下文？
4. [Hooks 与自动化工作流](https://ai.javaguide.cn/principles/claude-code/hooks/) — 如何在工具调用前后执行检查、格式化代码和发送通知？
5. [多 Agent 协作机制](https://ai.javaguide.cn/principles/claude-code/multi-agent/) — Subagent、Subtask、Fork 和 Agent Teams 如何分配任务和权限？

#### Pi 原理

1. [Pi 架构全景](https://ai.javaguide.cn/principles/pi/architecture/) — 一条修复指令如何触发读文件、改代码和跑测试？
2. [Agent Loop](https://ai.javaguide.cn/principles/pi/agent-loop/) — 用户中途追加的指令，模型在哪一轮能看到？
3. [多模型适配](https://ai.javaguide.cn/principles/pi/ai/) — pi-ai 如何统一工具调用格式，切换模型后如何转换历史消息？
4. [工具调用](https://ai.javaguide.cn/principles/pi/tools/) — 两次编辑同时修改一个文件，怎样避免互相覆盖？
5. [会话管理](https://ai.javaguide.cn/principles/pi/session/) — 追加写入的 JSONL 记录如何组成一棵会话树？
6. [上下文工程](https://ai.javaguide.cn/principles/pi/context-engineering/) — 压缩历史消息时，如何保留最初的验收条件？
7. [扩展机制](https://ai.javaguide.cn/principles/pi/extensions/) — 扩展如何拦截文件写入？Skills、Extensions 和 MCP 怎么选？
8. [Pi Durable 与崩溃恢复](https://ai.javaguide.cn/principles/pi/durable/) — 进程重启后如何恢复任务，避免重复提交报告？

### [AI 编程实战](https://ai.javaguide.cn/projects/)

| 项目案例 | 工具与模型 | 实战任务 |
| --- | --- | --- |
| [改造三个老项目](https://ai.javaguide.cn/projects/codex-astra/) | Codex + GPT-6.3 Astra | 优化插件搜索、改造游戏、完善专注工具。 |
| [用照片还原 3D 书桌](https://ai.javaguide.cn/projects/codex-blender/) | Codex + Blender | 用 Python 脚本建模，给手机支架加上可调卡槽。 |
| [订单分析与全局搜索](https://ai.javaguide.cn/projects/step-5/) | Step 5 | 用 18 笔订单验算金额和导出结果，再给老网站加搜索。 |
| [图片素材库的会话隔离](https://ai.javaguide.cn/projects/image-upload-isolation/) | Claude Code + GLM-5.3 | 在没有登录系统的项目中排查跨会话访问问题。 |
| [全栈、Java 与游戏开发](https://ai.javaguide.cn/projects/kimi-k3/) | Kimi K3 | 搭建热点追踪系统、改造 Java 项目、试做动作游戏。 |
| [Redis 性能排查](https://ai.javaguide.cn/projects/cc-m3/) | Claude Code + MiniMax M3 | 从监控数据追到 SCAN 的游标实现。 |
| [代码审计与数据库迁移](https://ai.javaguide.cn/projects/deepseek-v4-claude-code/) | Claude Code + DeepSeek V4 | 用五个任务比较 V4-Pro 和 V4-Flash 的表现。 |
| [JVM 诊断与慢查询治理](https://ai.javaguide.cn/projects/jvm-diagnosis/) | Claude Code + GLM-5.1 | 搭建诊断助手，优化耗时 18 秒的慢查询。 |
| [Redis 排障与跨语言重构](https://ai.javaguide.cn/projects/redis-debug/) | Trae + MiniMax | 排查连接池耗尽问题，用 Go 重写 Redis 源码片段。 |
| [深分页优化与退款重构](https://ai.javaguide.cn/projects/idea-qoder-plugin/) | IDEA + Qoder | 定位慢接口，逐步改造老项目的退款逻辑。 |

#### JavaGuide 主站补充阅读

- [AI 编程选 CLI 还是 IDE？按任务选择更合适的工作流](https://javaguide.cn/ai-coding/practices/cli-vs-ide.html)
- [10 道 AI 编程相关的开放性面试问题](https://javaguide.cn/ai-coding/practices/ai-ide.html)

[返回目录](#目录)

## 内容概览与读者反馈

![AIGuide 内容概览，大量配图](https://oss.javaguide.cn/github/aiguide/aiguide-overview.png)

感谢读者朋友们的反馈和推荐。项目会持续更新，欢迎 Star，也欢迎提 Issue 一起补充。

![AIGuide 收到了很多读者朋友的好评和推荐](https://oss.javaguide.cn/github/aiguide/ai-guide-received-many-positive-reviews-and-recommendations-from-readers.png)
