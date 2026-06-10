---
type: source
title: AI 面试 Q&A 全集
date: 2026-04
tags: [interview, AI, frontend]
source_count: 1
---

# AI 面试 Q&A 全集

## 概述

全面的 AI 前端面试知识库，涵盖 10 大主题。来源：[[raw/archive/interview/ai-interview-qa]]

## 核心要点

### 1. AI 基础认知
- **LLM** vs 传统 NLP：预训练+提示 vs 任务特定训练
- **Prompt Engineering**：Zero-shot / Few-shot / CoT / Role Prompting / Structured Output
- **幻觉 (Hallucination)**：缓解策略包括 RAG、事实核查、约束生成、RLHF
- **AI 体系关系**：Agent → RAG + Skills → Function Call → MCP → 外部工具

### 2. Transformer 架构
- 核心组件：Embedding → Positional Encoding → Multi-Head Attention → FFN → Layer Norm
- **Self-Attention**：Attention(Q,K,V) = softmax(QK^T / sqrt(d_k)) * V
- **KV Cache**：缓存已计算 token 的 K/V，推理复杂度从 O(n³) 降到 O(n²)
- 优化：PagedAttention、MQA/GQA、量化

### 3. RAG 检索增强生成
- Pipeline：文档加载 → Chunk → Embedding → 向量存储 → 检索 → Rerank → 生成
- **Hybrid Search**：score = alpha * 向量分数 + (1-alpha) * BM25分数
- **GraphRAG**：知识图谱 + RAG，适合多跳推理

### 4. Agent 智能体
- 核心能力：Planning + Memory + Tool Use
- **ReAct**：Thought → Action → Observation 循环
- **Function Calling**：LLM 输出结构化 JSON 调用外部函数

### 5. MCP (Model Context Protocol)
- Anthropic 提出的开放协议，标准化 AI 与外部工具的连接
- MCP > Function Call（更高层协议）
- **Figma MCP**：读取设计稿 → 提取 Design Token → 生成代码

### 6. 前端 AI 工程
- SSE vs WebSocket：单向推送 vs 双向通信，AI 场景优先 SSE
- 长对话优化：虚拟列表、增量渲染、消息分页

### 7. Skill 能力抽象
- Skill > Tool > Function Call（层级关系）
- 设计原则：按"业务能力"拆分，而非按 API 拆分

## 优先级

面试准备优先级：RAG > Agent > 前端 AI > Transformer > AI Coding > MCP/Skill

## 关联

- [[wiki/topics/ai-interview-prep]]
- [[wiki/entities/RAG]]
- [[wiki/entities/Agent]]
- [[wiki/entities/MCP]]
