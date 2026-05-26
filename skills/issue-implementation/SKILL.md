# Issue Implementation

## Purpose

严格按照 Issue 文档实现单个开发任务，不扩大范围，并为后续测试留出清晰接口。

## Use When

- 已有 `phase-x-issues.md`
- 已确定目标 Issue ID
- 前序依赖已完成，或已明确风险可接受

## Inputs

- `docs/planning/phase-x-issues.md`
- `docs/planning/phase-x-scope.md`
- `docs/architecture/phase-x-system-design.md`
- 当前项目代码
- 目标 `ISSUE_ID`

## Outputs

- 当前 Issue 所需代码实现
- 执行总结
- 建议 commit message

## Constraints

- 只实现当前 Issue 范围
- 不补测试代码
- 不重构无关模块
- 不因图省事降低类型安全
- 开始前必须先复述理解并等待确认

## Workflow

1. 阅读 Issue、范围、设计文档
2. 输出：
   - 目标
   - 实现范围
   - 不涉及内容
   - 依赖确认
3. 等待确认
4. 实现代码
5. 运行 lint / typecheck / 必要验证
6. 输出修改文件、实现功能、未完成项、建议 commit message

## Extension Notes

- 框架专用实现 skill 可在此基础上增加目录约定和实现细节
- 例如 `nextjs-feature-implementation` 可补充 App Router、Server Actions、RSC 等约束
