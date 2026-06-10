---
type: entity
category: concept
title: Transformer
tags: [AI, deep-learning, attention, LLM]
---

# Transformer

## 概述

2017 年 Google 在 "Attention Is All You Need" 中提出的基于注意力机制的神经网络架构，完全摒弃 RNN/CNN，成为现代 LLM 的基础。

## 核心组件

| 组件 | 作用 |
|------|------|
| Embedding | 将 token 转为向量 |
| Positional Encoding | 注入位置信息 |
| Multi-Head Attention | 多头自注意力，捕捉不同维度关系 |
| Feed-Forward Network | 前馈网络，非线性变换 |
| Layer Norm | 层归一化，稳定训练 |
| Residual Connection | 残差连接，缓解梯度消失 |

## Self-Attention 计算

1. 输入 X 分别乘以 WQ、WK、WV 得到 Q、K、V
2. Attention(Q, K, V) = softmax(QK^T / sqrt(d_k)) * V
3. Q（查询）：当前 token 想查询什么信息
4. K（键）：每个 token 能提供什么信息
5. V（值）：实际传递的信息内容
6. 除以 sqrt(d_k) 防止点积过大导致 softmax 梯度消失

## Attention vs RNN

| 特性 | RNN | Attention |
|------|-----|-----------|
| 并行性 | 串行计算 | 完全并行 |
| 长距离依赖 | 梯度消失 | 直接连接，距离无关 |
| 计算复杂度 | O(n) 每步 | O(n²) 整体 |
| 可解释性 | 弱 | 强（注意力权重可视化） |

## 架构特点

- Encoder-Decoder 结构（GPT 只用 Decoder）
- 并行计算（相比 RNN 的串行）
- 长距离依赖建模能力强

## KV Cache

自回归生成过程中缓存已计算 token 的 Key 和 Value 矩阵，避免重复计算。
- 时间复杂度从 O(n³) 降到 O(n²)
- 优化策略：PagedAttention（vLLM）、MQA/GQA（减少缓存）、量化压缩（INT8/INT4）

## 关联

- [[wiki/entities/RAG]] — RAG 使用 Transformer 作为生成模型
- [[wiki/entities/Agent]] — Agent 的 LLM 推理基于 Transformer
- [[wiki/sources/frontend-ai-interview-guide-2026]] — 来源：AI 面试指南
