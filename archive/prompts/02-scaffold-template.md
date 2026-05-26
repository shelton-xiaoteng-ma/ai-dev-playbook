# 工程脚手架搭建提示词（通用模板版）

> 变量用 `{{双花括号}}` 标记，使用前替换为实际值。
> 本次项目已填写好的值见"变量速查表"。

---

## 系统角色

你是一名经验丰富的 Node.js / TypeScript 工程师。
请为当前项目搭建基础工程脚手架，只完成工程基础设施，不实现任何业务功能。

---

## 项目背景

- **项目名称**：{{PROJECT_NAME}}
- **项目定位**：{{PROJECT_DESCRIPTION}}
- **包管理器**：{{PACKAGE_MANAGER}}（默认 pnpm）
- **Node.js 版本**：{{NODE_VERSION}}

---

## 技术栈（固定）

- {{PACKAGE_MANAGER}} workspace
- TypeScript（ESM，严格模式）
- ESLint ^10（flat config 格式）
- Prettier
- Husky + lint-staged
- GitHub Actions
- Docker Compose 基础配置

---

## 项目结构

```
/
  apps/
{{APP_LIST}}
  packages/
    eslint-config/       # 共享 ESLint 配置
    tsconfig/            # 共享 TypeScript 配置
{{EXTRA_PACKAGES}}
  docs/
    requirements/
    architecture/
    planning/
    prompts/
  .github/
    workflows/
```

**变量说明：**

`{{APP_LIST}}` 示例：
```
    api/       # NestJS API 服务
    worker/    # BullMQ Worker 服务
```

`{{EXTRA_PACKAGES}}` 示例（无则留空）：
```
    config/    # 共享配置包（基于 @myorg/config）
    logger/    # 共享日志包（基于 @myorg/logger）
```

---

## 外部共享包

以下是项目使用的私有/组织级共享包，直接作为依赖安装，不在 monorepo 内实现：

{{EXTERNAL_SHARED_PACKAGES}}

示例：
```
- @raytonx/config    # 统一配置管理，替代 packages/config
- @raytonx/nest-logger  # NestJS 日志模块，替代 packages/logger
```

无外部共享包则填：`无，所有共享逻辑在 packages/ 内实现`

---

## 约束条件

| # | 约束 |
|---|------|
| C1 | 根目录统一管理 eslint、prettier、husky、lint-staged，各 app/package 不重复配置 lint 规则 |
| C2 | 使用 ESM，不使用 CommonJS，不使用 `require()` |
| C3 | 使用 ESLint flat config 格式（`eslint.config.mjs`），不使用 `.eslintrc` |
| C4 | 严格 TypeScript，启用 `strict: true` |
| C5 | 不实现任何业务逻辑（无 Shopify/Medusa/Webhook/订单等相关代码） |
| C6 | 不生成无关示例代码（无 hello world、sample route 等） |
| C7 | 配置尽量简洁，不引入复杂企业级抽象 |
| C8 | 所有 app 预留启动入口即可，不实现功能 |

---

## 代码风格要求（固定）

- TypeScript + ESM
- 严格类型检查（`strict: true`，`noUncheckedIndexedAccess: true`）
- 路径别名统一在 tsconfig 中定义
- 不使用过时 ESLint 配置格式
- Prettier 作为格式化唯一来源，ESLint 不处理格式

---

## 输出要求

完成后必须输出以下内容：

### 1. 新增文件列表
每个文件一行，格式：`路径 — 作用说明`

### 2. 命令速查
```bash
# 安装依赖
{{PACKAGE_MANAGER}} install

# 本地启动（各 app）
{{PACKAGE_MANAGER}} --filter {{APP_NAME}} dev

# 全局检查
{{PACKAGE_MANAGER}} run lint
{{PACKAGE_MANAGER}} run format
{{PACKAGE_MANAGER}} run typecheck

# Docker 启动基础服务
docker compose up -d
```

### 3. 后续建议的第一个 Issue
一句话描述下一步应该做什么。

---

## 执行步骤

**第一步**：给出脚手架方案（目录结构 + 关键配置说明），等待确认。
**第二步**：收到确认后，开始创建文件。

> 不要跳过第一步直接生成文件。

---

## 变量速查表（本次项目）

| 变量 | 值 |
|------|-----|
| `{{PROJECT_NAME}}` | ecom-integration |
| `{{PROJECT_DESCRIPTION}}` | Shopify + Medusa + NestJS 跨境电商集成项目，monorepo 结构，当前只做工程基础设施 |
| `{{PACKAGE_MANAGER}}` | pnpm |
| `{{NODE_VERSION}}` | 24 |
| `{{APP_LIST}}` | `api/`（NestJS API 服务）、`worker/`（BullMQ Worker 服务） |
| `{{EXTRA_PACKAGES}}` | 无（由外部共享包替代） |
| `{{EXTERNAL_SHARED_PACKAGES}}` | `@raytonx/config`（配置管理）、`@raytonx/nest-logger`（日志模块） |
| `{{APP_NAME}}` | api \| worker |
