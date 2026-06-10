---
type: entity
category: concept
title: MCP (Model Context Protocol)
tags: [AI, protocol]
---

# MCP (Model Context Protocol)

## 定义

Anthropic 提出的开放协议，标准化 AI 模型与外部工具/数据源的连接方式。解决工具接入碎片化、上下文传递困难、生态封闭。

## 层级关系

```
Function Call (模型能力) → MCP (通信协议) → Skill (能力抽象)
```

MCP 是更高层协议，Function Call 可以是 MCP 的实现方式之一。

## 实际应用

- **Figma MCP**：读取设计稿 → 提取 Design Token → 生成代码
- **RAG 检索**封装为 MCP 能力节点
- **业务 API** 通过 MCP Server 暴露
- **内部工具**封装为 MCP 能力节点，在 Agent 编排层做调用决策

## MCP vs Function Call

| 特性 | Function Call | MCP |
|------|--------------|-----|
| 层级 | 模型能力 | 通信协议 |
| 作用 | 模型输出调用意图 | 标准化工具通信 |
| 关系 | MCP 可以使用 Function Call | Function Call 不依赖 MCP |

## MCP vs 传统 API

| 维度 | 传统 API | MCP |
|------|----------|-----|
| 协议 | HTTP/REST | 标准化协议 |
| 描述 | 文档说明 | Schema 定义 |
| 发现 | 人工对接 | 自动发现 |
| 上下文 | 手动传递 | 协议内置 |
| 安全 | 各自实现 | 统一权限 |

## 与 Skill 的关系

MCP 是通信协议（基础设施），Skill 是能力抽象（上层应用）。MCP 是 Skill 的通信载体之一，两者是正交关系。

## 关联

- [[wiki/entities/RAG]]
- [[wiki/entities/Agent]]
- [[wiki/entities/Function-Calling]]
- [[wiki/sources/ai-interview-qa]]
- [[wiki/sources/frontend-ai-interview-guide-2026]]
