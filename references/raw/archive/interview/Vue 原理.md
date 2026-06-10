# Vue 原理

> slug: ydpfnto42dqrwkte

## 1. Vue 响应式原理（Reactive System）

### 1.1 Vue 2：基于 `Object.defineProperty`

#### 核心机制

1. **数据劫持（Data Hijacking）**

- Vue 在实例初始化时，会遍历 `data` 对象的每个属性。
- 使用 `Object.defineProperty` 对每个属性添加 getter/setter。
- getter 用于依赖收集，setter 用于派发更新。

```
function defineReactive(obj, key, val) {
  const dep = new Dep();
  Object.defineProperty(obj, key, {
    get() {
      // 收集依赖
      if (Dep.target) {
        dep.addDep(Dep.target);
      }
      return val;
    },
    set(newVal) {
      if (newVal === val) return;
      val = newVal;
      // 通知依赖更新
      dep.notify();
    }
  });
}
```

1. **依赖收集（Dependency Collection）**

- 每个响应式属性维护一个 **Dep** 对象（订阅者列表）。
- watcher（视图更新函数）在访问属性时被收集到 Dep 中。
- 数据变化时，通过 `dep.notify()` 调用 watcher 更新视图。

2. **数组响应式**

- 由于 `Object.defineProperty` 无法拦截索引和长度变化，Vue 2 会重写数组的 7 个变异方法：

```
push, pop, shift, unshift, splice, sort, reverse
```

- 调用这些方法时，会触发依赖更新。

#### 优缺点

- 优点：概念清晰，适合小型数据结构
- 缺点：

- 无法检测新增/删除属性（需 `Vue.set`）
- 对深层嵌套对象性能开销大
- 对数组索引变化和 length 不敏感

### 1.2 Vue 3：基于 `Proxy`

#### 核心机制

1. **Proxy 拦截**

- Vue 3 使用 `Proxy` 对对象整体代理，支持 get/set/deleteProperty/traps。
- 自动支持对象属性新增和删除。

```
function reactive(target) {
  return new Proxy(target, {
    get(obj, key, receiver) {
      track(obj, key); // 依赖收集
      return Reflect.get(obj, key, receiver);
    },
    set(obj, key, value, receiver) {
      const result = Reflect.set(obj, key, value, receiver);
      trigger(obj, key); // 通知更新
      return result;
    }
  });
}
```

1. **依赖收集与触发**

- 使用 `effect()` 包装响应式函数。
- get 时收集依赖，set 时触发对应 effect 重新执行。

2. **基本类型响应式**

- 使用 `ref(value)` 包装基本类型，内部用 `reactive({ value })` 实现。

#### 优势

- 响应式系统更完整，天然支持新增/删除属性
- Proxy 对深层对象性能更优，不需递归 defineProperty
- API 更清晰，可与组合式 API 配合

### 1.3 响应式系统流程（文字流程

```
组件渲染 -> 访问响应式属性 -> getter 收集依赖 (watcher)
数据修改 -> setter 触发 -> dep.notify() -> watcher 更新 -> 视图刷新
```

### 1.4 面试常问点

- Vue 2 和 Vue 3 响应式差异
- Vue 2 为什么无法检测新增属性
- Vue 3 如何实现深层对象响应式
- 数组变异方法的原理

## 2. 模板编译原理（Template Compilation）

### 2.1 核心思想

- Vue 的模板最终被转换为 **渲染函数（render function）**。
- 渲染函数执行时生成虚拟 DOM，再由虚拟 DOM 更新真实 DOM。
- 编译流程：

```
模板字符串 -> AST（抽象语法树） -> 优化标记静态节点 -> render 函数生成 -> 虚拟 DOM -> patch 到真实 DOM
```

### 2.2 编译阶段

1. **解析阶段（Parse）**

- 将模板字符串解析为 AST。
- 节点类型：

- `Element`（标签）
- `Text`（文本）
- `Expression`（插值表达式）

- AST 节点保存标签名、属性、子节点、指令信息。

2. **优化阶段（Optimize）**

- Vue 2 会标记静态节点 `staticRoot`。
- 优化静态节点避免重复渲染，提升性能。
- Vue 3 静态节点优化更细粒度，支持 block tree。

3. **代码生成阶段（Codegen）**

- AST -> 渲染函数（render function）。
- 渲染函数返回虚拟 DOM 节点（VNode）。

```
render() {
  return h('div', { id: 'app' }, [
    h('span', null, this.msg)
  ])
}
```

### 2.3 运行时渲染

1. **render 函数执行**

- 生成虚拟 DOM（VNode）。

