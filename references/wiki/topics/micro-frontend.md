---
type: topic
title: 微前端架构
tags: [frontend, architecture, interview]
---

# 微前端架构

## 概述

微前端架构选型与实战经验总结，涵盖 Wujie、qiankun、Module Federation 的对比与实践。

## 技术选型对比

| 方案 | 原理 | 优势 | 劣势 |
|------|------|------|------|
| qiankun | Proxy + 快照沙箱 | 成熟 | 主子应用侵入大 |
| Wujie | iframe + Web Components | 侵入小，物理隔离 | iframe 性能开销 |
| Module Federation | Webpack 5 插件 | 组件级共享 | 颗粒度太细，不适合成熟应用挂载 |

## Wujie 核心原理

**渲染与逻辑分离：**
- iframe → JS 逻辑隔离（天然纯净执行上下文）
- Web Components Shadow DOM → 视图隔离（CSS/DOM）
- 底层劫持 iframe `document`，DOM 代理到 Web Component

**注意：不要把 iframe 和 Web Components 的职责说反！**

## 性能优化

| 策略 | 说明 |
|------|------|
| preload | 预加载子应用资源 |
| keep-alive | 缓存子应用实例 |
| LRU | 缓存淘汰，防止内存爆栈（高级感拉满） |

## 通信分层（架构师思维）

| 频次 | 方案 | 示例 |
|------|------|------|
| 低频 | Props/Config | startApp 初始化 |
| 中频 | EventBus | 全局遮罩通知 |
| 高频 | 主应用 Store | window.$wujie.props.store |

## 常见填坑

- **全局遮罩**：子应用发信号，主应用在最高层级渲染
- **路由同步**：主应用驱动，子应用映射
- **跨技术栈通信**：高阶函数封装或发布订阅模式抹平框架差异

## 面试高光

- LRU 缓存淘汰策略（将前端问题上升到计算机科学高度）
- 按频次分层的通信设计（DDD 边界划分思维）
- 跨技术栈 Store 传递的响应式丢失处理

## 关联

- [[wiki/entities/wujie]]
