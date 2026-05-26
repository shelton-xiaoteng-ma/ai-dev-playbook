# AI Dev Playbook

这个仓库用于 RaytonX 面向 AI 协作开发的标准流程：

- `prompts/`：前置规划型提示词，负责把需求整理成标准文档
- `skills/`：执行型能力，负责脚手架、Issue 实现、Issue 测试等重复工作
- `archive/`：历史版本模板，保留以供参考

## 推荐工作流

1. 使用 `prompts/01-requirement-clarification.md` 产出需求澄清文档
2. 使用 `prompts/02-phase-scope-definition.md` 产出阶段范围文档
3. 使用 `prompts/03-system-design.md` 产出系统设计文档
4. 使用 `prompts/04-issue-planning.md` 产出 Issue 计划文档
5. 调用 `skills/project-scaffold/` 搭建工程脚手架
6. 调用 `skills/issue-implementation/` 实现单个 Issue
7. 调用 `skills/issue-testing/` 为单个 Issue 补测试
8. 使用 `prompts/05-e2e-test-plan.md` 产出 E2E 用例文档

## 标准产物

- `docs/requirements/requirement-clarification.md`
- `docs/planning/phase-x-scope.md`
- `docs/architecture/phase-x-system-design.md`
- `docs/planning/phase-x-issues.md`
- `docs/testing/phase-x-e2e.md`

这些文档是 prompt 与 skill 之间的标准接口。执行类 skill 默认读取这些文档，不依赖项目私有口头上下文。

## 目录结构

```text
.
├── prompts/
│   ├── 01-requirement-clarification.md
│   ├── 02-phase-scope-definition.md
│   ├── 03-system-design.md
│   ├── 04-issue-planning.md
│   └── 05-e2e-test-plan.md
├── skills/
│   ├── README.md
│   ├── _template/
│   │   └── SKILL.md
│   ├── project-scaffold/
│   │   └── SKILL.md
│   ├── issue-implementation/
│   │   └── SKILL.md
│   └── issue-testing/
│       └── SKILL.md
└── archive/
```

## Skill 扩展约定

新增 skill 时，按 `skills/<skill-name>/SKILL.md` 放置，并遵守以下约定：

1. Skill 名称按“能力”命名，而不是按单个项目命名。
2. `SKILL.md` 必须明确：
   - 适用场景
   - 读取哪些输入文档
   - 会产出什么结果
   - 不负责什么
   - 执行步骤
3. 通用 skill 与框架 skill 分层：
   - 通用：`issue-testing`、`issue-implementation`
   - 框架专用：`nextjs-app-scaffold`、`nextjs-feature-implementation`
4. 框架专用 skill 不应重复定义通用 Issue 生命周期规则，应只补框架差异。
5. 若某 skill 依赖额外文档或配置，需要在 `Inputs` 一节写明。

## Next.js 接入示例

如果后续要支持 Next.js，可以直接新增：

```text
skills/
  nextjs-app-scaffold/
    SKILL.md
  nextjs-feature-implementation/
    SKILL.md
```

然后与现有规划阶段组合使用：

- `01-04 prompts`
- `nextjs-app-scaffold`
- `issue-implementation`
- `issue-testing`
- `05-e2e-test-plan`

只要新 skill 遵守 `skills/README.md` 中的统一契约，就可以和现有体系并行使用。
