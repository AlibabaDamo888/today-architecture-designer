# today-architecture-designer

```yaml
skill: architecture-designer
repo: https://github.com/AlibabaDamo888/today-architecture-designer
for: Today (todayai.cn) local skill
category: coding
what: "高层系统架构设计：评审现有架构、做技术取舍、设计组件交互与扩展性，产出架构图与 ADR。"
use_when:
  - "开新系统要做架构设计"
  - "想把技术选型的取舍想清楚"
  - "要画组件图写 ADR"
not_for:
  - "写具体业务代码"
  - "小改动"
triggers:
  - "帮我设计下架构"
  - "技术选型怎么选"
  - "画个系统架构图"
  - "要不要上微服务"
skill_path: ~/.today/skills/user/architecture-designer/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-architecture-designer.git ~/.today/skills/user/architecture-designer
commands:
  - "读 references/upstream-skill.md 的完整流程（Jeffallan/claude-skills）"
input: "系统需求与非功能要求"
output: "架构方案 + 图 + ADR"
runtime: "纯提示词"
upstream: https://github.com/Jeffallan/claude-skills
upstream_stars: "12829"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)（2026-12-28：12829 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-architecture-designer.git ~/.today/skills/user/architecture-designer
```

「帮我做个日活 10 万的活动报名系统架构」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/adr-template.md
references/architecture-patterns.md
references/database-selection.md
references/nfr-checklist.md
references/system-design.md
references/upstream-skill.md
```

## 致谢

- 上游：[Jeffallan/claude-skills](https://github.com/Jeffallan/claude-skills)

## 许可证

MIT，见 `LICENSE`。
