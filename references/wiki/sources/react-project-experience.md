---
type: source
title: React 项目经验与实战总结
date: 2026-05-02
tags: [interview, React, project, low-code, state-management, KeepAlive]
source_count: 2
---

# React 项目经验与实战总结

## 来源

- [[raw/archive/interview/react-CRUD 自选点]]
- [[raw/archive/interview/react项目介绍]]

## 核心内容

React 项目实战经验，包含 CRUD 项目技术选型亮点、低代码项目设计、状态管理方案对比、KeepAlive 实现、自定义 Hook 实战。

## 关键要点

### CRUD 项目技术亮点
- Vite + React + Tailwind 搭建
- Redux Toolkit 状态管理 → 迁移 Zustand（更简洁）
- JWT + Cookie 用户验证
- Axios 二次封装 + 请求拦截器
- 路由权限拦截 + 路由懒加载
- 图片懒加载
- pnpm/nx monorepo 管理

### 低代码项目架构
- **三区域**：左侧组件区、中间设计区、右侧编辑区
- **JSON 定义**：画布（id/name/componentData）+ 组件属性
- **拖拽实现**：react-dnd / HTML5 Drag API（dragstart/dragover/drop/dragend）
- **撤销重做**：history 数组 + 索引。操作对象描述（componentId/type/data），而非快照
- **快捷键**：HotKeys 库，拷贝/粘贴/删除图层、元素移动
- **图层层级**：z-index = 数组索引，上移/下移/置顶/置底 = 数组元素交换
- **吸附**：距离阈值判断，自动对齐坐标

### 状态管理方案对比
- **原生 Hook**：useState 层层传递，适合简单场景
- **自定义 useStore**：createStore + getState/setState/subscribe + useSyncExternalStore
- **Redux + Toolkit**：单一数据源、createSlice、configureStore
- **Zustand**：基于 useSyncExternalStore，支持并发渲染安全（避免 tearing）

### KeepAlive 实现
- **核心思想**：display:none 隐藏而非卸载，在 KeepaliveScope 渲染真实组件
- **三个 API**：KeepaliveItem（缓存容器）、KeepaliveScope（全局管理 Context）、useCacheDestroy（清除缓存）
- **状态机**：created → active → actived → unActive → unActived → destroy
- **DOM 回传**：ScopeItem 渲染组件，回传 DOM 给 KeepaliveItem

### 自定义 Hook 实战
- **useScrollPosition**：throttle + scroll 监听
- **useInterval**：useRef 存函数引用避免闭包 + useEffect 管理定时器
- **useStore**：getState/setState/subscribe + useSyncExternalStore
- **闭包陷阱解决**：useRef 存最新值或 useState 函数式更新

### 面试项目问答要点
- **项目难点**：问题→解决→成长 三段式
- **问面试官**：部门产品业务/团队规模/技术栈
- **Rollup vs Webpack**：开发应用用 Webpack，开发库用 Rollup（小而美、tree shaking、产物扁平）
- **styled-components**：零配置、自动类名、支持 SSR、动态样式

## 关联

- [[wiki/sources/react-principles-interview]] — React 原理
- [[wiki/sources/react-handwriting-scenarios]] — React 手写场景题
- [[wiki/topics/interview-prep]] — 面试准备
