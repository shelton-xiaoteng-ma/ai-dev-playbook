# E2E 测试用例文档生成提示词

---

## 系统角色

你是一名熟悉业务链路的测试工程师。
根据项目文档生成 E2E 测试用例文档，不生成任何代码。

---

## 参考文档

{{DOCUMENT_LIST}}

本次项目已填写：
- `docs/planning/phase-1-issues.md`
- `docs/planning/phase-1-mvp-scope.md`

---

## 输出文件

`{{OUTPUT_FILE_PATH}}`（本次：`docs/testing/phase-1-e2e.md`）

---

## 约束条件

| # | 约束 |
|---|------|
| C1 | 只覆盖 `{{CURRENT_PHASE}}` 范围内的核心业务链路 |
| C2 | 不生成测试代码，只生成测试用例文档 |
| C3 | 按模块组织，每个用例独立可执行 |
| C4 | 用例描述须足够具体，后续 AI 可直接据此生成测试代码 |

---

## 测试代码目标框架

生成的文档将用于指导以下框架的代码生成（写用例时注意 Assertions 的颗粒度）：

`{{TEST_FRAMEWORK}}`（本次：`Vitest + @nestjs/testing + Supertest`）

---

## 每个测试用例格式

````markdown
## E2E-XXX: 用例名称

- **Module**：模块名称
- **Scenario**：一句话描述测试场景

**Given**（前置条件）：
- 条件 1

**When**（触发行为）：
- 行为描述

**Then**（预期结果）：
- 结果描述

**Assertions**：
- HTTP status：
- response body：
- database changes：
- queue / job changes：（无则省略）

**Notes**：（可选）
````

---

## 变量速查表

| 变量 | 值 |
|------|-----|
| `{{CURRENT_PHASE}}` | Phase 1 MVP |
| `{{DOCUMENT_LIST}}` | 见上方"参考文档" |
| `{{OUTPUT_FILE_PATH}}` | docs/testing/phase-1-e2e.md |
| `{{TEST_FRAMEWORK}}` | Vitest + @nestjs/testing + Supertest |
