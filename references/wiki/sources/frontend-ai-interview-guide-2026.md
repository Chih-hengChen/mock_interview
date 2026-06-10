---
type: source
title: 2026 前端 + AI 面试全面指南
date: 2026-05-02
tags: [interview, AI, frontend, RAG, Agent, MCP, Transformer]
source_count: 1
---

# 2026 前端 + AI 面试全面指南

## 来源

[[raw/archive/interview/2026 前端 + AI 面试全面指南]]

## 核心内容

覆盖 2026 年前端 + AI 面试的 10 大主题，系统性地从基础概念到工程实践。

## 关键要点

### AI 优先级排序（面试准备）
1. RAG（系统设计级）→ 2. Agent（上下文+工具调用）→ 3. 前端 AI（流式+UI+性能）→ 4. Transformer（略懂原理）→ 5. AI Coding → 6. MCP/Skill

### 核心知识体系
- **RAG 全流程**：文档加载→文本分割→Embedding→向量存储→检索→重排序→生成
- **Chunk 策略**：256-512 tokens，20-30% 重叠
- **Hybrid Search**：BM25 + 向量检索，兼顾精确与语义
- **GraphRAG**：知识图谱 + RAG，支持多跳推理
- **Agent 架构**：ReAct（边思考边执行）vs Plan & Execute（先规划后执行）
- **Memory 分层**：Short-term / Long-term / Working / Episodic
- **MCP**：标准化 AI 模型与外部工具/数据源的连接协议
- **Skill**：比 Tool 更高层的能力封装，可包含多个 Tool 的组合逻辑
- **Function Calling**：LLM 输出结构化 JSON 调用外部函数

### 前端 AI 工程
- **Streaming**：SSE（单向推送）vs WebSocket（双向通信）
- **AI UI 设计**：消息气泡、打字机效果、骨架屏、引用溯源
- **Markdown 渲染**：marked/remark + highlight.js + DOMPurify

### 模型工程
- **KV Cache**：缓存已计算 token 的 K/V 矩阵，推理时间从 O(n³) 降到 O(n²)
- **PagedAttention**：vLLM 的分页管理，吞吐量提升 10-20 倍
- **LoRA/QLoRA**：低秩适配器微调，QLoRA 将基础模型量化到 4-bit

### 安全
- **Prompt Injection**：直接注入 vs 间接注入，防御措施（输入过滤、提示词隔离、输出校验）
- **越权防护**：认证→授权→审计→限制

## 关联

- [[wiki/sources/frontend-eight-topics-guide]] — 同批导入的八股文合集
- [[wiki/sources/interview-high-priority-overview]] — 同批导入的高优总览
- [[wiki/entities/RAG]] — RAG 概念详解
- [[wiki/entities/Agent]] — Agent 概念详解
- [[wiki/entities/MCP]] — MCP 协议详解
- [[wiki/topics/interview-prep]] — 面试准备主题
