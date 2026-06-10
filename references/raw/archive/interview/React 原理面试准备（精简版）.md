# React 原理面试准备（精简版）√

> slug: drbzwxz69getu51u

### **一、虚拟 DOM（Virtual DOM）相关问题**

**1. 什么是虚拟 DOM？为什么需要它？**

- 虚拟 DOM 是 React 用 JavaScript 对象描述真实 DOM 结构的一种抽象。
- 作用：减少直接操作 DOM 的成本，提升性能。
- 核心优势：

- **批量更新**：多次状态变化合并成一次 DOM 更新。
- **最小化重绘重排**：通过 Diff 算法计算差异。
- **跨平台**：同一套 Virtual DOM 可渲染到 Web、Native（React Native）。

**2. 虚拟 DOM 的结构是什么样的？**  
一个典型虚拟 DOM 节点包含：

```
{
  type: 'div', // 标签类型
    props: { id: 'app', children: [...] },
  key: null,
    ref: null
}
```

**3. 缺点？**

- **内存消耗**：需要维护一份虚拟 DOM 树。
- **轻量场景可能不如直接操作 DOM**。

### **二、React 渲染原理**

React 渲染分为两大阶段：**调和（Reconciliation）** 和 **提交（Commit）**。

#### **1. 初次渲染流程**

1. 执行组件函数 → 返回 JSX → 转换成虚拟 DOM。
2. React 创建 Fiber 树（每个虚拟 DOM 对应一个 Fiber）。
3. 调用 `ReactDOM.render()`，将 Fiber 树挂载到真实 DOM。

#### **2. 更新渲染流程**

1. `setState()` 或 `useState()` 更新 → 触发更新任务。
2. **调和阶段（Reconciliation）**

- 比较新旧 Fiber 树（Diff 算法）。
- 生成 **EffectList**（需要更新的节点）。

3. **提交阶段（Commit）**

- 执行副作用（DOM 更新、生命周期回调）。
- 批量更新 DOM，保证一致性。

#### **3. Fiber 架构的作用**

- 将同步渲染改为 **可中断、分片（Chunk）执行**。
- 实现 **时间切片（Time Slicing）**，避免长任务阻塞主线程。
- 支持 **Concurrent Mode**（并发渲染）。

### **三、Hooks 原理**

Hooks 解决了 **函数组件无状态** 和 **逻辑复用困难** 的问题。

#### **1. useState 原理**

- React 内部维护一个 **Hook 链表**（Fiber 节点上）。
- 每次函数组件执行时，React 按顺序调用 Hooks，找到对应 Hook 对象。
- `useState(initial)` 返回 `[state, dispatch]`。
- `dispatch` 调用时，会生成更新对象，放入更新队列（Update Queue）。
- 下一次渲染时，React 从队列计算最新 state。

#### **2. useEffect 原理**

- 会在 **Commit 阶段** 执行副作用。
- 分两类：

- **Mount 阶段**：执行 effect 回调。
- **Update 阶段**：先执行上一次 cleanup，再执行新的 effect。

- **依赖数组**决定是否跳过执行。

#### **3. 为什么 Hooks 不能放在条件语句中？**

- React 根据 **调用顺序** 匹配 Hooks，如果条件语句改变顺序，会导致状态错乱。

### **四、Diff 算法详细过程**

React Diff 是 O(n) 的启发式算法，主要优化规则：

#### **1. 基本规则**

- **不同类型节点** → 直接销毁并重新创建。
- **同类型节点** → 复用节点，更新 props 和子节点。
- **key 的作用** → 标识节点，优化列表更新。

#### **2. 子节点 Diff**

1. 遍历新旧子节点：

- **相同 key + 相同 type** → 复用。
- **key 不同** → 删除旧节点，新增新节点。

2. 对比顺序：

- 如果节点移动，React 只会做最少的插入操作，而不是精确移动位置。

3. 生成 **EffectList**，提交阶段执行 DOM 操作。

#### **3. 更新优化**

- **批量更新**：React 18 之后默认开启 **自动批处理（Automatic Batching）**。
- **异步可中断更新**：Fiber 支持任务优先级调度。

### **五、别的高频原理问题（建议你展开）**

1. **React 为什么引入 Fiber？**

- 解决同步渲染长任务阻塞，支持可中断、优先级调度。

2. **React 为什么使用虚拟 DOM，而不是直接操作真实 DOM？**

- 避免频繁 DOM 重绘，提高性能，可跨平台。

3. **Diff 算法复杂度为什么是 O(n)？**

- 通过 key 优化，只比较同层节点，避免全树对比。

4. **Hooks 为什么不能写在条件语句里？**

- Hooks 依赖固定调用顺序。

5. **setState 是同步还是异步？**

- React 18 默认异步（批处理），但在事件循环之外可能是同步。