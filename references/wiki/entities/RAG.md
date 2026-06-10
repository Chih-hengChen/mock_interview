---
type: entity
category: concept
title: RAG (检索增强生成)
tags: [AI, architecture]
---

# RAG (Retrieval-Augmented Generation)

## 定义

将外部知识检索与大语言模型生成相结合的技术框架。解决知识时效性、幻觉问题、领域知识不足、可溯源性。

## 核心 Pipeline

```
文档加载 → 文本分割(Chunk) → Embedding → 向量存储 → 检索 → 重排序(Rerank) → 生成
```

## 关键技术选型

| 环节 | 技术点 |
|------|--------|
| Chunk | 固定长度/递归切分/语义切分，256-512 tokens，20-30% 重叠 |
| Embedding | 中文选 BGE/M3E，英文选 OpenAI ada-003 |
| 检索 | Hybrid Search = alpha * 向量分数 + (1-alpha) * BM25分数 |
| Rerank | Cross-encoder / ColBERT / LLM Rerank |

## 进阶

- **GraphRAG**：知识图谱 + RAG，适合复杂多跳推理、关系密集型领域（医疗、法律）
- **多文档冲突**：时效优先 / 置信度加权 / 多答案呈现 / 一致性检测
- **长文档处理**：分层摘要 / Map-Reduce / 滑动窗口 / 图谱构建
- **前端实现**：SSE 流式 + Citation 引用展示 + 骨架屏 + 打字机效果

## RAG vs Fine-tuning

| 维度 | RAG | Fine-tuning |
|------|-----|-------------|
| 数据需求 | 无需训练 | 需要标注数据 |
| 成本 | 低（检索成本） | 高（训练成本） |
| 时效性 | 实时更新知识库 | 需要重新训练 |
| 适用场景 | 知识频繁更新 | 特定任务风格 |

## 面试优先级

**最高优先级**（系统设计级），面试必考。

## 关联

- [[wiki/entities/Agent]]
- [[wiki/entities/MCP]]
- [[wiki/entities/Transformer]]
- [[wiki/entities/Function-Calling]]
- [[wiki/sources/ai-interview-qa]]
- [[wiki/sources/frontend-ai-interview-guide-2026]]
