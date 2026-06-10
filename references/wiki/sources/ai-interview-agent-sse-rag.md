---
type: source
title: AI 面试真题与 Agent/SSE/RAG 全面总结
date: 2026-05-02
tags: [interview, AI, Agent, SSE, RAG, MCP, Prompt, AI-Coding]
source_count: 3
---

# AI 面试真题与 Agent/SSE/RAG 全面总结

## 来源

- [[raw/archive/interview/26 大厂最新 AI 侧真题]]
- [[raw/archive/interview/AI 面试真题总结]]
- [[raw/archive/interview/如何利用 AI 协作前端开发]]

## 核心内容

AI/Agent 面试通用备战手册，涵盖 Agent 概念、SSE 流式输出、RAG 原理、MCP 协议、Tool vs Skill、AI Coding、Prompt Engineering、系统设计。附带大厂真题（字节/腾讯/美团/阿里/小红书）。

## 关键要点

### AI 面试答题框架

**标准结构**：背景 → 目标 → 方案 → 实现 → 难点 → 权衡 → 扩展

**万能保命句**
- "这个点我更偏工程实现角度理解"
- "我当前真实做过的是 A、B、C，D 是我延伸了解的部分"
- "区分'做过'和'了解过'"

### Agent 核心概念

**Agent = 模型 + 工具 + 上下文 + 执行策略**
- 模型层：理解、推理、生成
- 工具层：搜索/数据库/HTTP/代码执行
- 记忆/上下文层：用户信息、历史消息、外部知识
- 规划/执行层：决定下一步做什么
- 观测/安全层：记录过程、限制权限、处理失败

**Agent vs AI 应用**
- AI 应用：产品中用到模型能力
- Agent：更强调有目标、可调用工具、自主决定下一步

### SSE 流式输出

**为什么用 SSE**
- AI 文本生成是 server push 场景，SSE 基于 HTTP 单向推送足够
- 比 WebSocket 更轻量，接入调试简单

**SSE vs WebSocket**
- SSE：单向、轻量、适合 AI 输出流/日志流/进度流
- WebSocket：双向、重量、适合 IM/协同编辑/多人实时

**流式输出实现**
- 后端：调用模型流式接口 → 按 chunk 读取 → 包装 SSE → done/error 事件
- 前端：fetch + ReadableStream / EventSource → TextDecoder 解码 → SSE 协议解析 → 更新 UI

**chunk 不一定是完整 JSON**：底层按字节流切分，需先流式解码 → 按 SSE 消息边界拆分 → 完整 data 再 JSON parse

**中断 SSE**：fetch 用 AbortController，EventSource 用 close()

**断流重连**：区分流是否具备可恢复语义，AI 对话流不能简单断了就接着播

**打字机效果**：buffer + setInterval/requestAnimationFrame，把模型返回节奏和 UI 展示节奏解耦

### RAG 原理

**离线建库**：导入文档 → 解析 → 清洗 → 分块 → embedding → 存入向量库
**在线问答**：用户输入 → query 向量化 → 检索 chunk → 组装 prompt → 模型生成 → 返回答案+引用

**难点**：文档解析质量、切片策略、检索质量、工程链路完整性
**局限**：检索错→生成错、分块丢上下文、长文档窗口限制、工程成本高

### MCP 协议

- 让模型标准化访问外部工具和上下文的接口/协议
- 解决：工具怎么接、上下文怎么暴露、调用方式怎么标准化

### Tool vs Skill

- Tool：具体能力单元（搜索/发请求/查数据库）— "能做什么"
- Skill：程序性知识/SOP，组合使用工具的方法 — "怎么做事"

### AI Coding

**AI 在开发中的占比**：整体编码/调试/方案验证 30%-40%，核心架构/技术选型/业务逻辑自己主导

**AI Coding 的四层 review**
1. 功能是否满足需求
2. 是否符合现有数据流/目录结构/命名风格
3. 复杂度是否合理，有无过度抽象
4. 性能/边界/类型/异常风险

**Prompt 设计三层**
- 角色层：你是谁
- 任务层：要完成什么
- 约束层：输出格式/禁止事项/边界条件

**确定性任务重约束，探索性任务重引导**

### 系统设计：AI 对话系统前端

四层切入：
1. 交互层：消息列表、输入框、流式输出、中断、重试、引用展示
2. 状态层：会话状态、历史消息、streaming 状态、错误状态
3. 协议层：text/done/error/tool/reference 消息协议
4. 可用性层：自动滚动、断流处理、markdown 渲染、暂停跟随

### 面试真题速查

- **美团**：AI Coding 占比、怎么用 AI
- **字节**：Skill 边界设计、Agent 设计
- **阿里云**：并发接口调用 + 降级策略（Promise.allSettled）
- **小红书**：多轮会话 Agent 设计（意图识别→对话管理→工具调用→回复生成）

## 关联

- [[wiki/sources/ai-skill-design-guide]] — Skill 设计指南
- [[wiki/entities/Agent]] — Agent 实体页
- [[wiki/entities/RAG]] — RAG 实体页
- [[wiki/entities/MCP]] — MCP 实体页
- [[wiki/topics/interview-prep]] — 面试准备
