---
type: source
title: React 原理与面试题深度总结
date: 2026-05-02
tags: [interview, React, Fiber, Hooks, Diff, Redux, HOC, VDOM]
source_count: 2
---

# React 原理与面试题深度总结

## 来源

- [[raw/archive/interview/React 原理面试准备（精简版）]]
- [[raw/archive/interview/React原理+面试题（自用版）]]

## 核心内容

React 核心原理深度解析，涵盖 Hooks 实现、Fiber 架构、Diff 算法、事件机制、Redux、HOC 等高频面试题。

## 关键要点

### Hooks 原理
- **renderWithHooks**：函数组件入口，根据 current===null 判断 mount/update，使用不同 Dispatcher
- **存储结构**：单向链表挂在 FiberNode.memoizedState 上，每个 hook 有 memoizedState/queue/next
- **更新队列**：useState 的 queue.pending 是循环链表，多次 setState 追加 update
- **effectList**：useEffect/useLayoutEffect 生成 effect 对象，通过 lastEffect 形成循环链表
- **不能条件调用**：匹配依赖调用顺序，条件改变导致链表错位

### Hooks 详解
- **useState**：mount 创建 hook + 初始化 state + 创建 update queue；dispatch 往 queue 推 update 触发调度
- **useEffect**：render 阶段收集 + commit 阶段异步执行。先 destroy 再 create，依赖数组决定是否跳过
- **useLayoutEffect**：DOM 更新后同步执行，阻塞 UI
- **useRef**：返回可变 ref 对象，修改不触发重渲染
- **useMemo/useCallback**：缓存计算结果/函数引用，deps 变化才重算
- **闭包陷阱**：useEffect 中 setState 用函数式更新避免过期闭包

### Fiber 架构
- **两棵树**：current Fiber Tree（真实 UI）vs workInProgress Fiber Tree（构建中）
- **双缓存**：alternate 指针连接两棵树，FiberRootNode 管理切换
- **数据结构**：child/sibling/return 链表化树，支持可中断遍历
- **两阶段**：render 阶段（可中断，beginWork + completeWork）→ commit 阶段（不可中断，before mutation → mutation → layout）
- **时间切片**：shouldYield 判断剩余时间，MessageChannel 调度
- **Lanes 模型**：React 17+ 优先级算法

### Diff 算法
- **O(n) 启发式**：只同层比较、不同 type 直接重建、同 type 复用
- **key 的作用**：标识节点身份，判断移动/新增/删除
- **不能用 index**：插入删除时 index 变化导致复用错误、状态错乱

### 事件机制
- **事件委托**：根容器统一监听（React 17+ 从 document 改为 root），通过 fiber 树派发
- **合成事件**：SyntheticEvent 保证跨浏览器一致性，事件处理完回收
- **React 17 变更**：事件委托目标改为应用根节点，避免多应用冲突

### Redux
- **三大原则**：单一数据源、State 只读、纯函数修改
- **数据流**：View → dispatch Action → Reducer 返回新 State → 更新 View
- **Redux Toolkit**：createSlice + configureStore + createAsyncThunk，简化配置
- **范式化 state**：normalize 复杂嵌套数据

### HOC
- **定义**：接收组件返回增强组件的函数，本质是组合模式
- **问题**：静态方法丢失（hoist-non-react-statics）、ref 丢失（forwardRef）、Wrapper Hell
- **Hooks 替代**：自定义 Hook 可复用逻辑，减少 HOC 使用

### React 版本差异
- **React 15**：递归 Reconciler + Renderer，不可中断
- **React 16**：引入 Fiber + Scheduler，可中断异步渲染
- **React 17**：Lanes 优先级算法，事件委托改 root
- **React 18**：自动批处理、startTransition/useTransition、createRoot、不再支持 IE

### VDOM
- **本质**：对 UI 的描述，JS 对象描述真实 DOM
- **优势**：体积小、多平台渲染抽象、描述能力强
- **不做细粒度更新**：React 从根节点遍历整个应用，提供 SCU/memo 减少遍历

## 关联

- [[wiki/sources/react-interview-qa-complete]] — React 八股问题清单
- [[wiki/sources/react-handwriting-scenarios]] — React 手写场景题
- [[wiki/sources/react-project-experience]] — React 项目经验
- [[wiki/topics/react-rendering]] — React 渲染机制专题
- [[wiki/topics/interview-prep]] — 面试准备
