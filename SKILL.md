---
name: llm-wiki
description: LLM Wiki 知识库操作技能。用于：（1）将原始资料（raw/）编译为结构化 wiki（markdown）；（2）将 AI 对话产出存档到 wiki/outputs；（3）查询知识库内容；（4）健康检查。基于 Karpathy "LLM Knowledge Bases" 理念，让 AI agent 维护一个可检索、可增量更新的个人知识库。触发词：编译、整理、新增、存档、查一下、wiki 里有没有、健康检查。适用于 OpenClaw、Hermes Agent 及任何支持文件读写的 AI agent 框架。
---

# LLM Wiki 知识库

## 理念

基于 [Andrej Karpathy 的 LLM Knowledge Bases](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) 思路：将原始资料索引到 `raw/` 目录，由 LLM agent 增量"编译"为结构化的 wiki（markdown 文件集合）。wiki 包含摘要、反向链接、概念分类和文章互链。人类负责决策和确认，AI 负责编写和维护。

## 目录结构

```
<knowledge-base-root>/
├── raw/              # 原始资料（只读不修改）
├── wiki/             # 主力 wiki 页面（扁平存放）
│   └── outputs/      # AI 产出专区（type=analysis）
├── schema.md         # 知识宪法
└── log.md            # 操作日志
```

**路径常量**（在 SKILL.md 或 agent 配置中按实际部署路径替换）：
- `BASE = <knowledge-base-root>`
- `WIKI = <knowledge-base-root>/wiki`
- `RAW = <knowledge-base-root>/raw`
- `SCHEMA = <knowledge-base-root>/schema.md`
- `LOG = <knowledge-base-root>/log.md`
- `WIKI_INDEX = <knowledge-base-root>/wiki/index.md`
- `OUTPUTS_INDEX = <knowledge-base-root>/wiki/outputs/index.md`

## 六种 type 及存放位置

| type | 含义 | 存放位置 |
|---|---|---|
| concept | 概念/方法论 | wiki/ |
| entity | 实体（公司/人/产品） | wiki/ |
| source-summary | 文章/文档摘要 | wiki/ |
| comparison | 对比分析 | wiki/ |
| overview | 综合概述 | wiki/ |
| **analysis** | **AI 对话产出** | **wiki/outputs/** |

## frontmatter 标准

每篇 wiki 页面必须包含 YAML frontmatter：

```yaml
---
title: 标题
type: concept | entity | source-summary | comparison | overview | analysis
sources: [来源列表]
related: [相关页面列表]
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: high | medium | low
---
```

**sources 字段写法**：
- 外部文章：`sources: [笔记app-《标题》, 原文URL]`
- 本地文件：`sources: [raw/xxx.pdf]`
- AI 对话产出：`sources: [Claude对话-YYYY-MM-DD-主题关键词]`

详细示例见 [references/wiki-spec.md](references/wiki-spec.md)。

## Ingest 流程（人机协作）

> **铁律：写之前必须用户确认**，不是自动跑。

1. **AI 读源文件**（或当前对话上文）
2. **提炼要点**，跟用户讨论
3. **用户确认要点** ← 必须环节，不能跳过
4. **判断 type，决定写入位置**：
   - concept/entity/source-summary/comparison/overview → `wiki/`
   - analysis → `wiki/outputs/`
5. **写 frontmatter**：title/type/sources/related/created/updated/confidence
6. **更新 index**：主力内容更新 `wiki/index.md`，AI 产出更新 `wiki/outputs/index.md`
7. **追加 log.md**：记录操作时间、文件、来源、摘要

## Outputs 特殊规则（AI 产出）

- type 固定为 `analysis`
- confidence 默认 **medium 或 low**，不是 high
- 正文必须保留讨论上下文（当时讨论什么问题、前提假设是什么）
- 存放位置固定在 `wiki/outputs/`
- 以"**半年后还会不会想调取**"为复利价值判断标准

## 铁律

1. `raw/` 只增不改，源文件是原始事实
2. 写之前必须用户确认要点
3. AI 产出进 outputs 前判断复利价值

## 查询流程

当用户说"查一下/找一下/wiki 里有没有"：
1. 搜索 `wiki/` 目录
2. 找到相关页面后读取，给出摘要
3. 找不到则如实告知

## 增量编译注意事项

> 实战经验总结，重要。

### 编译前必查：Wiki 文件是否已存在且内容充分

执行增量编译前，**先检查 wiki 中是否已有对应文件**。如果已有：
- 文件 >3KB 且有 frontmatter → 已有实质内容，检查 sources 字段是否为空
  - sources 为空 → 只补全 sources 和 updated，不重写内容
  - sources 已填 → 跳过，避免重复劳动
- 文件 ≤2KB → 存根，需要完整编译

### 文件格式已知失败模式

| 格式 | 问题 | 处理方式 |
|---|---|---|
| 扫描版 PDF（图片转文字） | 提取为 0 字节 | 记录为 DROP，写入 wiki 存根并注明"扫描版无法提取" |
| 老格式 .ppt（PowerPoint 97-2003） | olefile+UTF-16LE 输出为噪声/乱码 | 记录为 DROP，写入 wiki 存根并注明"格式损坏" |
| 超大 epub（>1MB） | 读取有大小限制 | 分段采样处理 |

### sources 路径补全时机

对于已有实质内容但 sources=[] 的 wiki 页面，**只需补全 sources 路径并更新 updated 日期**，不重写正文。

### 编译后必做

1. `log.md` 追加本次操作记录（日期、文件列表、状态）
2. `wiki/index.md` updated 日期同步更新

## 健康检查

当用户说"检查一下/健康"：
1. 检查 frontmatter 是否完整（title/type/sources/created/updated）
2. 检查 index 和实际文件是否一致
3. 报告问题文件列表

## 参考资料

详细 frontmatter 示例、index 格式、log 格式 → 见 [references/wiki-spec.md](references/wiki-spec.md)
