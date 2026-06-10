---
type: entity
category: concept
title: Function Calling
tags: [AI, LLM, tool-use, Agent]
---

# Function Calling

## 概述

LLM 根据用户输入和可用函数定义，输出结构化 JSON 表示要调用的函数及参数。是 Agent 工具调用的基础机制。

## 调用流程

```
用户输入 + 函数定义 → LLM → 函数调用 JSON → 执行函数 → 结果返回 LLM
```

## 示例

```json
{
  "name": "get_weather",
  "arguments": {
    "location": "北京",
    "date": "2024-01-01"
  }
}
```

## Tool Schema 设计原则

- 命名清晰：动词 + 名词（如 getWeather）
- 参数明确：类型、必填、描述
- 粒度适中：一个工具做一件事

## 防止错误调用

| 层级 | 措施 |
|------|------|
| 参数校验 | JSON Schema 验证 |
| 权限控制 | 工具级别权限管理 |
| 沙箱执行 | 隔离环境运行 |
| 人工确认 | 高风险操作二次确认 |
| 回滚机制 | 失败时恢复原状 |

## 与 MCP 的关系

- Function Call 是模型能力（输出调用意图）
- MCP 是通信协议（标准化工具通信）
- MCP 可以使用 Function Call 作为实现方式之一
- Function Call 不依赖 MCP

## 关联

- [[wiki/entities/Agent]] — Agent 通过 Function Calling 调用工具
- [[wiki/entities/MCP]] — MCP 是更高层的通信协议
- [[wiki/sources/frontend-ai-interview-guide-2026]] — 来源：AI 面试指南
