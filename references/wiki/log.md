---
type: log
---

# Wiki 变更日志

Append-only 时间线记录。每条以 `## [YYYY-MM-DD] type | title` 格式开头，方便 `grep "^## \[" log.md | tail -5` 查看最近条目。

## [2026-05-01] init | 知识库初始化

- 搭建三层架构：raw/（原始资料）、wiki/（LLM 维护的知识库）、CLAUDE.md（schema）
- 从 4 个原始资料中提炼出 14 个 wiki 页面（4 sources + 6 entities + 4 topics）
- 创建 index.md 和 log.md
- 创建 CLAUDE.md 作为 wiki 维护 schema

**来源：** LLM wiki.md 方法论文档

## [2026-05-01] query | LLM Wiki vs RAG 对比分析

- 新增 topic 页面 [[wiki/topics/llm-wiki-vs-rag]]
- 分析了 LLM Wiki（预先编译）和 RAG（即时检索）的本质差异
- 明确了各自的适用场景和边界
- 更新了 index.md（total_pages: 15）

**触发：** 用户提问"LLM Wiki 能否替代 RAG"

## [2026-05-02] ingest | Batch 1: 综合指南（3 files）

- 摄入 3 个面试资料：2026前端+AI面试全面指南、八股文合集、高优总览
- 创建 3 个 source 页：frontend-ai-interview-guide-2026、frontend-eight-topics-guide、interview-high-priority-overview
- 创建 2 个新实体页：Transformer、Function-Calling
- 更新 3 个实体页：RAG（+RAG vs Fine-tuning、长文档处理）、Agent（+Memory分层、上下文管理、防无限循环）、MCP（+MCP vs Function Call、MCP vs 传统 API、与 Skill 关系）
- 更新 interview-prep 主题页：补充前端高频考点清单、手写题、场景题
- 更新 index.md（total_pages: 20, total_sources: 7）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第一批，共 46 文件待处理）

## [2026-05-02] ingest | Batch 2: JavaScript（5 files）

- 摄入 5 个 JS 面试资料：JS 高频面试题、手写题、this 指向题、闭包/作用域/异步题、代码输出题
- 创建 5 个 source 页：js-interview-high-frequency、js-handwriting-exercises、js-this-keyword-questions、js-closure-scope-async-output、js-code-output-questions
- 更新 interview-prep 主题页：补充 JS 高频考点分梯队清单、代码输出题核心模式、异步手写模板
- 更新 index.md（total_pages: 25, total_sources: 12）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第二批，剩余 41 文件待处理）

## [2026-05-02] ingest | Batch 3: CSS/TypeScript/网络/HTML（6 files）

- 摄入 6 个面试资料：CSS 面试指南、CSS 手写题、TypeScript 高频题、计算机网络、HTML 基础、Babel TS 类型检查
- 创建 6 个 source 页：css-interview-guide、css-handwriting-exercises、ts-interview-high-frequency、computer-network-interview、html-interview-basics、babel-ts-type-checking
- 更新 interview-prep 主题页：补充 CSS 高频考点（布局/BFC/响应式/手写）、计算机网络高频考点（HTTP 版本/HTTPS/TCP/缓存/跨域）、TypeScript 和 HTML 必背清单
- 更新 index.md（total_pages: 31, total_sources: 18）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第三批，剩余 35 文件待处理）

## [2026-05-02] ingest | Batch 4: React（6 files）

- 摄入 6 个 React 面试资料：React 原理精简版、React 原理深度版、超全八股问题清单、手写场景题、CRUD 项目亮点、项目介绍
- 创建 4 个 source 页（合并重叠内容）：react-principles-interview（2 files）、react-interview-qa-complete、react-handwriting-scenarios、react-project-experience（2 files）
- 更新 interview-prep 主题页：补充 React 高频考点清单（Fiber/Hooks/Diff/事件/Redux/版本差异）
- 更新 index.md（total_pages: 35, total_sources: 22）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第四批，剩余 29 文件待处理）

## [2026-05-02] ingest | Batch 5: Vue（5 files）

- 摄入 5 个 Vue 面试资料：Vue 原理、Vue 高频面试题、Vue 生命周期详解、Vue 2 vs Vue 3 Diff 对比、Vue 项目专题
- 创建 3 个 source 页（合并重叠内容）：vue-principles-interview（3 files）、vue-lifecycle-deep-dive、vue-diff-algorithm-comparison
- 更新 interview-prep 主题页：补充 Vue 高频考点清单（响应式/Diff/生命周期/Computed vs Watch/Pinia/nextTick）
- 更新 index.md（total_pages: 38, total_sources: 25）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第五批，剩余 24 文件待处理）

## [2026-05-02] ingest | Batch 6: 工程化/构建（3 files）

