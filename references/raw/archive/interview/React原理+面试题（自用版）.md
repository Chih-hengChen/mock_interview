# React原理+面试题（自用版√

> slug: ka5l2qpr2vzcgswy

[React 前端校招面试题整理](https://www.yuque.com/guluguluwater-qkq0t/aec0xt/fzecs9huc5qr4qeu "React 前端校招面试题整理")，更简单版本的看这边

然后那个超全的 tab 是新版，等我慢慢更新，目前出了大纲

## Hooks 原理（核心主线）

### 1. Hooks 的整体执行入口：renderWithHooks

函数组件在 render 阶段并不是直接执行组件函数，而是统一走：

```
renderWithHooks(current, workInProgress, Component, props)
```

**核心职责：**

- 根据 current === null 判断是 首次渲染（mount） 还是 更新（update）
- 为当前 Fiber 准备不同的 Hooks Dispatcher

- mount 阶段：HooksDispatcherOnMount
- update 阶段：HooksDispatcherOnUpdate

- 重置 hooks 指针，保证 hooks 按声明顺序依次执行

### 2. Hooks 的存储结构：单向链表 + 循环链表

#### （1）Hooks 本体：单向链表

- **每个函数组件的 hooks 都挂在 FiberNode.memoizedState 上**
- memoizedState 指向第一个 hook
- 每个 hook 结构类似：

```
hook = {
  memoizedState,
  baseState,
  queue,
  next
}
```

- hooks 通过 next 串成 单向链表
- 最后一个 hook 的 next === null

这是为什么 **Hooks 必须按固定顺序调用** 的根本原因。

#### （2）State Hook 的更新队列：循环链表

以 usestate 为例：

- 每个 state hook 都有一个 queue
- queue.pending 指向一个 环形链表
- 每个 update：

```
update = {
  action,
  next
}
```

- 多次 setState 会不断往这个环上追加 update
- render 阶段会 **从 baseState 出发，按顺序执行 update**

#### （3）Effect：单独的 effectList 循环链表

- useEffect / useLayoutEffect 不在 hook 链表里执行副作用
- 它们会生成 effect 对象
- 通过 fiber.updateQueue.lastEffect 形成 effectList 循环链表
- commit 阶段统一遍历执行

### 3. Hooks 的数据到底存在哪？

**结论一句话：**

hooks 的所有状态数据，最终都存储在 FiberNode.memoizedState 这条 hooks 链表上。

具体映射关系：

|  |  |
| --- | --- |
| Hook | 数据存储位置 |
| useState | hook.memoizedState |
| useReducer | hook.memoizedState |
| useRef | hook.memoizedState（ref 对象本身） |
| useMemo | memoizedState = { value, deps } |
| useCallback | memoizedState = { callback, deps } |

### 4. Hooks 链表是何时构建的？

**在第一次调用 useXxx API 时构建。 核心方法：**

#### mount 阶段流程：

1. 每次调用 usexxx
2. 内部都会调用 **mountWorkInProgressHook**
3. 创建一个新的 hook 对象
4. 如果是第一个 hook：

- 挂到 fiber.memoizedState

5. 否则：

- 接到上一个 hook 的 next

```
fiber.memoizedState -> hook1 -> hook2 -> hook3 -> null
```

update 阶段：

- 使用 updateWorkInProgressHook
- 从 current.memoizedState 中 **按顺序复用 hook**
- 同时构建新的 WIP hooks 链表

### 5. 为什么 Hooks 不能写在条件语句中？

**这是一个非常高频问题，**

简单来说：Hooks 的匹配完全依赖“调用顺序”，而不是名字或 key。

#### 本质原因：

- current Fiber 上：

- memoizedState 保存的是**上一次 render 的 hooks 链表**

- 本次 render：

- 通过指针顺序读取 hooks

- 一旦条件改变：

- hooks 数量或顺序发生变化
- **current 和 workInProgress 的 hooks 无法一一对应**
- 读取到错误的 state，直接触发异常

这是一个 **链表错位问题**，不是语法限制。

## Fiber 工作原理（和 Hooks 如何配合）

### 1. Fiber 的两棵树

React 同时维护：

|  |  |
| --- | --- |
| 树 | 含义 |
| current Fiber Tree | 当前已提交、对应真实 UI |
| workInProgress Fiber Tree | 本次 render 构建中的新树 |

FiberRootNode 负责管理：

- current / wip 切换
- 调度优先级
- 过期时间
- 任务队列

### 2. mount 流程（首次渲染）

1. 创建 FiberRootNode
2. 从 HostRootFiber 开始
3. **DFS 方式生成 FiberNode**
4. 在 render 阶段：

- 构建 wip fiber tree
- 标记 flags（Placement / Update / Deletion）

5. render 完成后：

- 进入 commit 阶段
- renderer 根据 flags 操作真实 DOM

6. 切换：

- root.current = finishedWork

### 3. update 流程

- 更新时会：

- 尝试 **复用 current fiber**
- 对比 props / state
- 生成新的 wip fiber

- hooks：

- 从 current.memoizedState 读取
- 生成新的 hooks 链表

## VDOM → Fiber（Reconcile & Diff）

### 1. 为什么 VDOM 转 Fiber？

VDOM：

- 只有 children
- 不利于中断、恢复、增量更新

Fiber：

- child：第一个子节点
- sibling：兄弟节点
- return：父节点

形成 **链表化的树结构**，便于：

- 可中断渲染
- 时间切片
- 优先级调度

### 2. Reconcile = Diff 的执行阶段

**Diff 发生在 reconcile 阶段**

核心策略（面试必背）：

1. **只做同层比较**
2. 不同 type → 直接卸载重建
3. 同 type → 复用 Fiber，继续对比 children
4. 列表节点通过 key 判断：

- 移动
- 新增
- 删除

VM（虚拟节点）比较维度：

```
type, key, props, ref, children
```

## useState / useEffect 的实现原理（简述版）

### useState

- mount：

- 创建 hook
- 初始化 state
- 创建 update queue

- setState：

- 向 queue.pending 推入 update
- 触发调度

- render：

- 执行 update 链表
- 计算新 state
- 更新 hook.memoizedState

### useEffect

- render 阶段：

- 比较 deps
- 标记 effect flag

- commit 阶段：

- 执行 destroy
- 再执行 create

- effect 统一存在 effectList 中，而不是立即执行

## 说说你写过的自定义 Hook

### 示例：定时器 Hook

```
function useInterval(fn, delay) {
  const savedFn = useRef(fn)

  useEffect(() => {
    savedFn.current = fn
  }, [fn])

  useEffect(() => {
    if (delay == null) return
    const id = setInterval(() => {
      savedFn.current()
    }, delay)
    return () => clearInterval(id)
  }, [delay])
}
```

**可讲点：**

- useRef 避免闭包问题
- effect 负责生命周期管理
- hooks 组合能力

### **useEffect 里面 setState 会有什么问题？**

useEffect 中调用 setState 主要可能出现以下问题：

#### **(1) 无限循环渲染**

- **原因**：useEffect 的回调会在每次渲染后执行，如果 setState 修改了依赖项，useEffect 又依赖这个值，就会导致不断重新渲染。
- **示例**：

```
const [count, setCount] = useState(0);

useEffect(() => {
  setCount(count + 1);  // 每次渲染都会更新 count
}, [count]); // 依赖 count
```

**结果**：死循环，React 会报 Maximum update depth exceeded。

- **解决方法**：

- 如果只需要执行一次，依赖数组设为空 `[]`。
- 如果需要根据旧值更新，用 **函数式更新** 避免依赖：

```
setCount(prev => prev + 1);
```

- 或在条件满足时再更新，避免每次执行。

#### **(2) 依赖项不正确导致逻辑错误**

- 如果 `useEffect` 中 `setState` 使用了闭包变量，而你忘记加到依赖数组，就可能用旧值。
- **示例**：

```
useEffect(() => {
  setTimeout(() => {
    setCount(count + 1);  // count 是旧值
  }, 1000);
}, []); // 没有依赖 count
```

**结果**：只加一次，而不是递增。

- **解决方法**：

- 加上 `count` 作为依赖，或使用函数式更新：

```
setCount(prev => prev + 1);
```

#### **(3) 触发额外的渲染**

- 在 `useEffect` 里 `setState` 会 **多一次额外渲染**，因为初始渲染 -> 执行 effect -> 更新 state -> 再渲染。
- React 官方建议，如果能在渲染时计算，不要放在 `useEffect` 里做 `setState`。

### **React 的事件委托是什么？**

React 的 **事件委托**指的是：React 不会把事件监听器直接绑定在每个真实 DOM 节点上，而是通过在 **根容器节点**（React 17+）统一注册事件监听器，利用 **事件冒泡机制**，在事件触发时收集并分发到对应组件的回调。这一机制结合 **React 合成事件系统（SyntheticEvent）** 实现，保证跨浏览器一致性，并减少内存占用。

#### 工作原理

1. 当 JSX 中写 `onClick`，React 会把回调存在虚拟 DOM 对应的 fiber 上。
2. React 在根容器上注册一个原生事件（如 `click`）。
3. 真实 DOM 触发事件后，事件冒泡到根容器，React 捕获。
4. React 根据 fiber 树找到对应组件，调用绑定的回调，并传入 **合成事件对象**。
5. 事件处理完成后，React 回收合成事件对象。

#### 和原生事件委托的区别

- 原生：开发者手动在父元素绑定监听器，通过 `event.target` 判断子元素。
- React：框架自动在根节点绑定监听器，根据虚拟 DOM 派发事件，开发者无需处理 DOM 细节。

#### 优点

- **减少内存消耗**（少量监听器管理大量元素）。
- **跨浏览器兼容**（统一事件对象）。
- **配合批量更新**（Fiber 调度）。

React 内部采用事件委托机制，不会将事件处理函数直接绑定到每个 DOM 节点，而是在应用的根容器上注册统一的事件监听器。它利用事件冒泡机制，在事件触发后捕获冒泡到根节点的事件，再根据虚拟 DOM 树找到对应的组件回调，并通过合成事件系统（SyntheticEvent）执行。这种设计有三个主要优点：第一，减少 DOM 上的监听器数量，降低内存消耗；第二，保证跨浏览器一致性；第三，配合 Fiber 架构实现批量更新，提升性能。从 React 17 开始，事件委托目标由 document 调整为应用根节点，避免多个 React 应用冲突。

#### hooks

![](https://cdn.nlark.com/yuque/0/2023/webp/27092124/1684641349462-754c9fac-ca2c-4795-9878-d57083c93378.webp)

### **React Fiber 实现原理**

**1. 为什么需要 Fiber？**  
在 React 16 之前，渲染是同步的、不可中断的。当组件树很大时，长时间阻塞主线程会导致页面掉帧甚至卡顿。Fiber 的目标是实现 **可中断的异步渲染（增量渲染）**，提升流畅度。

**2. Fiber 的核心思想**

- **任务切片（Time Slicing）**：将渲染任务拆分为多个小任务，每个任务对应一个 Fiber 节点（React Element 的虚拟节点）。
- **可中断、可恢复**：渲染过程中可以暂停，把控制权交回浏览器，空闲时再恢复。
- **状态复用**：恢复时可以使用之前的中间结果，而不是重新开始。
- **优先级调度**：不同任务分配不同优先级，比如用户输入的更新高于低优先级的渲染。

**3. Fiber 数据结构**  
Fiber 不是树，而是一个 **链表结构**，每个 Fiber 节点包含指针：

- `child` → 第一个子节点
- `sibling` → 下一个兄弟节点
- `return` → 父节点  
  这样，React 不再用递归遍历 VDOM 树，而是可以用循环遍历 Fiber 链表，实现可中断。

**4. 调度机制**

- React 使用 **Scheduler**（自实现的 polyfill，早期基于 `requestIdleCallback`，现在基于 `MessageChannel` + 优先级）来分配空闲时间执行任务。
- 渲染分两阶段：

- **Render Phase（可中断）**：构建 Fiber 树、调和（Reconciliation），决定哪些节点需要更新。
- **Commit Phase（不可中断）**：将最终变化提交到真实 DOM。

**5. 工作流程概述**

1. **生成 Fiber 树**：将虚拟 DOM 转换为 Fiber 链表。
2. **调度 Render Phase**：遍历 Fiber 节点，执行更新逻辑，可在空闲时切片执行。
3. **完成后 Commit**：一次性更新 DOM，触发副作用。

### react组件不给key会出现什么问题

React 组件不提供 `key` 时，问题主要体现在 **列表渲染和 Diff 算法** 上

#### 1. 什么是 key 的作用？

`key` 是 React 用于在 **调和（Reconciliation）** 阶段标识元素身份的属性，它帮助 React **最小化 DOM 操作**。

- **有 key**：React 根据 `key` 匹配新旧虚拟 DOM 节点，决定是复用、插入还是删除。
- **没 key**：React 默认使用 **索引（index）作为 key**，导致更新不精准。

#### 2. 如果不给 key，会发生什么？

##### (1) 列表项复用错误

- React 用索引作为默认 key，导致 **节点错位复用**。
- **示例**：

```
const [items, setItems] = useState(['A', 'B', 'C']);
// 删除第一个元素
setItems(['B', 'C']);
```

- 没有 key 时：

- React 会复用原来的第一个 `<li>`，只是改内容为 `'B'`。
- 结果：DOM 节点复用，但内部状态（如 input 值、焦点）错乱。

##### (2) 组件状态丢失或错乱

- 如果列表项有 **内部状态**（如 input 值、动画、ref），没有唯一 key 时会错配。
- **例子**：

```
{list.map((item, index) => (
  <input defaultValue={item} />
))}
```

删除第一个后，第二个 input 会继承第一个的 DOM 节点，导致值不对应。

##### (3) 性能下降

- 没有 key，React 只能 **按顺序逐项比对**，不能跳过相同节点，造成不必要的重新渲染。

#### 3. 为什么不能用 index 当 key？

- 插入、删除、排序时，index 会变化，导致复用错误。
- 可以在 **静态列表** 或 **不会插入删除的场景** 临时用 index，但推荐使用 **稳定、唯一的 key**（如 id）。

#### 4. 正确写法

```
{list.map(item => (
  <li key={item.id}>{item.text}</li>
))}
```

#### redux源码

- 暴露了几个核心API

```
import createStore from './createStore';
import combineReducers from './utils/combineReducers';
import bindActionCreators from './utils/bindActionCreators';
import applyMiddleware from './utils/applyMiddleware';
import compose from './utils/compose';

export {
  createStore,
  combineReducers,
  bindActionCreators,
  applyMiddleware,
  compose
};
```

### useState 和 useEffect 的实现原理

#### 1. useState 实现原理

#### (1) 核心思想

- `useState` 本质上是通过 **Hook 链表 + Fiber 节点** 实现的。
- 每个函数组件在 Fiber 节点中维护一个 **Hooks 链表**，每次渲染按调用顺序创建或复用对应的 Hook 对象。

#### (2) 数据结构

一个 Hook 对象通常包含：

```
{
  memoizedState,   // 当前 state 值
    baseState,       // 初始 state
    queue,           // 更新队列（链表结构）
    next,            // 指向下一个 Hook
    }
```

#### (3) 更新流程

1. 初次渲染：

- React 调用 `mountState`，创建 Hook 对象，将初始值放到 `memoizedState`。
- 返回 `[state, dispatch]`。

2. 更新时：

- React 调用 `updateState`，复用 Hook 对象。
- 处理 `queue` 中的更新（链表），计算最新 `state`。

3. `dispatch` 本质是 `dispatchAction`，作用：

- 往 `queue` 插入新的更新对象 `{ action, next }`。
- 触发调度 `scheduleUpdateOnFiber`，重新渲染组件。

4. 渲染时按顺序遍历 Hook 链表，保证 `state` 与函数组件调用顺序一致。

**一句话总结**：  
 useState 通过在 Fiber 上维护一个 Hooks 链表，每个 Hook 记录状态和更新队列，`dispatch` 往队列追加更新并触发调度，下一次渲染时遍历队列计算新状态。

#### 2. useEffect 实现原理

#### (1) 核心思想

- `useEffect` 是 **副作用 Hook**，不会在渲染时立即执行，而是在 **Commit 阶段执行**。
- React 内部用 **effect 链表** 管理所有副作用。

#### (2) 数据结构

每个 `useEffect` 对应一个 Hook 对象，包含：

```
{
  memoizedState: {
    create,      // effect 回调
      destroy,     // 清理函数
      deps,        // 依赖数组
      tag,         // Effect 类型（Layout / Passive）
      next,        // 下一个 effect
      }
}
```

#### (3) 执行流程

1. **Render Phase**：

- 调用 `useEffect` 时，React 把 `{create, deps}` 存在 Hook 对象。
- 对比 `deps` 与上一次的依赖，如果变了，标记这个 effect 为“需要执行”。

2. **Commit Phase**：

- React 遍历 Fiber 上的 `effect list`。
- 对于变更的 effect：

- 如果上次有 `destroy`，先执行清理。
- 然后执行 `create`，并保存返回值作为 `destroy`。

3. **异步执行**：

- `useEffect` 的 effect 会被推到 **一个异步队列**，通过调度器在浏览器空闲时执行，避免阻塞 UI。
- `useLayoutEffect` 则同步执行，在 DOM 更新后立即运行。

**一句话总结**：  
 useEffect 在 Render 阶段收集副作用信息，并在 Commit 阶段通过 effect 链表异步执行，依赖数组用于决定是否跳过执行。

### **核心区别**

|             |                        |
| ----------- | ---------------------- |
| Hook        | 执行时机                   |
| `useState`  | **Render 阶段**，返回 state |
| `useEffect` | **Commit 阶段**，异步执行副作用  |

## **什么是高阶组件（HOC**

**题目**：React 中什么是高阶组件？和普通组件有什么区别？

**要点回答**：

- **定义**：HOC 是一个函数，接收一个组件作为参数，返回一个新的组件，本质是**组件的复用逻辑模式**，不是 React API。
- **作用**：抽离通用逻辑（权限控制、日志埋点、数据注入等），避免重复代码。
- **区别**：普通组件返回 JSX，HOC 返回的是一个**增强版的组件**。

**代码示例**：

```
function withLogger(WrappedComponent) {
  return function EnhancedComponent(props) {
    console.log('Props:', props);
    return <WrappedComponent {...props} />;
  };
}
```

**2. HOC 的常见应用场景？**

**要点**：

- 权限控制（如 `withAuth`）。
- 注入额外 props（如主题、数据）。
- 组件性能优化（如 `withMemo`）。
- 生命周期增强（日志、埋点）。
- 逻辑复用（老代码未迁移 Hooks 时常用）。

**3. HOC 和 Render Props 的区别？**

**要点**：

- HOC：通过**包裹组件**复用逻辑，适用于类组件时代。
- Render Props：通过**函数作为子组件**实现复用，灵活但会导致 JSX 嵌套。
- 现在推荐用 Hooks 替代 HOC，大多数逻辑可以通过自定义 Hook 解决。

**4. HOC 的实现原理？**

**要点**：

- **本质**：函数返回函数，利用**组合**（Composition）。
- **核心点**：`return class extends React.Component { render() { return <WrappedComponent {...this.props}/> } }`。
- **注意**：必须透传 props，保证 WrappedComponent 接收到外部传入的 props。

**5. HOC 有哪些问题和注意点？**

- **问题 1：静态方法丢失**

- 解决：`hoist-non-react-statics` 库拷贝静态方法。

- **问题 2：ref 丢失**

- 解决：`React.forwardRef`。

- **问题 3：性能问题**

- 多层 HOC 嵌套导致调试困难，性能下降。

- **问题 4：Wrapper Hell**

- 多个 HOC 叠加可读性差。

**6. HOC 和 Hooks 的关系？**

**要点**：

- Hooks 出现后，HOC 使用场景减少，因为逻辑复用可以用自定义 Hook 完成。
- 但在一些旧项目或需要**包装类组件**时，HOC 仍有用。

**7. 代码题（其实不会考）**

**题目**：实现一个 HOC，给组件添加加载状态。

```
function withLoading(WrappedComponent) {
  return function EnhancedComponent({ loading, ...props }) {
    if (loading) return <div>Loading...</div>;
    return <WrappedComponent {...props} />;
  };
}
```

面试延伸：

**问题**：

- 为什么 React 官方不推荐 HOC？
- 如何在 Hooks 出现后重构 HOC？
- 你遇到过 HOC 的性能问题吗？怎么优化？

#### fiber 工作原理

分为首次渲染（mount）和更新（update）

应用的首次渲染会创建 FiberRoorNode, 从hostrootfiber开始按DFS生成FiberNode，遍历过程中打上flags便于在renderer使用

FiberRoorNode 负责管理该应用的全局事宜，比如：

- Current Fiber Tree （真实UI对应的fiber tree）与 Wip Fiber Tree （正在内存中构建的）之间的切换：
- 应用中任务的过期时问：
- 应用的任务调度信息。

mount流程会基于每个react元素dfs的顺序生成wip fiber tree 生成这个的时候会复用current fiber tree 的同级节点

wft生成完毕后 fiberRootNode 会被传递给renderer 根据标记的副作用有关flags 执行对应操作

#### 你写过什么样的自定义hook

写个定时器hook

#### useState 和 useEffect 的实现原理

![](https://cdn.nlark.com/yuque/0/2023/webp/27092124/1677573672938-c2a0002d-8d9d-48c2-9797-68e614911384.webp)

![](https://cdn.nlark.com/yuque/0/2023/webp/27092124/1677573683239-43fc915c-8778-4d24-8612-c8e4cd6f67ec.webp)

vdom 只有 children 属性来链接父子节点，但是转为 fiber 结构之后就有了 child、sibling、return 属性来关联父子、兄弟节点。

vdom 转 fiber 的流程叫做 reconcile，我们常说的 diff 算法就是在 reconcile 这个过程中。

hooks 的数据保存在哪里呢？比如 useState 的 state，useRef 的 ref 等。

很容易想到是在 fiber 节点上。

hook 的 api 就是在 fiber 的 memoizedState 链表上存取数据的。

那是什么时候构造这个链表的呢？------ 在第一次调用 useXxx api 的时候。

#### Diff 算法

react在内存中维护一个虚拟dom树，当state或者props发生改变的时候，就会自动更新虚拟dom树，diff算法就是一种比较新旧dom树的一个算法，找出其中最小有变化的地方，将这部分加入队列当中，最终会批量更新到实际的dom上。

他其实就是一种树形结构的最小编辑距离问题，他的一个策略就是只进行同层级的一个比较，如果是跨层级的一个操作就会被视为删除或者新增操作。如果元素的类型不同，就认为是创建了新的元素而不会去递归的比较他们的孩子，如果像是列表元素等相似的一个内容，就会通过传入的key去唯一确定是移动操作还是创建、删除操作。

如果是同一类型的组件，那么会继续对比 VM 数

vm：type,props,key,ref,children

#### React 实现原理

步骤概括：

1、触发事件，改变自变量，开启更新流程

2、执行 VDOM 相关操作 也就是 reconcile

3、根据 reconcile 计算出需要变化的 UI 执行对应的 UI 操作 也就是 commit

React16架构可以分为三层：

- Scheduler（调度器）—— 调度任务的优先级，高优任务优先进入**Reconciler**
- Reconciler（协调器）—— 负责找出变化的组件
- Renderer（渲染器）—— 负责将变化的组件渲染到页面上

setState 重新渲染整个 VDOM 为了拆分计算量 就有了fiber架构

Reconciler工作的阶段被称为render阶段。因为在该阶段会调用组件的render方法。

render 分为beginwork和completework

执行beginWork后会创建子Fiber节点 workInProgress fiber树: 即将调和渲染的 fiber 树。

对当前的workInProgress执行completeWork逻辑

completeWork 主要是用调用appendAllChildren 将DOM树在遍历过程中组建起来（但并未真正挂载），在后续的commit过程中进行真正的渲染挂载

最后 fiberRootNode被传递给commitRoot方法，开启commit阶段工作流程。

Renderer工作的阶段被称为commit阶段。就像你完成一个需求的编码后执行git commit提交代码。commit阶段会把render阶段提交的信息渲染在页面上。

commit 主要就是调用commitRoot

commitRoot 三个阶段：

before mutation（执行DOM操作前） ：整个过程就是遍历effectList并调用commitBeforeMutationEffects函数处理。 调用getSnapshotBeforeUpdate、调度useEffect

mutation （执行DOM操作）：mutation阶段会遍历effectList，依次执行commitMutationEffects。该方法的主要工作为“根据effectTag调用不同的处理函数处理Fiber。

layout 阶段 ：layout阶段会遍历effectList，依次执行commitLayoutEffects。该方法的主要工作为“根据effectTag（在beginwork里的）调用不同的处理函数处理Fiber并更新ref。

layout 阶段在操作 dom 之后，所以这个阶段是能拿到 dom 的，ref 更新是在这个阶段，useLayoutEffect 回调函数的执行也是在这个阶段。

effectList保存了effectTag commit阶段需要找到所有有effectTag的Fiber节点并依次执行effectTag对应操作，每个执行完completeWork且存在effectTag的Fiber节点会被保存在一条被称为effectList的单向链表中。

render与commit阶段统称为work，即React在工作中。相对应的，如果任务正在Scheduler内调度，就不属于work。

React16采用新的Reconciler。

Reconciler内部采用了Fiber的架构。

在React15及以前，Reconciler采用递归的方式创建虚拟DOM，递归过程是不能中断的。如果组件树的层级很深，递归会占用线程很多时间，造成卡顿。

为了解决这个问题，React16将**递归的无法中断的更新**重构为**异步的可中断更新**，由于曾经用于递归的**虚拟DOM**数据结构已经无法满足需要。于是，全新的Fiber架构应运而生。

我们介绍了Scheduler，他包含两个功能：

1. 时间切片

时间切片的本质是模拟实现[requestIdleCallback](https://developer.mozilla.org/zh-CN/docs/Web/API/Window/requestIdleCallback)。

2. 优先级调度

Scheduler对外暴露了一个方法[unstable\_runWithPriority(opens new window)](https://github.com/facebook/react/blob/1fb18e22ae66fdb1dc127347e169e73948778e5a/packages/scheduler/src/Scheduler.js#L217-L237)。

#### redux三大原则

单一数据源

**整个应用的** [state](https://www.redux.org.cn/docs/Glossary.html#state) **被储存在一棵 object tree 中，并且这个 object tree 只存在于唯一一个** [store](https://www.redux.org.cn/docs/Glossary.html#store) **中。**

State 是只读的

**唯一改变 state 的方法就是触发** [action](https://www.redux.org.cn/docs/Glossary.html#action)**，action 是一个用于描述已发生事件的普通对象。**

使用纯函数来执行修改

**为了描述 action 如何改变 state tree ，你需要编写** [reducers](https://www.redux.org.cn/docs/Glossary.html#reducer)**。**

**范式化state：**<https://www.redux.org.cn/docs/recipes/reducers/NormalizingStateShape.html>

#### 说说几个Hook

##### useState

##### useEffect

**React 何时清除 effect？** React 会在组件卸载的时候执行清除操作。正如之前学到的，effect 在每次渲染的时候都会执行。这就是为什么 React *会*在执行当前 effect 之前对上一个 effect 进行清除。

只运行一次传 [ ]

##### useRef useRef 返回一个可变的 ref 对象，其 .current 属性被初始化为传入的参数（initialValue）。返回的 ref 对象在组件的整个生命周期内持续存在。

##### useImperativeHandle

useImperativeHandle 可以让你在使用 ref 时自定义暴露给父组件的实例值。在大多数情况下，应当避免使用 ref 这样的命令式代码。useImperativeHandle 应当与 [forwardRef](https://zh-hans.reactjs.org/docs/react-api.html#reactforwardref) 一起使用：

#### react18和17、16有啥区别

1、批处理

2、Transitions 是 React 中一个用于区分高优更新和非高优更新的新概念。

当用户拉动滚动条时，下方的树的每一个节点都会重新渲染，这会带来明显的卡顿，不仅是下方树的渲染卡顿，上方的滚动条也会无法实时跟着用户的交互移动，这会给用户带来明显的卡顿感。

类似场景下常见的做法应该是 debounce 或 throttle ，React 18 为我们提供了原生的方式来解决这个问题：使用 startTransition 和 useTransition。

- startTransition：用于标记非紧急的更新，用 startTransition包裹起来就是告诉 React，这部分代码渲染的优先级不高，可以优先处理其它更重要的渲染。
- useTransition：除了能提供 startTransition 以外，还能提供一个变量来跟踪当前渲染的执行状态：

在勾选了 Use startTransition 后 ，滑动条的更新渲染不会再被树的渲染阻塞了

3、

- createRoot

- 新的 root API，在 React 就版本中都是通过 ReactDom.render 将应用组件渲染到页面的根元素，在 React 18 中，只有使用 ReactDom.createRoot 才能使用新特性。

react18不再支持ie

##### 架构演进

React 15 时期还没有 concurrent 的概念。它主要分为 Reconciler 和 Renderer 两部分：Reconciler 负责生成虚拟 DOM 并进行 diff，找出变动的虚拟 DOM，然后 Renderer 负责将变化的组件渲染到不同的宿主环境中。

React 16 的架构改动较大，多了一层 Scheduler，并且 Reconciler 的部分基于 Fiber 完成了重构。

React 17 相较先前并没有在架构上有大的改动，它是一个用以稳定 concurrent mode 的过渡版本，另外，它使用 Lanes 重构了优先级算法。

#### 事件循环相关

加入任务队列的新任务需要等待队列中的其他任务都执行完后才能执行 这对于“突发情况下需要优先执行的任务”是不利的 **为了解决时效性问题 在宏任务执行过程中可以产生微任务 保存在该任务执行上下文中的微任务队列当中 在宏任务结束之前会遍历其微任务队列 将该宏任务执行过程中产生的微任务批量执行**

#### VDOM

VDOM是实现根据自变量变化来计算出 UI 变化的一种主流技术

两个步骤：

1、将元素描述的 UI 转化为 VDOM 描述的 UI

React 是把真实的 DOM 树转换为 JS 对象树，也就是 Virtual DOM。

2、对比前后变化的 VDOM 计算出 UI 中发生变化的部分

VDOM 的本质就是对 UI 的描述

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1674909832566-ce5585ca-d58c-4e5f-b35a-6f573dd47a55.png)

##### VDOM 的优点

1、相较于 DOM 的体积优势 DOM 上有大量的冗余属性 而 VDOM 上只有比较 UI 变化所必需的一些属性

2、相较于 AOT 更强大的描述能力 想要增大 AOT 的收益 就需要尽固定描述 UI 的代码写法 便于静态分析 而固定就意味着有限的描述能力

React 每次更新流程都是从应用的根节点开始 遍历整个应用

基于任何自变量的变化都会开启一次遍历应用的更新流程 所以 React 不需要细粒度更新和 AOT

3、多平台渲染的抽象能力

计算出 UI 的变化之后 只需要根据 UI 的变化执行具体的宿主环境 API

对接不同的宿主环境 就可以使用一个框架在多端渲染

比如在 React 体系中 React 的核心代码位于 React 包中，VDOM 相关代码位于 Reconciler 包中

不同的宿主环境就用不同的包来对接

- 浏览器，Node.js 使用 ReactDOM 包
- Native 宿主环境使用 RN
- Canvas SVG 使用 ReactArt 包

#### Hooks 原理

current fiber树: 当完成一次渲染之后，会产生一个current树,current会在commit阶段替换成真实的Dom树。

workInProgress fiber树: 即将调和渲染的 fiber 树。再一次新的组件更新过程中，会从current复制一份作为workInProgress,更新完毕后，将当前的workInProgress树赋值给current树。

workInProgress.memoizedState: 在class组件中，memoizedState存放state信息，在function组件中，**这里可以提前透漏一下，****memoizedState****在一次调和渲染过程中，以链表的形式存放****hooks****信息。**

workInProgress.expirationTime: react用不同的expirationTime,来确定更新的优先级。

currentHook : 可以理解 current树上的指向的当前调度的 hooks节点。

workInProgressHook : 可以理解 workInProgress树上指向的当前调度的 hooks节点。

**renderWithHooks****函数主要作用:**

首先先置空即将调和渲染的workInProgress树的memoizedState和updateQueue，为什么这么做，因为在接下来的函数组件执行过程中，要把新的hooks信息挂载到这两个属性上，然后在组件commit阶段，将workInProgress树替换成current树，替换真实的DOM元素节点。并在current树保存hooks信息。

然后根据当前函数组件是否是第一次渲染，赋予ReactCurrentDispatcher.current不同的hooks,终于和上面讲到的ReactCurrentDispatcher联系到一起。对于第一次渲染组件，那么用的是HooksDispatcherOnMount hooks对象。 对于渲染后，需要更新的函数组件，则是HooksDispatcherOnUpdate对象，那么两个不同就是通过current树上是否memoizedState（hook信息）来判断的。如果current不存在，证明是第一次渲染函数组件。

**useEffect的函数体可以返回一个函数，叫清除函数，作用是消除副作用，也就是在下一个effect执行之前，消除上一个effect。**第二个参数为空数组，首先渲染后会执行函数体。2.第二个参数不写，每次渲染后会都会执行。

使用useRef 可以获取当前元素的所有属性，并且返回一个可变的ref对象，并且这个对象只有current属性，可以设置初始值。

使用useRef 可以获取当前元素的所有属性，可以获取到最新的元素属性，并且ref对象的值发生改变，不会触发组件的重新渲染。

#### coderwhy hooks

useReducer ： 在某些场景下，如果state的处理逻辑比较复杂，我们可以通过useReducer来对其进行拆分；

或者这次修改的state需要依赖之前的state时，也可以使用；

useRef ： useRef返回一个ref对象，返回的ref对象在组件的整个生命周期保持不变。

保存一个数据，这个对象在整个生命周期中可以保存不变；

useLayoutEffect ： useEffect会在渲染的内容更新到DOM上后执行，不会阻塞DOM的更新； useLayoutEffect会在渲染的内容更新到DOM上之前执行，会阻塞DOM的更新；

如果我们希望在某些操作发生之后再更新DOM，那么应该将这个操作放到useLayoutEffect

自定义Hook本质上只是一种函数代码逻辑的抽取。

#### Redux

**数据如何通过 Redux 流动？**

1. 首先，用户（通过View）发出Action，发出方式就用到了dispatch方法。
2. 然后，Store自动调用Reducer，并且传入两个参数：当前State和收到的Action，Reducer会返回新的State
3. State一旦有变化，Store就会调用监听函数，来更新View。

**Redux 由以下组件组成：**

1. **Action** – 这是一个用来描述发生了什么事情的对象。
2. **Reducer** – 这是一个确定状态将如何变化的地方。
3. **Store** – 整个程序的状态/对象树保存在Store中。
4. **View** – 只显示 Store 提供的数据。

**解释 Reducer 的作用**

Reducers 是纯函数，它规定应用程序的状态怎样因响应 ACTION 而改变。Reducers 通过接受先前的状态和 action 来工作，然后它返回一个新的状态。它根据操作的类型确定需要执行哪种更新，然后返回新的值。如果不需要完成任务，它会返回原来的状态。

#### React 组件生命周期的阶段是什么？

**参考答案：**

React 组件的生命周期有三个不同的阶段：

1. 初始渲染阶段：这是组件即将开始其生命之旅并进入 DOM 的阶段。
2. 更新阶段：一旦组件被添加到 DOM，它只有在 prop 或状态发生变化时才可能更新和重新渲染。这些只发生在这个阶段。
3. 卸载阶段：这是组件生命周期的最后阶段，组件被销毁并从 DOM 中删除。

##### 生命周期

挂载：constructor、getDeriveStateFromprops、render、componentDidMount

更新：getDeriveStateFromprops、shouldComponentUpdate、render、getSnapShotBeforeUpdate、CDidUpdate

卸载：componentWillUnmount

#### hooks 优点

**更容易复用代码**

这点应该是react hooks最大的优点，它通过自定义hooks来复用状态，从而解决了类组件有些时候难以复用逻辑的问题。

**函数式编程风格**

**代码量更少**

#### 受控组件和非受控组件

使 React 的 state 成为“唯一数据源”。渲染表单的 React 组件还控制着用户输入过程中表单发生的操作。被 React 以这种方式控制取值的表单输入元素就叫做“受控组件”。

```
 <input type="text" value={this.state.value} onChange={this.handleChange} />
```

要编写一个非受控组件，而不是为每个状态更新都编写数据处理函数，你可以 [使用 ref](https://zh-hans.reactjs.org/docs/refs-and-the-dom.html) 来从 DOM 节点中获取表单数据。

例如，下面的代码使用非受控组件接受一个表单的值：

```
class NameForm extends React.Component {
  constructor(props) {
    super(props);
    this.handleSubmit = this.handleSubmit.bind(this);
    this.input = React.createRef();
  }

  handleSubmit(event) {
    alert('A name was submitted: ' + this.input.current.value);
    event.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" ref={this.input} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
}
 <input
      defaultValue="Bob"
      type="text"
      ref={this.input} />
```

#### useMemo

const cacheSomething = useMemo(create,deps)

- create：第一个参数为一个函数，函数的返回值作为缓存值，如上 demo 中把 Children 对应的 element 对象，缓存起来。
- deps： 第二个参数为一个数组，存放当前 useMemo 的依赖项，在函数组件下一次执行的时候，会对比 deps 依赖项里面的状态，是否有改变，如果有改变重新执行 create ，得到新的缓存值。
- cacheSomething：返回值，执行 create 的返回值。如果 deps 中有依赖项改变，返回的重新执行 create 产生的值，否则取上一次缓存值。

**useMemo原理：**

useMemo 会记录上一次执行 create 的返回值，并把它绑定在函数组件对应的 fiber 对象上，只要组件不销毁，缓存值就一直存在，但是 deps 中如果有一项改变，就会重新执行 create ，返回值作为新的值记录到 fiber 对象上。

**useMemo应用场景：**

- 可以缓存 element 对象，从而达到按条件渲染组件，优化性能的作用。
- 如果组件中不期望每次 render 都重新计算一些值,可以利用 useMemo 把它缓存起来。
- 可以把函数和属性缓存起来，作为 PureComponent 的绑定方法，或者配合其他Hooks一起使用。

#### setState 同步异步

在组件生命周期和react合成事件是异步

setTimeout或者原生dom事件是同步

18以后异步

#### 用 useMemo 实现 useCallback 的功能

通过 useMemo 返回一个回调函数来模拟useCallback的功能

```
// useMemo的使用
const addClick = useMemo(() => {
  let sum = 0
  for(let i = 0; i < count * 100; i++) {
    sum += i
  }
  return sum
}, [count])

// useMemo模拟useCallback
const addClick = useMemo(() => () => {
  let sum = 0
  for(let i = 0; i < count * 100; i++) {
    sum += i
  }
  return sum
}, [count])
```

#### React 合成事件

- 16版本先执行原生事件，当冒泡到document时，统一执行合成事件，
- 17版本在原生事件执行前先执行合成事件捕获阶段，原生事件执行完毕执行冒泡阶段的合成事件,通过根节点来管理所有的事件

#### React中为什么要给组件设置 key？

因为在开发过程中我们需要保证某个元素的key在其同级元素中具有唯一性。

因为React在进行diff算法时需要用到key来判断元素是新创建的还是被移动而来的元素，从而减少不必要的元素重新渲染。

#### Redux Toolkit

内置异步，使用createAsyncThunk

使用createSlice这个函数，他接收name，initialState，reducer，extrareduxer，去自动生成具有相应 action creator 和 action type 的 slice reducer。

[configureStore()](https://redux-toolkit.js.org/api/configureStore)：封装了createStore，简化配置项，提供一些现成的默认配置项。它可以自动组合 slice 的 reducer，可以添加任何 Redux 中间件，默认情况下包含 redux-thunk，并开启了 Redux DevTools 扩展。

### 新开一坑

#### 说说你对react的理解

react是一个用于构建用户界面的 JavaScript 库

react有三个特点 声明式 组件化 和通用性，（声明式编程区别于命令式编程,它的特点就是告诉react需要做什么,但是不用告诉他怎么做，组件化是一种编程思想，是一种拆分代码的方式，（通用性也就是他））react具备多平台渲染的抽象能力，通过对VDOM对接不同的宿主环境即可在多端进行渲染，vdom的相关代码位于react-reconciler包中，不同宿主环境使用不同的包进行对接，浏览器、node环境用reactdom包，native环境使用rn包，canvas、SVG使用ReactArt包。

React 认为渲染逻辑本质上与其他 UI 逻辑内在耦合 所以react使用jsx来描述UI（js语法为主）

react相比于vue的话，他是应用级层面的框架，vue的更新流程从组件开始，而react每次更新流程都是从应用的根节点开始遍历整个应用。因为任何自变量的变化都会开启更新流程，所以react也对开发者提供了相关的api去**减少无意义的遍历过程**，比如说scu，react.memo，pureComponent。

react的话还提出了许多优秀的思想和能力，比如说优先级调度，time slice(时间切片)，hooks，suspense

react16的新架构从递归不可中断变为可中断的循环过程，每次循环都会调用shouldyield判断当前time slice是否有剩余时间，没有剩余时间则暂停更新流程，将主线程交给渲染流水线，等待下一个宏任务再继续执行，这就是timeslice的实现原理

#### aaa

Svelte 和 Vue3 的方向是利用 AOT (Ahead of Time) 编译技术，在编译时减少运行时代码流程，以提高性能和速度。

React 在更新过程中将 VDOM 的执行过程拆分为一个个独立的宏任务，将每个宏任务的执行时间限制在一定范围内（初始为5ms），这一技术被称为 Time Slice。在更新过程中，优先处理鼠标悬停、文本框输入等用户更易感知的操作，同时优先级调度也需要基于时间切片，因为有更高优先级更新的产生，则会中断当前更新。

React 16.3 新增了 StrictMode，针对开发者编写的不符合并发更新规范的代码给出提示。在 React 18 中不再提供三种开发模式，而是以是否使用并发特性作为是否开启并发更新的依据：legacy、blocking、concurrent。

React Fiber 架构中包含三部分：Scheduler（调度器）、Reconciler（协调器）和 Renderer（渲染器），其中 Scheduler负责调度任务的优先级，Reconciler 负责找出变化的组件并采用 Fiber Reconciliation Algorithm 处理更新操作，Renderer 负责将变化的组件渲染到页面上。

React Fiber 架构中的节点类型包括 React Element、React Component 和 Fiber Node。Fiber 架构采用双缓存机制，即真实 UI 对应的 Fiber 树和内存中正在构建的 Fiber 树，源码中的 current 和 workInProgress 为参数，前者指前缓冲区（真实 UI 对应的）的 Fiber Node，后者指后缓冲区（正在构建）的 Fiber Node，alternate 属性指向另一个缓冲区对应的 Fiber Node。

在 mount 流程中，整个应用的首次渲染会创建 Fiber Root Node，从 Host Root Fiber 以 DFS 的顺序生成 Fiber Node，并在遍历过程中为 Fiber Node 标记代表不同副作用的 flags，以便后续在 Renderer 中使用。在 update 流程中，根据 scheduler 调度的结果不同，render 阶段可能开始于同步更新流程或并发更新流程，分别会调用两个方法 performSyncWorkOnRoot 和 performConcurrentWorkOnRoot。接着会从 Host Root Fiber 开始 DFS，遍历到的每个 Fiber Node 执行 beginWork 方法，根据传入的 Fiber Node 创建下一级 Fiber Node。如果本次更新不影响 Fiber Node.child，则可以复用对应的 current fiber node，这是一条 render 阶段的优化路径。如果无法复用，则 mount 和 update 的流程大体一致，包括根据 Fiber Node.tag 进入不同类型元素的处理分支，使用 Reconciliation 算法生成下一级 Fiber Node。

在 completeWork 方法中，如果某个 Fiber Node 执行完 CW 后其存在兄弟 Fiber Node，会进入其兄弟的 BW，如果不存在兄弟 Fiber Node 则进入父 Fiber Node 的 CW。在 CW 中，会根据生成子 Fiber Node 时标记的副作用 flags，执行对应的操作。如果某个 Fiber Node 的副作用 flags 冒泡到了 Host Root Fiber，则进入 commit 阶段。

在 commit 阶段，会根据 Fiber Node 标记的副作用 flags，执行相应的 DOM 操作React 中的 Scheduler 负责调度任务的优先级，Reconciler 负责找出变化的组件并采用 Fiber Reconciliation Algorithm 处理更新操作，Renderer 负责将变化的组件渲染到页面上。在 schedule 阶段，Scheduler 会根据任务的优先级，将任务推入任务队列中，然后调用 performSyncWorkOnRoot 或 performConcurrentWorkOnRoot 方法，开始进行 render 阶段的工作。

在状态更新流程中，React 通过 useReducer 和 useState 两种 Hook 实现状态管理。useState 实现中，mount 时会创建 Hook 对象，update 时会根据 Hook 对象获取对应的 state。根据 queue 中保存的 update，更新 state。在 useReducer 实现中，dispatch 函数会根据 action 更新 state，同时也会将更新的操作添加到 queue 中。

在 Reconcile 流程中，React 会根据 Fiber Node 的类型和属性，生成对应的 DOM 元素，并将其挂载到页面上。在 FC 和 Hooks 实现中，React 会根据当前上下文环境的 Hooks