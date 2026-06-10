---
type: entity
category: technology
title: context-mode
tags: [MCP, context-management, plugin, FTS5]
---

# context-mode

Claude Code 的 MCP 插件，通过强制中转+索引+按需检索管理上下文窗口。

## 核心定位

知识管理层 — 不压缩已有上下文，而是从源头阻止大内容进入上下文。

## 工具链

| 工具 | 功能 | 上下文影响 |
|------|------|-----------|
| `ctx_execute` | 代码执行，结果留在 sandbox | 只返回摘要 |
| `ctx_execute_file` | 文件分析，内容留在 FILE_CONTENT | 只返回分析结果 |
| `ctx_fetch_and_index` | 网页抓取后存入 FTS5 | 只返回 ~3KB 预览 |
| `ctx_batch_execute` | 批量命令+自动索引+BM25 搜索 | 一次替代多轮调用 |
| `ctx_search` | BM25 全文检索 | 按需查询索引 |
| `ctx_index` | 将文档内容索引到 FTS5 | 原文不进入上下文 |

## Hook 机制

- **SessionStart**：注入 `<context_window_protection>` 块到系统提示，强制工具选择层级
- **PreCompact**：压缩前将 session 事件写入 FTS5，压缩后可恢复

## 持久化层级

- 内存级（session-only）：默认，进程退出即丢
- FTS5 文件级：`~/.context-mode/knowledge/` 下的 SQLite 数据库
- 跨 session 检索：`sort: "timeline"` 可查历史 session 数据

## 局限

- sandbox 不支持文件修改，需回退原生工具
- FTS5 索引默认 session-only
- 视觉内容（图片/PDF）无法中转
- 首次索引有 +100-300ms 延迟

## 关联

- [[wiki/entities/Claude-Code]]
- [[wiki/entities/MCP]]
- [[wiki/topics/agent-context-window-management]]
- [[wiki/sources/context-management-defense-comparison]]
