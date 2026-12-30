---
name: architecture-designer
description: "高层系统架构设计：评审现有架构、做技术取舍、设计组件交互与扩展性，产出架构图与 ADR。用户说「帮我设计下架构」时用。"
metadata:
  version: "today.1"
  today:
    category: coding
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# architecture-designer（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：开新系统要做架构设计
- **用**：想把技术选型的取舍想清楚
- **用**：要画组件图写 ADR
- **不用**：写具体业务代码
- **不用**：小改动

## 怎么做

1. 清：规模、读/写比例、预算、团队规模、合规要求。
2. 列组件与职责、数据流、存储、集成方式、失败模式。
3. 做取舍对比（备选方案 × 优缺点 × 什么情况下选它）。
4. 出架构图（文字/ Mermaid）与 ADR（背景、决定、备选、后果）。

## 规则

- 最简单的能满足就选简单的。
- 每条设计要有理由与代价。
