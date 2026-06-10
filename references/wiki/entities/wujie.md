---
type: entity
category: technology
title: Wujie (无界微前端)
tags: [frontend, micro-frontend, architecture]
---

# Wujie (无界微前端)

## 定义

基于 Web Components + iframe 双重隔离机制的微前端框架。核心理念：**渲染与逻辑分离**。

## 架构原理

- **iframe** → JS 逻辑隔离（天然沙箱，纯净执行上下文）
- **Web Components Shadow DOM** → 视图隔离（CSS/DOM 隔离）
- 底层劫持 iframe 的 `document` 操作，将 DOM 代理到 Web Component 中

## 为什么选 Wujie

- 对比 qiankun：侵入性极小，只需封装组件传入 URL
- 对比 Module Federation：颗粒度太细，适合组件级共享，不适合两个成熟应用的挂载

## 性能优化方案

| 策略 | 说明 |
|------|------|
| preload | 预加载子应用资源 |
| keep-alive | 缓存子应用实例，避免重复挂载/卸载 |
| LRU | 缓存淘汰算法，控制子应用实例数量，防止内存爆栈 |

## 通信分层设计

| 频次 | 方案 | 示例 |
|------|------|------|
| 低频 | Props/Config 初始化传递 | startApp 配置项 |
| 中频 | EventBus 消息驱动 | 全局遮罩通知 |
| 高频 | 主应用 Store 共享下发 | window.$wujie.props.store |

## 常见问题

- **全局遮罩**：子应用只发信号，主应用负责在最高层级渲染 Modal
- **路由同步**：主应用驱动，子应用映射

## 关联

- [[wiki/topics/micro-frontend]]