2. **Diff 比对**

- Vue 将新旧 VNode 对比，找出最小更新。

3. **Patch 更新真实 DOM**

- 只更新变化的节点或属性。

### 2.4 常考面试点

- Vue 模板是如何变成 render 函数
- AST 的作用
- Vue 2 静态节点优化和 Vue 3 block tree 优化
- render 函数和虚拟 DOM 的关系
- 插值表达式是如何绑定到响应式数据的

## 3. 虚拟 DOM 与 Diff 算法（Virtual DOM & Diff）

### 3.1 虚拟 DOM 的概念

- **虚拟 DOM（VNode）** 是 JavaScript 对象的 DOM 描述：

```
const vnode = {
  tag: 'div',
  props: { id: 'app' },
  children: [
    { tag: 'span', props: null, children: 'Hello Vue' }
  ]
};
```

- **优势**：

- 跨平台渲染（Web / Native）
- 最小化 DOM 操作，减少性能开销
- 支持 diff 算法快速更新

### 3.2 Vue 渲染流程

1. **数据变化触发 watcher**
2. **执行 render 函数** → 生成新的 VNode
3. **Diff 算法** 比较新旧 VNode
4. **Patch 更新真实 DOM**：

- 修改属性
- 插入/删除节点
- 复用可复用节点（key 优化）

流程：

```
data change -> watcher -> render() -> new VNode
  -> diff(oldVNode, newVNode) -> patch DOM
```

### 3.3 Diff 算法原理

- **逐层比较**

- 只在同一层次对比，子节点递归

- **节点相同判断**

- Vue 2/3 判断依据：`key` + `tag`

- **优化策略**

- 前后指针比较（head-tail）
- 最长递增子序列（LIS，Vue 3）：

- 减少 DOM 移动次数

- **key 的作用**

- 列表节点复用
- 避免错误重建和重复渲染

### 3.4 面试常问点

- Vue 2 和 Vue 3 Diff 算法区别
- key 的作用与必要性
- 为什么虚拟 DOM 比直接操作 DOM 高效
- Diff 算法的复杂度优化思路（O(n) vs O(n²)）

## 4. 组件生命周期（Component Lifecycle）

### 4.1 生命周期概念

- **组件从创建到销毁的完整过程**
- 可分为三个阶段：

1. **创建阶段（Create）**
2. **挂载阶段（Mount）**
3. **更新阶段（Update）**
4. **销毁阶段（Destroy / Unmount）**

### 4.2 Vue 2 生命周期钩子

|  |  |  |
| --- | --- | --- |
| 阶段 | 钩子函数 | 作用 |
| 创建 | `beforeCreate` | 初始化前，无法访问 data/computed |
|  | `created` | 实例创建完成，可访问 data/computed/methods |
| 挂载 | `beforeMount` | 挂载前，模板未渲染 |
|  | `mounted` | DOM 渲染完成，适合操作 DOM |
| 更新 | `beforeUpdate` | 数据更新前，可访问旧 DOM |
|  | `updated` | 数据更新后，DOM 已刷新 |
| 销毁 | `beforeDestroy` | 销毁前，可清理定时器/事件 |
|  | `destroyed` | 实例销毁，响应式解绑 |

### 4.3 Vue 3 生命周期钩子

- **组合式 API**

```
import { onMounted, onBeforeMount, onUpdated } from 'vue';

setup() {
  onMounted(() => console.log('mounted'));
}
```

- Vue 3 钩子基本对应 Vue 2，但 `setup()` 会在 `beforeCreate` 之前执行，用于初始化逻辑。

### 4.4 生命周期与响应式的关系

- **数据驱动视图更新**

- 响应式数据变化触发 watcher
- watcher 调用 render -> diff -> patch
- 更新阶段钩子 `beforeUpdate` / `updated` 可拦截 DOM 更新

### 4.5 面试常问点

- Vue 2 和 Vue 3 生命周期差异
- setup() 执行时机与生命周期钩子的关系
- 生命周期与响应式数据更新关系
- 组件销毁时需要手动清理的资源（定时器、事件、订阅）

## 5.5. 计算属性（Computed）与侦听器（Watch）

### 5.1 计算属性（computed）

#### 核心原理

- **懒执行 + 缓存**

- 只有当依赖的响应式数据发生变化时，才重新计算。
- 内部通过 **Watcher** 收集依赖。

- **依赖追踪**

- 访问计算属性时，触发 getter，收集依赖。
- 依赖变化时，触发计算属性的更新。

```
computed: {
  fullName() {
    return this.firstName + ' ' + this.lastName;
  }
}
```