- 摄入 3 个工程化面试资料：Vite 常见面试题与原理精讲、前端工程化×构建工具、Babel 转译器解析
- 创建 2 个 source 页（合并重叠内容）：frontend-engineering-build-tools（2 files）、babel-transpiler-compilation
- 更新 index.md（total_pages: 40, total_sources: 27）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第六批，剩余 21 文件待处理）

## [2026-05-02] ingest | Batch 7: 浏览器/性能（4 files）

- 摄入 4 个浏览器/性能面试资料：浏览器原理、浏览器渲染原理延伸前端性能优化、性能优化、前端性能优化之 SSR & SSG
- 创建 2 个 source 页（合并重叠内容）：browser-rendering-performance（3 files）、ssr-ssg-hydration
- 更新 interview-prep 主题页：补充浏览器/性能高频考点（渲染管线/Event Loop/回流重绘/SSR/SSG）
- 更新 index.md（total_pages: 42, total_sources: 29）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第七批，剩余 14 文件待处理）

## [2026-05-02] ingest | Batch 8: AI/Agent/Skill（4 files）

- 摄入 4 个 AI 面试资料：大厂 AI 侧真题、AI 面试真题总结、如何利用 AI 协作前端开发、Skill 指南与示例
- 创建 2 个 source 页（合并重叠内容）：ai-interview-agent-sse-rag（3 files）、ai-skill-design-guide
- 更新 interview-prep 主题页：补充 AI 高频考点清单（Agent/SSE/RAG/MCP/Skill/AI Coding/Prompt Engineering）
- 更新 index.md（total_pages: 44, total_sources: 31）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第八批，剩余 10 文件待处理）

## [2026-05-02] ingest | Batch 9: 面经（4 files）

- 摄入 4 个面经资料：美团前端面试面经总结、美团二面面经、美团八股面经、字节面经
- 创建 2 个 source 页（合并重叠内容）：meituan-frontend-interview（3 files）、bytedance-frontend-interview
- 更新 index.md（total_pages: 46, total_sources: 33）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第九批，剩余 6 文件待处理）

## [2026-05-02] ingest | Batch 10: 场景题/组件/项目/其他（6 files）

- 摄入 6 个面试资料：JS 基础笔记、前端场景题整理、前端组件设计教学、后台管理系统、相对低频场景题、解决问题的过程
- 创建 5 个 source 页（合并重叠内容）：js-fundamentals-notes、frontend-scenario-questions（2 files）、component-design-methodology、admin-system-project-guide、problem-solving-narratives
- 更新 index.md（total_pages: 51, total_sources: 38）
- 移动文件：buffer/yuque-export/ → archive/interview/

**来源：** 语雀导出（第十批，全部 46 文件处理完毕）

## [2026-05-02] plan | 前端面试 6 天冲刺计划

- 新增 topic 页面 [[wiki/topics/interview-study-plan]]
- 6 天计划，每天 8 小时，每个知识点附 wiki source 链接
- 涵盖：JS 核心 → React/Vue → 网络/浏览器/TS/工程化 → 项目表达 → AI 方向 → 真题模拟
- 更新 index.md（total_pages: 52）

## [2026-05-02] ingest | Agent CLI 上下文窗口管理研究（5 files）

- 摄入 5 个研究资料：ChatGPT/DeepSeek/Gemini 对话（同问题三 AI 对比）、综合文章、三层防御对比
- 创建 3 个 source 页：triple-ai-context-window-discussion（3 files）、agent-context-window-management-guide、context-management-defense-comparison
- 创建 2 个新实体页：Claude-Code（CLI 编码助手）、context-mode（MCP 上下文管理插件）
- 更新 1 个实体页：Agent（+上下文窗口管理章节）
- 新增 topic 页：agent-context-window-management（三大防线+五大模式+落地配置）
- 更新 index.md（total_pages: 58, total_sources: 41）
- 移动文件：buffer/ → archive/research/

**来源：** Agent CLI 长任务上下文窗口管理研究资料

## [2026-05-03] ingest | 浏览器原理完整复习手册
- 来源：4 文件（完整复习手册 + 3 主题块总结）归档至 raw/archive/browser/
- 新增 source：browser-principles-complete-guide
- 新增 entities：V8、Event-Loop、TCP-IP、HTTP
- 新增 topic：browser-principles（6 模块知识地图 + 8 大易错点）
- 更新 index.md（total_pages: 63, total_sources: 42）

## [2026-05-03] ingest | 浏览器原理详细原文（36 篇 + 212 图）
- 归档 6 个目录至 raw/archive/browser/（保留原始目录结构和图片相对路径）
  - 宏观视角上的浏览器（6 篇）
  - V8 工作原理（3 篇）
  - 浏览器中的 JS 执行机制（5 篇）
  - 页面循环系统（6 篇）
  - 浏览器中的页面（8 篇）
  - 浏览器中的网络（8 篇）
- 更新 source: browser-principles-complete-guide（source_count: 40）
