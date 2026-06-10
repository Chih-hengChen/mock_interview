---
type: source
title: SSR/SSG 与水合（Hydration）深度解析
date: 2026-05-02
tags: [interview, SSR, SSG, ISR, hydration, React, performance]
source_count: 1
---

# SSR/SSG 与水合（Hydration）深度解析

## 来源

[[raw/archive/interview/前端性能优化之 SSR & SSG 相关问题]]

## 核心内容

SSR/SSG/ISR 概念对比，水合（Hydration）原理与优化，React 18 水合改进，接口异常处理策略，缓存方案。

## 关键要点

### SSR vs SSG vs CSR

| 维度 | SSR | SSG | CSR |
|------|-----|-----|-----|
| 渲染时机 | 每次请求服务端生成 HTML | 构建时生成静态 HTML | 客户端 JS 生成 DOM |
| 首屏速度 | 快（直接返回 HTML） | 最快（CDN 静态文件） | 慢（等 JS 执行） |
| SEO | 好 | 最好 | 差 |
| 内容实时性 | 实时 | 静态（需 ISR 更新） | 实时 |
| 服务器压力 | 高（每次请求都渲染） | 低（静态文件） | 低 |

### ISR（Incremental Static Regeneration）

- 解决 SSG 构建时间长 + 内容实时性问题
- 原理：请求时页面过期 → 返回旧页面 → 后台异步重新生成 → 下次访问返回新页面
- 通过 `revalidate` 时间控制更新频率

### 水合（Hydration）

**原理**
1. SSR/SSG 生成静态 HTML → 浏览器直接显示（首屏快）
2. 客户端加载 React JS → 创建虚拟 DOM
3. hydrate 对比现有 DOM → 绑定事件和状态
4. 页面从静态 HTML 变为可交互 React 应用

**常见问题**
- HTML 与客户端 VDOM 不一致 → 警告/闪烁
- 事件未绑定（SSR HTML 无事件）
- 大组件树 hydrate 耗时 → 首屏交互延迟

**React 18 水合优化**
- 可中断渲染（Concurrent Mode）
- 流式水合（Streaming SSR）：边生成 HTML 边发送边水合
- 渐进水合（Progressive Hydration）：先水合重要组件

### 优化策略

**延迟水合（Lazy Hydration）**：非核心组件延迟绑定事件
**部分水合（Partial Hydration）**：只水合有交互的组件

### 接口异常处理

- 超时 + 重试机制
- 兜底数据/占位内容
- 异步渲染非关键模块
- 页面缓存 + 片段缓存

### 缓存方案

- 页面缓存：热点页面 Redis/CDN 缓存
- 片段缓存：导航/推荐模块单独缓存
- 缓存失效：TTL 或 webhook 主动更新
- 兜底：缓存失效返回旧页面

## 关联

- [[wiki/sources/browser-rendering-performance]] — 浏览器渲染原理与性能优化
- [[wiki/topics/interview-prep]] — 面试准备
