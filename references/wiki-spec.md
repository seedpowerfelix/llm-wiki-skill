# Wiki 规范参考

## frontmatter 完整示例

```yaml
---
title: BLM 业务领导力模型
type: concept
sources: [get笔记-《BLM模型详解》, https://example.com/article]
related: [战略解码, 华为战略管理]
created: 2025-01-15
updated: 2025-01-15
confidence: high
---
```

## type=analysis 专用 frontmatter

```yaml
---
title: 某公司研发组织诊断
type: analysis
sources: [Claude对话-2025-01-20-研发效率提升]
related: [某公司, 研发系统组织与职责]
created: 2025-01-20
updated: 2025-01-20
confidence: medium
---

## 讨论背景

与用户讨论某公司研发系统组织效率问题，核心前提：
- 数据来源：2024年组织架构图 + 绩效指标库
- 假设：当前组织架构为稳态，非变革期

## 核心发现

（详细分析内容...）
```

## index.md 格式

```markdown
# Wiki 知识库索引

## 方法论（concept）
- [BLM 业务领导力模型](BLM业务领导力模型.md) · 2025-01-15
- [战略解码](战略解码.md) · 2025-01-10

## 实体（entity）
- [华为](华为.md) · 2025-01-08
- [某公司](某公司.md) · 2025-01-12

...
```

## outputs/index.md 格式

```markdown
# AI 产出索引

## 2025年1月
- [某公司研发组织诊断](某公司研发组织诊断.md) · 2025-01-20
- [绩效管理方法论对比分析](绩效管理方法论对比分析.md) · 2025-01-18

...
```

## log.md 格式

```markdown
# 操作日志

## 2025-01-20
- **新增** 某公司研发组织诊断.md（analysis）
  - 来源：Claude对话-2025-01-20
  - 摘要：研发系统组织效率诊断，发现3个结构性问题

- **新增** 研发系统绩效指标库.md（source-summary）
  - 来源：raw/某公司/研发系统绩效指标库.doc
  - 摘要：15个KPI指标，覆盖研发全流程
```

## schema.md 核心规则（供快速查阅）

- **raw/ 只增不改**：源文件是原始事实，任何情况下不修改
- **人机协作**：AI 提炼要点 → 用户确认 → 才写入 wiki
- **复利判断**：AI 产出以"半年后还会不会想调取"为标准
- **outputs 单独管理**：AI 产出固定进 `wiki/outputs/`，不污染主力 wiki
