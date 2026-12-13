# AIGuide Skills

本仓库维护 Java 编码规范。技术配图相关的 Skill 已迁到 [xg-tech-diagrams](https://github.com/Snailclimb/xg-tech-diagrams)。安装时请选包含以下文件的独立目录。

```text
skill-name/
├── SKILL.md
└── agents/
    └── openai.yaml
```

这些 skill 主要面向 Codex、Claude Code、Cursor 等支持 Skills 机制的 AI Coding Agent。

## 如何安装

### 方式一：使用 Skills CLI 安装

适合已经在使用 [skills.sh](https://skills.sh/) / `npx skills` 生态的用户。

在项目目录执行命令，用 `--skill` 指定要装的 Skill，例如 `xg-drawio`：

```bash
npx skills add Snailclimb/xg-tech-diagrams --skill xg-drawio
```

如果用 Codex，可以加上 `--agent codex --yes`，指定安装目标并跳过交互：

```bash
npx -y skills add Snailclimb/xg-tech-diagrams --skill xg-drawio --agent codex --yes
```

安装 Java 编码规范时使用下方的 AIGuide 命令。在项目范围安装时，Codex 与部分 Agent 共用 `.agents/skills/`，这些工具也可能读到同一份 Skill。安装参数和目标目录见 [Skills CLI 官方文档](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)和[支持的 Agent 列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。

### 方式二：在 Codex 中直接从 GitHub 安装

如果本机装有 Codex 的 `skill-installer` 脚本，可以用 `--path` 指定仓库内的 Skill 目录。例如：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo Snailclimb/xg-tech-diagrams \
  --path skills/xg-drawio
```

安装 Java 编码规范时，把 `--repo` 换成 `Snailclimb/AIGuide`，`--path` 换成 `skills/java-coding-standards`。安装后重启 Codex 即可加载新 Skill。

## 如何使用

安装完成后，通常可以直接在对话里显式引用 skill：

```text
使用 $xg-drawio 生成一个用户登录流程图，并导出为 PNG。
```

如果当前 Agent 支持隐式触发，也可以只描述任务，让它自动选择合适的 skill。不过在首次使用时，显式写出 `$skill-name` 往往更稳定。

## 当前已提供的 Skills

### xg-drawio

- 新目录：[xg-drawio](https://github.com/Snailclimb/xg-tech-diagrams/tree/main/skills/xg-drawio)。[旧版迁移说明](./drawio-chart/README.md)。
- 作用：根据需求生成专业的 draw.io 图表，支持流程图、架构图、时序图、ER 图等，并可导出为 PNG/SVG/PDF。
- 适用场景：技术文章配图、系统架构图、业务流程图、调用链路图、数据库关系图。

安装：

```bash
npx skills add Snailclimb/xg-tech-diagrams --skill xg-drawio
```

使用示例：

```text
用 $xg-drawio 画一张可编辑的订单流程图。待支付时可以取消，支付成功后才能发货。另导出 PNG。
```

### java-coding-standards

- 目录：[java-coding-standards](./java-coding-standards)
- 作用：为 Java / Spring Boot 项目提供分层架构、编码风格、事务、异常、日志、性能与测试方面的工程规范。
- 适用场景：Java 后端代码生成、重构、代码评审、架构边界检查、Spring Boot 项目规范问答。

安装：

```bash
npx skills add Snailclimb/AIGuide --skill java-coding-standards
```

使用示例：

```text
使用 $java-coding-standards 审查这个 Spring Boot PR，重点看分层、事务边界、异常处理和测试覆盖。
```

## 维护建议

- 对外引用 skill 时，优先使用 GitHub 仓库路径或安装命令，不要引用本机绝对路径。
- 每个 skill 目录尽量保持精简，核心内容放在 `SKILL.md` 和必要的 `references/` 中。
- 如果某个 skill 同时在本地开发和仓库分发，建议本地目录直接软链接到仓库目录，避免重复维护。
