---
type: source
title: React 手写场景题应对指南
date: 2026-05-02
tags: [interview, React, hand-writing, Hooks, component-design]
source_count: 1
---

# React 手写场景题应对指南

## 来源

[[raw/archive/interview/React 手写场景题应对指南]]

## 核心内容

React 面试手写场景题模板，涵盖防抖搜索、Tabs、Modal、表单校验、无限滚动、自定义 Hook、状态同步、列表选择等高频题型。

## 关键要点

### 面试官考查维度
1. **状态建模**：状态拆分、source of truth、冗余状态
2. **数据流设计**：单向数据流、父子通信
3. **副作用控制**：useEffect 滥用、竞态问题、cleanup
4. **性能意识**：避免重渲染、debounce/throttle
5. **代码结构**：组件抽象、可维护性

### 高频题型模板

**1. 防抖搜索**：useEffect + setTimeout + clearTimeout。竞态处理：useRef 计数器比对 id

**2. Tabs 组件**：受控/非受控模式。controlledKey ?? innerKey + onChange 回调

**3. Modal 弹窗**：ReactDOM.createPortal 到 body。遮罩 onClick={onClose} + 内容 e.stopPropagation()

**4. 表单校验**：form + errors 两个 state。validate 函数分离校验逻辑

**5. 无限滚动**：IntersectionObserver（推荐）或 scroll 监听。loading 状态 + 防重复请求

**6. 自定义 Hook**：useDebounce/useRequest/useScrollPosition。useRef 避免闭包 + effect 管理生命周期

**7. 状态同步**：props→state 用 useEffect 同步，不能只在初始化时取值

**8. 列表全选**：Set 优于数组。isAll = selected.size === list.length，isPartial = size > 0 && !isAll

### 答题模板
1. 明确需求 → 2. 状态拆分 → 3. 数据流设计 → 4. 实现功能 → 5. 处理副作用 → 6. 边界条件 → 7. 性能优化

### 面试话术
- 主动讲状态设计
- 主动提边界条件（空数据/loading/错误/竞态）
- 主动讲优化点（debounce/memo/拆组件）
- 主动抽象 Hook

## 关联

- [[wiki/sources/react-principles-interview]] — React 原理深度总结
- [[wiki/sources/js-handwriting-exercises]] — JS 手写题
- [[wiki/topics/interview-prep]] — 面试准备