- **内部实现（简化）**

```
class ComputedRef {
  constructor(getter) {
    this.getter = getter;
    this._dirty = true;
    this._value = undefined;
    this.dep = new Dep();
  }
  get value() {
    if (this._dirty) {
      this._value = this.getter();
      this._dirty = false;
    }
    // 收集依赖
    if (Dep.target) this.dep.addDep(Dep.target);
    return this._value;
  }
  notify() { this._dirty = true; this.dep.notify(); }
}
```

#### 特点

- 依赖响应式数据自动更新
- 支持 getter/setter（可双向绑定）
- 多个组件共享同一计算属性不会重复计算

### 5.2 侦听器（watch）

#### 核心作用

- 监听响应式数据变化，执行副作用逻辑
- 可用于异步操作或复杂逻辑

```
watch: {
  message(newVal, oldVal) {
    console.log('message changed:', newVal);
  }
}
```

#### Vue 3 中

```
import { watch, ref } from 'vue';

const count = ref(0);
watch(count, (newVal, oldVal) => console.log(newVal));
```

#### 选项

- `immediate`：立即执行回调
- `deep`：深度监听对象/数组变化

### 5.3 面试常问点

- computed 与 watch 的区别

- **computed** 主要用于模板渲染，具有缓存
- **watch** 主要用于副作用/异步操作，不缓存

- computed 的依赖追踪原理
- watch 的 deep 监听原理（递归代理/Proxy）
- 什么时候选择 computed vs watch

## 6. 事件与指令原理

### 6.1 事件绑定原理

- Vue 事件绑定本质：

1. 模板 `v-on:click="handleClick"` 转换为 render 函数中 `onClick: handleClick`
2. render 生成 VNode
3. patch 阶段，调用 `addEventListener` 绑定事件到真实 DOM

#### Vue 事件修饰符

|  |  |
| --- | --- |
| 修饰符 | 功能 |
| `.stop` | 调用 `event.stopPropagation()` |
| `.prevent` | 调用 `event.preventDefault()` |
| `.once` | 事件触发一次后自动移除 |
| `.capture` | 使用 capture 阶段监听 |
| `.self` | 仅触发当前元素，不冒泡 |

### 6.2 指令原理（v- 开头的指令）

#### 常用指令

|  |  |
| --- | --- |
| 指令 | 原理/实现方式 |
| `v-if` | 条件渲染，决定 DOM 是否创建，内部使用 patch 进行挂载/卸载 |
| `v-show` | 修改 `display`  样式，DOM 始终存在 |
| `v-model` | 语法糖，绑定 value + input 事件，双向绑定数据 |
| `v-for` | 列表渲染，生成对应 VNode 列表，结合 key 优化 diff |

#### v-model 原理

- Vue 2：生成 `:value="msg" @input="msg=$event"` 的语法
- Vue 3：支持多个 v-model，自定义 prop 和事件名称
- 实质：数据响应式更新 + 事件回调触发视图更新

### 6.3 面试常问点

- v-if 和 v-show 的区别和应用场景
- v-model 的原理及双向绑定实现
- 事件修饰符原理（.stop/.once/.prevent）
- v-for + key 如何影响 diff 算法效率
- Vue 如何把模板事件绑定转换为真实 DOM 的事件

## 7. 插槽与作用域（Slots & Scoped Slots）

### 7.1 插槽概念

- **普通插槽（default slot）**：父组件传入子组件的内容。
- **具名插槽（named slot）**：父组件通过 `slot="name"` 指定插入位置。
- **作用域插槽（scoped slot）**：

- 子组件向父组件传递数据。
- 父组件通过函数接收数据生成 VNode。

```
<!-- 子组件 -->
  <slot name="header" :title="title"></slot>

  <!-- 父组件 -->
  <Child>
    <template #header="{ title }">
    <h1>{{ title }}</h1>
  </template>
  </Child>
```

### 7.2 原理

- **VNode 生成阶段**：插槽内容作为渲染函数参数传入。
- **渲染阶段**：渲染函数执行插槽函数，生成对应的 VNode。
- **更新阶段**：插槽 VNode 会作为父组件依赖更新的一部分。

### 7.3 面试常问点

- 普通插槽 vs 作用域插槽区别
- 插槽如何实现父子组件数据传递
- Vue 3 支持多根节点插槽和 fragment 优化

## 8. Vue Router 与 Vuex 原理

### 8.1 Vue Router 原理

- **路由模式**

- **hash**：通过 URL hash（#）实现路由变化，监听 `hashchange`
- **history**：通过 HTML5 History API（pushState/replaceState）管理 URL

