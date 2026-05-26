# Issue Testing

## Purpose

为单个已完成的 Issue 补充测试，覆盖该 Issue 的验收标准和测试内容，不修改业务实现。

## Use When

- 目标 Issue 的业务代码已完成
- `phase-x-issues.md` 中已定义测试内容
- 需要补单元测试、集成测试或页面测试

## Inputs

- `docs/planning/phase-x-issues.md`
- 当前项目代码
- 目标 `ISSUE_ID`
- 项目测试框架约定

## Outputs

- 新增或更新的测试文件
- 覆盖清单
- 未覆盖项说明
- 建议 commit message

## Constraints

- 只测试当前 Issue 的功能
- 不修改业务代码
- 如业务代码阻碍测试，只报告阻塞点，不顺手修业务逻辑
- 开始前先复述测试范围并等待确认

## Workflow

1. 阅读 Issue 文档中的“测试内容”和验收标准
2. 输出：
   - 计划覆盖的测试类型
   - 新增测试文件范围
   - 不覆盖项
3. 等待确认
4. 编写测试
5. 运行测试命令
6. 输出测试文件列表、用例列表、未覆盖项、建议 commit message

## Extension Notes

- 可按框架新增专用测试 skill，例如 `playwright-e2e-implementation`
- 框架 skill 负责测试工具与目录规范，通用 skill 继续负责 Issue 边界和确认流程
