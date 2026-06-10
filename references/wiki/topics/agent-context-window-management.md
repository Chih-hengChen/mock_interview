---
type: topic
title: Agent CLI 上下文窗口管理
date: 2026-05-02
tags: [agent, context-window, Claude-Code, engineering, hooks, MCP]
---

# Agent CLI 上下文窗口管理

## 问题本质

Agent CLI 执行长任务时，上下文窗口被中间结果撑爆。根本原因不是"内容太多"，而是"信息放错了位置"——把原始数据当作上下文缓存使用。

典型场景：批量 URL 爬取 → 3~4 篇文章即打爆 → 自动 compact 丢失关键上下文 → 效率断崖式下降。

## 核心心智模型

**Context 是 Cache，不是数据库。**

三层存储：
- Working Memory（当前步骤，极小）
- Episodic Memory（磁盘文件，按需读取）
- Semantic Memory（抽象总结，长期存储）

判断标准：这条信息"必须在上下文里吗？"

## 三大防线

### 1. 规划层 — 任务开始前感知成本
- System Prompt 注入"上下文经济学"铁律
- 基于阈值的策略分支：<30% 直接 / 30~70% Pipeline / >70% 脚本卸载

### 2. 执行层 — 运行时主动管理
- "写后即忘"：工具只返回元数据
- 流式 Pipeline：处理一个丢弃一个
- 周期性上下文清理

### 3. 架构层 — 根本避免膨胀
- 母舰+纸飞机：Agent 生成脚本，脚本独立执行
- 文件式状态机：task_state.json 驱动，支持断点续跑
- 多 Agent 上下文隔离：只通过文件通信

## 五大可复用模式

| 模式 | 触发条件 | 上下文占用 |
|------|---------|-----------|
| 外部写入优先 | 任何有输出的操作 | 极低 |
| Pipeline 串行 | 批量同类任务 3~10 条 | 稳定 |
| 脚本卸载 | 数据量大、需重试 | 几乎为零 |
| 文件式状态机 | 超长任务 20+ 步 | 极低 |
| 多 Agent 隔离 | 独立子任务可并行 | 各自隔离 |

## 三层防御体系（实际环境）

1. **context-mode 插件**：强制中转+索引+按需检索（过滤输入）
2. **自建配置**（CLAUDE.md + Hooks）：行为约束（提醒违规）
3. **Claude Code 官方**：5 级压缩阶梯（压缩残留）

三者关系：context-mode 过滤输入 → 自建配置提醒违规 → Claude Code 压缩残留。

## 落地 Claude Code 的关键配置

- CLAUDE.md 铁律：超过 2000 字必须写文件、批量任务必须脚本、禁止 cat 已写入文件
- Hooks：PostToolUse 拦截大返回、PreCompact 保存状态
- MCP 工具改造：fetch_to_file 替代全文返回

## 关联

- [[wiki/sources/triple-ai-context-window-discussion]]
- [[wiki/sources/agent-context-window-management-guide]]
- [[wiki/sources/context-management-defense-comparison]]
- [[wiki/entities/Claude-Code]]
- [[wiki/entities/context-mode]]
- [[wiki/entities/Agent]]
- [[wiki/entities/MCP]]
