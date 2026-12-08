# MY-SKILLS

个人 AI Agent 技能（Skill）合集，按 `.agents/skills/` 目录结构组织，可直接复制到任意项目根目录使用。

## 技能列表

| 技能 | 说明 |
| --- | --- |
| [springboot-backend-dev](.agents/skills/springboot-backend-dev/SKILL.md) | Spring Boot 3 + MyBatis-Plus 后端开发工作流：初始化项目、新增业务模块（CRUD/分页/校验）、三层架构编码规范与交付自检 |

## 目录结构

```text
.agents/
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

## 使用方式

1. 克隆本仓库，或直接下载所需技能目录。
2. 将 `.agents/skills/<skill-name>` 复制到目标项目的 `.agents/skills/` 下。
3. Agent 会根据 `SKILL.md` 头部的 `name` 与 `description` 自动匹配并加载对应技能。
