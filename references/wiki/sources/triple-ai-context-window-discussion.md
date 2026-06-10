---
type: source
title: 三大 AI 论 Agent CLI 上下文窗口管理
date: 2026-05-02
tags: [agent, context-window, Claude-Code, engineering, AI-engineering]
source_count: 3
---

# 三大 AI 论 Agent CLI 上下文窗口管理

向 ChatGPT、DeepSeek、Gemini 提出同一问题：Agent CLI 执行长任务时上下文被撑爆的痛点及解决方案。

## 问题场景

使用 Claude Code CLI 批量爬取 URL 转 markdown，3~4 篇文章即打爆上下文窗口，自动 compact 丢失关键上下文，子 Agent 与 MCP 连接不稳定，fallback 回主 session 后二次爆炸。最终通过本地脚本方式解决。

## ChatGPT 核心观点

- **上下文管理 = 外部化存储 + 工具不返回大内容 + 主上下文只保留进度信息**
- 分层记忆架构：锚定区（不可压缩）→ 工作区（当前步骤）→ 短期上下文 → 外部化存储
- 落地方案：CLAUDE.md 全局规则 + Hook 拦截 + MCP 工具改造（fetch_and_save 替代全文返回）
- 进阶模式：母舰+纸飞机（Agent 生成脚本，脚本独立执行）、文件式状态机

## DeepSeek 核心观点

- **Agent as Orchestrator, Code as Worker** — LLM 应当只做调度，不做执行
- 分离控制流与数据流：web_reader 工具绝不允许将全文返回给 LLM
- 三大 Hook 设计：onBeforePlan（任务分类）→ onContextThreshold（水位警告）→ onToolFail（失败降级到脚本）
- 落地 Claude Code：AGENT_RULES.md + 黑盒日志法 + 预先封装 CLI 小脚本

## Gemini 核心观点

- **Context 是 Cache，不是数据库** — 把上下文当临时计算区
- 三层存储模型：Working Memory → Episodic Memory → Semantic Memory
- Task OS 四模块：Planner + Kernel（Context Budget Manager）+ Memory Layer + Execution Engine
- 五大模式：外部写入优先、Pipeline 串行、脚本卸载、文件式状态机、多 Agent 上下文隔离

## 三者共识

1. 上下文窗口是临时计算区，不是数据仓库
2. Agent 应该是调度员，不是执行者
3. 文件系统是最可靠的外部记忆
4. 全局约束 + 工具设计 + Hook 是三大落地手段
5. 规划阶段就应感知上下文成本，而非事后压缩

## 关联

- [[raw/archive/research/chagpt]]
- [[raw/archive/research/deepseek]]
- [[raw/archive/research/gemini]]
- [[wiki/topics/agent-context-window-management]]
- [[wiki/entities/Agent]]
- [[wiki/entities/Claude-Code]]
