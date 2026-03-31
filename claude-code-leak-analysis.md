# Claude Code 源码泄漏分析

> 来源：微信公众号 Datawhale | 日期：2025-03-31

## 事件概述

Claude Code 源代码通过 npm 注册表中的 source map 文件被泄露！

## 代码结构分析

整体代码结构很成熟，是典型的生产级 AI Agent Harness 设计：

| 模块 | 功能 |
|------|------|
| REPL | 交互式命令行 |
| QueryEngine | 查询引擎 |
| 工具注册 | 工具系统 |
| Slash命令 | 快捷命令 |
| 权限系统 | 权限控制 |
| 任务系统 | 任务管理 |
| 状态管理 | 多层状态 |

## 技术细节

- **泄露来源**: `@anthropic-ai/claude-code` v2.1.88
- **文件大小**: cli.js ~12MB
- **受影响模块**: 约 108 个模块
- **特性开关**: feature() 函数控制的条件编译

## 参考资源

- 源码下载: https://t.co/jBiMoOzt8G
- 源码解读: https://github.com/sanbuphy/claude-code-source-code

## 相关概念

### REPL (Read-Eval-Print Loop)
交互式解释器，用户输入命令 → 立即执行 → 返回结果

### QueryEngine
处理用户查询的引擎，负责理解意图、检索知识、生成回复

### Feature Flags
特性开关，通过 feature() 函数控制代码是否编译，用于 A/B 测试和灰度发布

## 延伸阅读

这是 AI 编程 Agent 的典型架构设计，值得研究学习。
