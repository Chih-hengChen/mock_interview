---
type: source
title: Agent CLI 长任务上下文窗口管理：从原理到落地
date: 2026-05-02
tags: [agent, context-window, Claude-Code, engineering, hooks, MCP]
source_count: 1
---

# Agent CLI 长任务上下文窗口管理：从原理到落地

综合三份 AI 对话提炼的系统性指南，覆盖原理、心智模型、防线体系、可复用模式和 Claude Code 落地配置。

## 核心心智模型

**Context 是 Cache，不是数据库** — 只放当前步骤必须用到的信息，用完即丢弃。

三层存储模型：
- **Working Memory**（CPU Cache）：当前任务目标 + 单个文档 + 中间结果（极小）
- **Episodic Memory**（磁盘）：已完成阶段性结果，需要时读取
- **Semantic Memory**（长期）：抽象总结和知识

判断标准：这条信息"必须在上下文里吗？"不需要 → 写外部文件。

## 三大防线体系

### 防线一：规划层 — 任务开始前感知上下文成本
- System Prompt 注入"上下文经济学"铁律（外部写入优先、任务分治卸载、单条消息入口控制、周期性自查、记忆外部化）
- 计划中强制包含上下文检查点
- 基于阈值的策略分支：<30% 直接处理 / 30~70% Pipeline / >70% 脚本卸载

### 防线二：执行层 — 运行时主动管理
- "写后即忘"模式：工具只返回元数据，不返回原始内容
- 流式 Pipeline：处理一个丢弃一个
- 周期性上下文清理

### 防线三：架构层 — 根本避免膨胀
- 母舰+纸飞机：Agent 生成脚本，脚本独立执行
- 文件式状态机：task_state.json 驱动，支持断点续跑
- 多 Agent 上下文隔离：只通过文件通信

## 五大可复用模式

| 模式 | 触发条件 | 上下文占用 | 复杂度 |
|------|---------|-----------|--------|
| 外部写入优先 | 任何有输出的操作 | 极低 | 低 |
| Pipeline 串行 | 批量同类任务（3~10条） | 稳定 | 中 |
| 脚本卸载 | 数据量大、需重试 | 几乎为零 | 中 |
| 文件式状态机 | 超长任务（20+步） | 极低 | 高 |
| 多 Agent 隔离 | 独立子任务可并行 | 各自隔离 | 高 |

## Claude Code 落地配置

- CLAUDE.md 全局规则：铁律 + 执行策略 + 禁止行为
- Hooks 配置：PostToolUse 拦截大文件返回
- MCP 工具改造：fetch_to_file 替代全文返回
- 工作流模板：批量爬取、大规模重构等场景的 Prompt 模板

## 关联

- [[raw/archive/research/agent-context-window-management]]
- [[wiki/sources/triple-ai-context-window-discussion]]
- [[wiki/sources/context-management-defense-comparison]]
- [[wiki/topics/agent-context-window-management]]
- [[wiki/entities/Claude-Code]]
