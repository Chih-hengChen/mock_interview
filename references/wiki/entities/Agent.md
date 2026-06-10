---
type: entity
category: concept
title: Agent (智能体)
tags: [AI, architecture]
---

# Agent (智能体)

## 定义

能感知环境、自主决策、执行动作并完成目标的智能系统。核心能力：Planning + Memory + Tool Use。

## 与 LLM 的区别

LLM 是文本生成，Agent 是规划+记忆+工具使用的完整系统。

## 核心架构

### ReAct (Reasoning + Acting)
```
Thought → Action → Observation → 循环
```

### Plan & Execute
先制定完整计划，再按步骤执行。适合确定性任务。

### 多 Agent 协作
- 层级式：主 Agent 分配子任务
- 平等协商：多 Agent 讨论决策
- 流水线：按序处理

## 工具调用

- **Function Calling**：LLM 输出结构化 JSON 调用外部函数
- **Tool Schema 设计**：命名清晰、参数明确、粒度适中
- **防护**：参数校验、权限控制、沙箱执行、人工确认、回滚机制

## 上下文管理

| 方法 | 原理 |
|------|------|
| 滑动窗口 | 保留最近 N 轮对话 |
| 摘要压缩 | 历史对话生成摘要 |
| 关键信息提取 | 提取实体、意图保留 |
| 向量检索 | 历史存入向量库，按需检索 |

## Memory 分层

| 类型 | 说明 | 实现 |
|------|------|------|
| Short-term | 当前会话上下文 | 直接传入 prompt |
| Long-term | 跨会话记忆 | 向量数据库存储 |
| Working | 任务执行中的临时状态 | 变量存储 |
| Episodic | 具体事件记忆 | 日志记录 |

## 防止无限循环

- 最大步数限制 / 重复检测 / 超时机制 / 人工介入接口

## 上下文窗口管理（长任务）

Agent 执行长任务时的核心挑战：上下文窗口被中间结果撑爆。

关键原则：
- **Context 是 Cache，不是数据库** — 上下文只放当前步骤必须的信息
- **Agent 是调度员，不是执行者** — 大数据处理应卸载给脚本
- **写后即忘** — 工具只返回元数据，原始内容直接落盘

五大模式：外部写入优先 → Pipeline 串行 → 脚本卸载 → 文件式状态机 → 多 Agent 上下文隔离

详见 → [[wiki/topics/agent-context-window-management]]

## 关联

- [[wiki/entities/RAG]]
- [[wiki/entities/MCP]]
- [[wiki/entities/Function-Calling]]
- [[wiki/entities/Transformer]]
- [[wiki/entities/Claude-Code]]
- [[wiki/entities/context-mode]]
- [[wiki/topics/agent-context-window-management]]
- [[wiki/sources/ai-interview-qa]]
- [[wiki/sources/frontend-ai-interview-guide-2026]]