- **核心流程**

1. 定义路由表 `routes`
2. URL 改变 -> route matcher 找到匹配路由
3. 生成对应组件 VNode -> patch 到 DOM
4. `watch $route` 可监听路由变化

- **导航守卫**

- beforeEach、beforeResolve、afterEach
- 可以做权限验证、异步加载组件等

### 8.2 Vuex 原理

- **状态集中管理**

- `state` 响应式
- `mutations` 同步修改状态
- `actions` 异步操作
- `getters` 派生状态计算

- **实现机制**

- Vue 2：state 用 defineProperty 响应式
- Vue 3：state 用 reactive/Proxy 响应式
- store.subscribe 监听 state 变化，触发视图更新

### 8.3 面试常问点

- Vue Router hash vs history 模式区别
- 路由匹配原理
- Vuex state 响应式实现
- mutations、actions、getters 区别
- Vue 3 中 Vuex 可结合 composition API 使用

## 9. 性能优化相关（Performance Optimization）

### 9.1 常用优化策略

1. **组件懒加载**

- 使用动态 import 异步加载路由组件或大模块

```
const User = () => import('./User.vue');
```

2. **静态节点优化**

- Vue 2：`v-once`，标记静态节点避免重复渲染
- Vue 3：Block tree + Patch flags

3. **虚拟列表**

- 大量列表只渲染可视区
- 避免 DOM 节点过多，降低渲染开销

4. **合理使用 key**

- 列表节点复用，减少 DOM 重建
- key 不可使用索引（除非列表固定不变）

5. **事件与 watcher 优化**

- 避免重复绑定
- 使用防抖/节流处理高频事件

6. **计算属性 vs watch**

- computed 有缓存，减少重复计算

7. **资源加载优化**

- 按需加载组件、图片懒加载、压缩静态资源
- SSR / hydration 优化首屏性能

### 9.2 面试常问点

- Vue 2 静态节点优化与 Vue 3 block tree 优化
- 列表渲染优化方法
- 组件懒加载原理
- 响应式计算属性缓存原理
- SSR 与客户端 hydration 优化

## Vue nextTick 知道吗，讲一下他的原理

nextTick 本质是 Vue 提供的一个 在 DOM 更新完成后执行回调的异步调度方法。因为 Vue 的 DOM 更新是 异步批量更新 的，所以当我们修改响应式数据后，DOM 并不会立即更新，这时候如果需要拿到更新后的 DOM，就需要使用 nextTick。

它的底层核心其实是 **基于微任务（Microtask）实现的异步队列机制**。

具体流程大致是这样的：

当响应式数据发生变化时，Vue 并不会立刻更新 DOM，而是先把组件的更新任务通过 queueJob 放入一个 scheduler 更新队列。然后通过 queueFlush 创建一个微任务，例如 Promise.resolve().then(flushJobs)，在当前同步代码执行结束之后统一执行这些更新任务。

flushJobs 会依次执行队列里的组件更新函数，从而完成虚拟 DOM diff 和真实 DOM 更新。 而 nextTick 的实现其实非常简单，它会返回一个 Promise，并且 复用当前调度器正在使用的那个微任务 Promise。这样就可以保证 nextTick 注册的回调一定是在 组件更新任务 flush 完之后执行。

所以整体执行顺序是：

1. 修改响应式数据
2. Vue 将组件更新任务加入 scheduler 队列
3. 创建微任务 flushJobs 批量执行更新
4. 执行组件更新，完成 DOM patch
5. 执行 nextTick 注册的回调

因此 nextTick 的回调可以拿到 **已经更新后的 DOM 状态**。

另外 Vue 这样设计还有两个优化点：

- **批量更新**：同一事件循环中的多次数据修改只会触发一次 DOM 更新
- **微任务调度**：使用 Promise.then，执行时机比宏任务更早，响应更快

在 Vue3 源码里，nextTick 的核心其实就是：

```
const p = currentFlushPromise || resolvedPromise
return fn ? p.then(fn) : p
```

也就是 **把回调挂到当前 flush 微任务后面执行**。

**面试官如果继续追问，通常会问两个点：**

**1：为什么用微任务不用宏任务？**

因为微任务会在 **当前宏任务结束后立即执行**，比 setTimeout 这种宏任务更早，可以保证 DOM 更新调度更及时。

**2：nextTick 一定在浏览器渲染之后吗？**

不一定。nextTick 是在 **DOM patch 完成后执行，但在浏览器真正 repaint 之前**。  
如果需要确保浏览器完成渲染，一般会配合 requestAnimationFrame。