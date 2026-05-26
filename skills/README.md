# Skills Guide

`skills/` 用于放置执行型能力。每个 skill 是一个可插拔能力单元，既可以服务当前仓库，也可以被后续框架或项目复用。

## 目录约定

每个 skill 使用以下结构：

```text
skills/<skill-name>/
  SKILL.md
```

必要时可以扩展：

```text
skills/<skill-name>/
  SKILL.md
  references/
  templates/
  scripts/
```

## Skill 必备字段

每个 `SKILL.md` 至少应包含：

- `Purpose`：这个 skill 解决什么问题
- `Use When`：什么时候应该调用
- `Inputs`：需要读取哪些文档、变量、上下文
- `Outputs`：预期产出什么
- `Constraints`：边界和禁止事项
- `Workflow`：推荐执行步骤
- `Extension Notes`：如果要做框架或项目特化，应如何扩展

## 通用 skill 与框架 skill

推荐分两层：

- 通用 skill：`issue-implementation`、`issue-testing`
- 框架专用 skill：`nextjs-app-scaffold`、`nestjs-module-implementation`

规则：

1. 通用 skill 负责生命周期规则和协作约束
2. 框架 skill 负责框架特定目录、约定和实现细节
3. 框架 skill 不要重复定义通用规则，避免冲突

## 扩展策略

新增 skill 时，优先判断是：

- 通用工作流能力
- 特定框架能力
- 特定基础设施能力

推荐命名：

- `<framework>-app-scaffold`
- `<framework>-feature-implementation`
- `<service>-integration`
- `<domain>-testing`

示例：

- `nextjs-app-scaffold`
- `nextjs-feature-implementation`
- `supabase-integration`
- `playwright-e2e-implementation`

## 与 prompts 的边界

- `prompts/` 负责产出规划文档
- `skills/` 负责读取规划文档并执行

Skill 不应重新定义需求或架构，只消费已有文档并完成动作。
