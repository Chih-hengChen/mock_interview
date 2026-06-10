---
type: topic
title: React 渲染机制
tags: [frontend, react, interview]
---

# React 渲染机制

## 概述

React 底层渲染原理的核心知识，面试高频深度考点。

## Fiber 架构

Fiber 是 React 16+ 的调度核心。每个组件对应一个 Fiber 节点，形成链表结构。

### 双缓存 (Double Buffering)
- **current 树**：当前屏幕显示的 Fiber 树
- **workInProgress 树**：内存中正在构建的新 Fiber 树
- 节点间通过 `alternate` 属性互相连接
- Reconciliation 完成后，`FiberRootNode.current` 指向 workInProgress 根节点

### Lane 优先级调度
- Lane 是 32 位二进制数（如 `0x0001`），通过位运算确定优先级
- 用户输入优先级最高
- 只能中断 Reconciliation（Diff）阶段，Commit 阶段同步执行

### shouldYield 机制
- 基于 `MessageChannel` + `performance.now()` 实现
- 默认 5ms 时间切片
- **关键纠正**：不是"监听用户输入设 bool"，而是时间片到期后主动交出主线程
- 交出控制权后，浏览器才有机会处理积压的用户输入事件

## 性能优化

### useMemo 的陷阱
- 过度使用会导致性能下降
- 原因：render 阶段遍历 `memoizedState` 和 deps 有开销；useMemo 捕获作用域（闭包）带来内存压力
- 简单计算不需要 useMemo

### 定位无效渲染
- React Profiler 关注 `render duration` 和 `render count`
- 追踪触发源：父组件 vs 关键输入
- 优化手段：拆组件 + React.memo

## 面试答题要点

面试回答时需要精确区分：Render 阶段（可中断）vs Commit 阶段（同步），以及 shouldYield 的时间驱动本质。

## 关联

- [[wiki/sources/react-principles-interview]]
- [[wiki/sources/react-interview-qa-complete]]
