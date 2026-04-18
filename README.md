# llm-wiki-skill

一个让 AI agent 维护个人知识库的 skill，基于 [Andrej Karpathy 的 LLM Knowledge Bases](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 理念。

## 它做什么

把原始资料（PDF、文章、笔记等）放进 `raw/` 目录，AI agent 读取后"编译"为结构化的 wiki——带 frontmatter 元数据、分类、交叉链接和索引的 markdown 文件集合。人类负责确认，AI 负责编写和维护。

```
raw/                     wiki/
├── 某主题/               ├── 概念A.md
│   ├── 文章1.pdf         ├── 概念B.md
│   ├── 报告2.docx        ├── 某公司.md
│   └── 笔记3.md          ├── index.md
└── 另一主题/              └── outputs/
    └── ...                   ├── 分析报告1.md
                              └── index.md
```

## 核心特性

- **六种内容类型**：concept（概念）、entity（实体）、source-summary（摘要）、comparison（对比）、overview（概述）、analysis（AI 产出）
- **人机协作铁律**：AI 提炼要点 → 用户确认 → 才写入 wiki，不自动跑
- **增量编译**：智能判断哪些文件需要编译、哪些已存在可跳过
- **AI 产出分离**：对话中产生的分析存入 `wiki/outputs/`，不污染主力 wiki
- **复利价值判断**：以"半年后还会不会想调取"为标准决定是否存档
- **健康检查**：自动检测 frontmatter 缺失、索引不一致等问题
- **操作日志**：每次操作自动追加 `log.md`

## 适用平台

本 skill 以 markdown 指令形式编写，适用于任何支持文件读写的 AI agent 框架：

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/hermes-agent/hermes-agent)
- Claude Code（作为 CLAUDE.md 指令）
- 其他支持 skill/instruction 的 agent 系统

## 安装

### OpenClaw

将 `SKILL.md` 和 `references/` 目录复制到你的 workspace skills 目录：

```bash
# 复制到 OpenClaw workspace
cp -r llm-wiki-skill/ ~/.openclaw/workspace/skills/llm-wiki/
```

### Hermes Agent

```bash
# 复制到 Hermes skills 目录
cp -r llm-wiki-skill/ ~/.hermes/skills/llm-wiki/
```

### 自定义路径

在 `SKILL.md` 中将 `<knowledge-base-root>` 替换为你的实际知识库路径。例如：

```
BASE = /mnt/data/knowledgebase
```

或 Windows 本地：

```
BASE = D:\文档\KnowledgeBase
```

## 使用方式

安装后，对你的 AI agent 说：

| 你说 | AI 做什么 |
|---|---|
| "编译 raw/某主题" | 读取源文件，提炼要点，确认后写入 wiki |
| "把刚才的讨论存档" | 判断复利价值，写入 wiki/outputs |
| "查一下 wiki 里有没有 BLM 模型" | 搜索 wiki，返回摘要 |
| "健康检查" | 检查 frontmatter、索引一致性 |

## 文件结构

```
llm-wiki-skill/
├── SKILL.md              # 主技能文件（AI agent 读取的指令）
├── references/
│   └── wiki-spec.md      # frontmatter 示例、index/log 格式规范
├── README.md             # 本文件
└── LICENSE               # MIT License
```

## 灵感来源

Andrej Karpathy 在 [LLM Knowledge Bases](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 中描述了用 LLM 维护个人知识库的工作流。本 skill 将这个理念落地为可直接使用的 agent 指令集，并加入了人机协作、增量编译、AI 产出分离等实战经验。

## License

MIT
