# SKILL

面向 LLM / AI Agent 的 **Skills 集合**：将领域知识、最佳实践和操作指南整理成可被模型加载的 Markdown 技能包，用于提升回答的专业性与一致性。

## 什么是 Skills？

Skills 是以 `SKILL.md` 为核心的文档包，用于：

- **约束与引导**：在特定领域（如 ClickHouse、AgentScope）回答时，要求模型先查阅规则再作答，并引用具体规则。
- **知识沉淀**：把团队或社区的最佳实践固化为可版本管理、可复用的知识库。
- **统一输出**：通过技能内约定的审查流程和输出格式，让模型产出更规范、可追溯的建议。

每个 skill 通常包含入口说明（`SKILL.md`）、详细规则或参考文档（如 `AGENTS.md`、`rules/*.md`、`references/`），以及可选的脚本与元数据。

## 项目结构

```
SKILL/
├── README.md                 # 本文件：项目介绍
└── skills/                   # 所有 skill 的根目录
    ├── agentscope-skill/     # AgentScope 框架使用指南与概念
    │   ├── SKILL.md
    │   ├── references/
    │   └── scripts/
    └── clickhouse-best-practices/  # ClickHouse 表结构、查询与写入最佳实践
        ├── SKILL.md
        ├── AGENTS.md         # 规则合订本
        ├── rules/            # 28 条原子规则（schema/query/insert）
        └── metadata.json
```

## 已集成的 Skills

| Skill | 说明 | 来源 |
|-------|------|------|
| **agentscope-skill** | AgentScope 设计理念、核心概念与使用方式；适用于开发多智能体应用、查 API/示例。 | 自维护 |
| **clickhouse-best-practices** | ClickHouse 建表、主键/分区、类型选择、JOIN、物化视图、写入与 mutation 等 28 条规则。 | [ClickHouse/agent-skills](https://github.com/ClickHouse/agent-skills) |

## 使用方式

- **在 Cursor / 支持 Skills 的 IDE 中**：将本仓库的 `skills/` 目录配置为技能来源，模型在相关对话中会自动或按需加载对应 skill（如涉及「建 ClickHouse 表」「用 AgentScope 写 agent」时会使用上述技能）。
- **在自建 Agent 中**：把各 skill 的 `SKILL.md` 及引用的 `AGENTS.md`、`rules/*.md` 等作为上下文或 RAG 检索内容，按技能内约定的流程（如「先查规则再回答、回答中引用规则名」）调用模型。

## 扩展与维护

- **新增 skill**：在 `skills/` 下新建目录，至少提供 `SKILL.md`（含 name、description 等 frontmatter），并按需添加规则文件或参考文档。
- **更新 clickhouse-best-practices**：可从 [ClickHouse/agent-skills](https://github.com/ClickHouse/agent-skills/tree/main/skills/clickhouse-best-practices) 拉取最新内容覆盖本地对应目录。
