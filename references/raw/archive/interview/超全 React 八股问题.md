# 超全 React 八股问题

> slug: hxgmdyhdpvfyvlcx

## 一、Hooks 原理 & 使用

1. Hooks 的整体执行入口是什么？renderWithHooks 做了什么？
2. Hooks 在 Fiber 上是如何存储的？数据结构是什么？
3. 为什么 Hooks 必须按固定顺序调用？
4. 为什么 Hooks 不能写在条件语句中？
5. Hooks 链表是在什么时候构建的？
6. Hooks 的数据最终存在哪里？
7. currentHook 和 workInProgressHook 分别是什么？
8. mount 和 update 阶段 Hooks 的执行流程有什么不同？
9. useState 的实现原理是什么？
10. useState 的更新队列是如何设计的？
11. setState 做了什么？dispatch 的本质是什么？
12. useEffect 的实现原理是什么？
13. useEffect 是什么时候执行的？
14. useEffect 的依赖数组是如何比较的？
15. useEffect 的清理函数什么时候执行？
16. useEffect 和 useLayoutEffect 的区别是什么？
17. useEffect 中调用 setState 会有什么问题？
18. 什么是闭包陷阱？如何解决？
19. useRef 的原理是什么？
20. useRef 为什么修改不会触发重新渲染？
21. useMemo 的实现原理是什么？
22. useCallback 和 useMemo 的关系是什么？
23. 如何用 useMemo 模拟 useCallback？
24. useReducer 的使用场景是什么？
25. useImperativeHandle 的作用是什么？
26. 自定义 Hook 的本质是什么？
27. 你写过什么样的自定义 Hook？
28. Hooks 相比类组件的优势是什么？
29. React 何时清除 effect？

## 二、Fiber 架构原理

1. 为什么 React 16 要引入 Fiber？
2. Fiber 架构解决了什么问题？
3. Fiber 节点的数据结构是什么？
4. current Fiber Tree 和 workInProgress Fiber Tree 的区别是什么？
5. 双缓存（双 Fiber 树）机制是如何工作的？
6. alternate 指针的作用是什么？
7. FiberRootNode 的作用是什么？
8. React 的 render 和 commit 两个阶段分别做什么？
9. beginWork 做什么？
10. completeWork 做什么？
11. effectList 是什么？如何构建？
12. commit 阶段分为哪几个子阶段？
13. before mutation、mutation、layout 阶段分别做什么？
14. render 阶段为什么可中断？
15. commit 阶段为什么不可中断？
16. performSyncWorkOnRoot 和 performConcurrentWorkOnRoot 的区别？
17. flags（effectTag）的作用是什么？
18. Scheduler 在 Fiber 架构中负责什么？
19. Reconciler 在做什么？
20. Renderer 在做什么？
21. 时间切片（Time Slice）是如何实现的？
22. shouldYield 的作用是什么？
23. 优先级调度是如何实现的？
24. Lanes 模型是什么？

## 三、Reconciliation & Diff

1. 什么是 Reconciliation？
2. Diff 算法的核心策略有哪些？
3. 为什么 Diff 只进行同层比较？
4. 不同 type 的节点会如何处理？
5. key 在 Diff 中起什么作用？
6. 不设置 key 会有什么问题？
7. 为什么不能使用 index 作为 key？
8. 列表更新时 React 如何判断移动、新增、删除？
9. VM（虚拟节点）的比较维度有哪些？
10. VDOM 和 Fiber 的区别是什么？
11. VDOM 转 Fiber 的流程是什么？

## 四、VDOM 原理

1. 什么是 Virtual DOM？
2. 为什么需要 VDOM？
3. VDOM 的优势是什么？
4. React 更新流程的整体步骤是什么？
5. React 为什么不做细粒度更新？
6. React 如何实现多平台渲染？

## 五、React 版本差异

1. React 15、16、17、18 架构演进有什么变化？
2. React 18 的自动批处理机制是什么？
3. startTransition 和 useTransition 是什么？
4. React 18 为什么必须使用 createRoot？
5. React 17 事件系统做了什么调整？
6. React 18 为什么不再支持 IE？
7. StrictMode 的作用是什么？
8. Concurrent Mode 是什么？

## 六、React 事件机制

1. 什么是 React 事件委托？
2. React 合成事件是什么？
3. React 16 和 17 事件机制的区别？
4. React 事件系统如何配合批量更新？
5. 原生事件和 React 事件的区别？

## 七、setState 机制

1. setState 是同步还是异步？
2. 为什么 setState 在不同场景下表现不同？
3. React 18 中 setState 有什么变化？
4. setState 触发更新的流程是什么？

## 八、高阶组件 HOC

1. 什么是高阶组件（HOC）？
2. HOC 和普通组件的区别？
3. HOC 的实现原理是什么？
4. HOC 的常见使用场景？
5. HOC 和 Render Props 的区别？
6. HOC 和 Hooks 的关系？
7. HOC 的缺点有哪些？
8. 如何解决 HOC 的 ref 丢失问题？
9. 如何解决 HOC 静态方法丢失问题？

## 九、Redux 原理

1. Redux 的三大原则是什么？
2. Redux 的数据流是怎样的？
3. Reducer 的作用是什么？
4. Store 的作用是什么？
5. Action 的作用是什么？
6. Redux 的核心 API 有哪些？
7. Redux Toolkit 解决了什么问题？
8. createSlice 做了什么？
9. createAsyncThunk 是干什么的？
10. 如何实现范式化 state？

## 十、生命周期 & 组件模式

1. React 组件生命周期分为哪几个阶段？
2. 类组件的生命周期方法有哪些？
3. Hooks 如何替代生命周期？
4. 受控组件和非受控组件的区别？
5. React 中如何获取表单数据？
6. 什么是 getSnapshotBeforeUpdate？

## 十一、React 思想 & 综合认知题

1. 说说你对 React 的理解。
2. React 的核心特点是什么？
3. React 为什么使用 JSX？
4. React 和 Vue 更新机制的核心差异？
5. React 为什么要从递归架构演进到 Fiber？
6. React 为什么引入优先级调度？
7. React 为什么可以支持多端渲染？
8. React 的整体更新流程是什么？