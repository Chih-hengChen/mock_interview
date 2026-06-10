---
type: entity
category: technology
title: Claude Code
tags: [CLI, agent, Anthropic, coding-assistant]
---

# Claude Code

Anthropic 官方 CLI 编码助手，驻留在终端的 Agent 工具。

## 核心特性

- 理解代码库、读写文件、执行 Bash 命令
- 支持多 Agent（子 Agent 隔离上下文）
- 支持 MCP（Model Context Protocol）工具扩展
- 支持 Hooks（PreToolUse / PostToolUse 生命周期钩子）
- 内置 5 级压缩阶梯（Microcompact → Auto-Compact → Reactive Compact → Snip）

## 上下文管理机制

| 级别 | 触发条件 | 行为 |
|------|---------|------|
| Microcompact | 对话轮次累积 | 裁剪早期工具结果尾部 |
| Session Memory | 每轮结束 | 关键决策写入 memory 文件 |
| Auto-Compact | 上下文 ~78% | 生成结构化摘要 |
| Reactive Compact | 上下文 > 90% | 立即强制压缩 |
| Snip | 极端情况 | 直接截断最早消息 |

## 配置体系

- `CLAUDE.md`：项目级/全局级系统指令，定义行为规则
- `.claude/settings.json`：Hooks 注册、权限配置
- Memory 文件：`~/.claude/projects/` 下的持久化记忆

## 已知局限

- 默认行为将 WebFetch/Read 结果直接放入上下文，无主动拦截
- 自动压缩是被动补救，发生在已快爆时
- 子 Agent 与 MCP 连接可能不稳定

## 关联

- [[wiki/entities/MCP]]
- [[wiki/entities/Agent]]
- [[wiki/entities/context-mode]]
- [[wiki/topics/agent-context-window-management]]
- [[wiki/sources/agent-context-window-management-guide]]
