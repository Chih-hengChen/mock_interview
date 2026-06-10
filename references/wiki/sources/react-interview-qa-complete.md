---
type: source
title: 超全 React 八股问题清单
date: 2026-05-02
tags: [interview, React, Hooks, Fiber, Redux, HOC, lifecycle]
source_count: 1
---

# 超全 React 八股问题清单

## 来源

[[raw/archive/interview/超全 React 八股问题]]

## 核心内容

React 面试高频问题大纲，按主题分类的问题清单，覆盖 Hooks、Fiber、Diff、VDOM、版本差异、事件、setState、HOC、Redux、生命周期。

## 关键要点

### 问题分类与频率

**Hooks 原理（29 题）**：renderWithHooks、链表存储、顺序调用原因、useState/useEffect/useRef/useMemo/useCallback 实现、闭包陷阱、useLayoutEffect 区别、自定义 Hook

**Fiber 架构（24 题）**：引入原因、数据结构、双缓存、render/commit 两阶段、beginWork/completeWork、effectList、flags、Scheduler、时间切片、shouldYield、Lanes 模型

**Reconciliation & Diff（11 题）**：核心策略、同层比较、type 判断、key 作用、index 作 key 问题、列表更新判断

**VDOM（6 题）**：为什么需要、优势、不做细粒度更新原因、多平台渲染

**版本差异（8 题）**：React 15→16→17→18 演进、自动批处理、startTransition、createRoot、StrictMode、Concurrent Mode

**事件机制（5 题）**：事件委托、合成事件、React 16 vs 17 区别、配合批量更新

**setState（4 题）**：同步异步、React 18 变化、触发更新流程

**HOC（9 题）**：定义、实现原理、使用场景、vs Render Props、vs Hooks、ref/静态方法丢失

**Redux（10 题）**：三大原则、数据流、核心 API、Redux Toolkit、createSlice、createAsyncThunk、范式化 state

**生命周期（6 题）**：三阶段、类组件方法、Hooks 替代、受控/非受控组件

**综合认知（8 题）**：React 理解、核心特点、JSX、vs Vue 更新机制、多端渲染

## 关联

- [[wiki/sources/react-principles-interview]] — React 原理深度总结
- [[wiki/sources/react-handwriting-scenarios]] — React 手写场景题
- [[wiki/topics/react-rendering]] — React 渲染机制专题
- [[wiki/topics/interview-prep]] — 面试准备
