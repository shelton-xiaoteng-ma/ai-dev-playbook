# Project Scaffold

## Purpose

根据阶段范围和系统设计，为项目搭建基础工程脚手架，只完成工程基础设施，不实现业务功能。

## Use When

- 已有阶段范围文档和系统设计文档
- 准备开始首批 Issue 开发
- 需要统一目录结构、工具链、CI、基础运行环境

## Inputs

- `docs/planning/phase-x-scope.md`
- `docs/architecture/phase-x-system-design.md`
- 项目技术栈、包管理器、Node 版本或运行时信息

## Outputs

- 基础工程结构
- 代码质量配置
- 最小可运行入口
- 执行总结：新增文件、关键命令、建议的首个 Issue

## Constraints

- 不实现业务功能
- 不生成无关 demo 或 hello world
- 先输出脚手架方案，等待确认后再创建文件
- 配置尽量简洁，不过度抽象

## Workflow

1. 阅读范围文档和系统设计
2. 输出脚手架方案：
   - 目录结构
   - 关键配置
   - 依赖选择
3. 等待确认
4. 创建脚手架文件
5. 输出新增文件列表、命令速查、后续建议

## Extension Notes

- 框架专用脚手架可在此基础上新增，例如 `nextjs-app-scaffold`
- 框架 skill 只补框架目录和构建配置，不重复定义“先出方案再执行”的流程规则
