---
type: source
title: 上下文窗口管理三层防御体系对比
date: 2026-05-02
tags: [agent, context-window, Claude-Code, context-mode, hooks, comparison]
source_count: 1
---

# 上下文窗口管理三层防御体系对比

对比 Claude Code 官方机制、自建配置（Hook + CLAUDE.md）、context-mode 插件三种方案的架构定位、拦截能力、压缩策略和适用场景。

## 三层关系

**context-mode 过滤输入 → 自建配置提醒违规 → Claude Code 压缩残留**

## 关键差异

| 维度 | Claude Code 官方 | 自建配置 | context-mode |
|------|-----------------|---------|-------------|
| 定位 | 底层运行时 | 行为约束层 | 知识管理层 |
| 核心思路 | 压缩已有上下文 | 阻止垃圾进入 | 中转+索引+按需检索 |
| 大内容拦截 | 无主动拦截 | 只警告不拦截 | 强制中转，只返回摘要 |
| 压缩策略 | 5级压缩阶梯（Micro→Snip） | 无压缩能力 | PreCompact Hook 保存到 FTS5 |
| 跨 session | Memory 文件 | CLAUDE.md 永久 | FTS5 数据库持久化 |

## context-mode 核心工具链

- `ctx_execute`：代码结果留在 sandbox，只返回摘要
- `ctx_execute_file`：文件内容留在 FILE_CONTENT，只返回分析
- `ctx_fetch_and_index`：网页存入 FTS5，只返回 ~3KB 预览
- `ctx_batch_execute`：批量命令+自动索引+BM25 搜索
- `ctx_search`：从索引按需检索

## 组合策略建议

1. 日常对话：context-mode 为主，自建 Hook 兜底
2. 代码编辑：原生 Read/Edit，context-mode 辅助分析
3. 批量研究：ctx_batch_execute 一次采集，ctx_search 检索
4. 压缩恢复：ctx_search(sort: "timeline") 优先
5. 大文件分析：ctx_execute_file 必选

## 关联

- [[raw/archive/research/context-management-comparison]]
- [[wiki/sources/agent-context-window-management-guide]]
- [[wiki/topics/agent-context-window-management]]
- [[wiki/entities/context-mode]]
- [[wiki/entities/Claude-Code]]
