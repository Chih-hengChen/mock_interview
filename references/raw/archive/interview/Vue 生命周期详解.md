# Vue 生命周期详解

> slug: bsg99exgza45y4d2

Vue 生命周期指的是组件从**创建、挂载、更新到销毁**的过程，每个阶段都有对应的钩子函数。理解生命周期有助于优化性能、调试问题以及正确使用组件间交互。

## 1. 生命周期阶段划分

Vue 生命周期可以大致分为三个阶段：

|          |                                   |                                                                     |
| -------- | --------------------------------- | ------------------------------------------------------------------- |
| 阶段       | 描述                                | 对应钩子函数（Options API）                                                 |
| **创建阶段** | 实例创建完成，但尚未挂载到 DOM，数据和事件已初始化。      | beforeCreate → created                                              |
| **挂载阶段** | 实例挂载到 DOM，渲染模板，生成真实 DOM。          | beforeMount → mounted                                               |
| **更新阶段** | 响应式数据改变，触发虚拟 DOM diff 和真实 DOM 更新。 | beforeUpdate → updated                                              |
| **销毁阶段** | 组件被销毁，移除监听器和事件。                   | beforeUnmount → unmounted (Vue3) / beforeDestroy → destroyed (Vue2) |

## 2. 各生命周期详细解析

### 2.1 创建阶段

1. **beforeCreate**

- 实例刚创建，`data`、`props`、`computed`、`watch` 等还未初始化。
- 可以访问 `this.$options` 但不能访问 `this.data`。
- 原理：Vue 内部先初始化选项对象，解析配置，但还未建立响应式系统。

2. **created**

- 实例已创建完成，`data`、`props`、`computed`、`methods` 已可访问。
- 可以进行异步请求或初始化逻辑。
- 此时 DOM 未生成，`$el` 不可访问。
- 原理：Vue 为 data/props 做了响应式绑定，`reactive`/`ref` 机制启动。

### 2.2 挂载阶段

1. **beforeMount**

- 在挂载开始之前调用。
- 虚拟 DOM 已经编译成 render 函数，但尚未生成真实 DOM。
- 适合在挂载前做最后的数据处理。
- 原理：Vue 生成 `render` 函数，并准备 patch 函数对比虚拟 DOM。

2. **mounted**

- 实例已挂载到 DOM，可以访问 `$el`。
- 适合操作真实 DOM、发起 DOM 相关的异步操作。
- 原理：Vue 执行 `patch` 函数，将虚拟 DOM 转为真实 DOM，完成挂载。

### 2.3 更新阶段

1. **beforeUpdate**

- 数据改变后，虚拟 DOM 尚未更新。
- 可以访问旧的 DOM 状态。
- 原理：Vue 通过响应式系统捕获数据变化，触发虚拟 DOM diff，但真实 DOM 尚未更新。

2. **updated**

- 虚拟 DOM 已渲染到真实 DOM。
- 可以安全操作更新后的 DOM。
- 原理：Vue 调用 patch 完成 DOM 更新，执行 updated 钩子。

### 2.4 销毁阶段

1. **beforeUnmount / beforeDestroy**

- 在组件销毁前调用。
- 可以进行最后的数据保存或事件解绑。
- 原理：Vue 准备卸载组件，标记实例为待销毁。

2. **unmounted / destroyed**

- 组件已经被销毁。
- Vue 会移除所有响应式监听和事件绑定。
- 原理：组件实例被 GC 回收，DOM 已移除。

## 3. 父子组件嵌套生命周期顺序

当父组件嵌套子组件时，生命周期顺序如下：

1. **创建阶段（从父到子）**

- 父 beforeCreate → 父 created → 子 beforeCreate → 子 created

2. **挂载阶段（先子后父）**

- 子 beforeMount → 子 mounted → 父 beforeMount → 父 mounted

3. **更新阶段（父变更数据可能影响子）**

- 父 beforeUpdate → 子 beforeUpdate → 子 updated → 父 updated

4. **销毁阶段（从父到子）**

- 父 beforeUnmount → 子 beforeUnmount → 子 unmounted → 父 unmounted

注意：挂载阶段子组件先于父组件 mounted 执行，因为父组件要等子组件生成真实 DOM 后，才能完成自身挂载。

## 4. render 函数执行阶段

- **生成虚拟 DOM**：在挂载阶段，Vue 会将模板编译成 `render` 函数。
- **执行时机**：

- **挂载阶段**：在 beforeMount → mounted 之间执行。
- **更新阶段**：数据改变触发响应式系统，render 函数再次执行，生成新的虚拟 DOM，再 diff 更新真实 DOM。

- **原理**：

- Vue 内部 patch 流程：

1. 调用 render 生成虚拟 DOM
2. diff 对比前后虚拟 DOM
3. 调用 patch 更新真实 DOM

- **组合式 API**：`setup` 中的响应式数据会触发 `effect`，间接触发 render 函数重新执行。

## 5. 总结与面试可讲点

- 生命周期本质是 **组件从创建 → 挂载 → 更新 → 销毁** 的过程。
- `render` 函数是在挂载和更新阶段执行的。
- 父子组件生命周期顺序：

- 创建阶段：父 → 子
- 挂载阶段：子 → 父
- 更新阶段：父 beforeUpdate → 子 beforeUpdate → 子 updated → 父 updated
- 销毁阶段：父 → 子

- 关键面试点：

1. **mounted 后才能操作 DOM**。
2. **beforeUpdate 可以访问旧 DOM，updated 才是新 DOM**。
3. **父子组件顺序理解**有助于调试嵌套组件数据流。
4. **组合式 API 的 setup**执行在 created 前，但不能访问 `this`，可以通过 return 暴露数据。

## 6. Vue 3 生命周期（组合式 API 替代方案）

在 Vue3 组合式 API 中，生命周期不再用 Options API，而是通过 `setup` 初始化数据，再用 `onMounted`、`onBeforeUpdate` 等函数注册钩子。setup 相当于 Vue2 的 created，但更早执行，也不能用 this。挂载阶段子组件先 mounted，父组件后 mounted，更新阶段响应式数据变化触发 render 函数执行。整体原理依旧是响应式收集依赖 + 虚拟 DOM diff + patch 更新真实 DOM。

### 1. setup 函数

- **执行时机**：在组件实例创建后、挂载前（相当于 Vue2 的 `beforeCreate` / `created`）
- **特点**：

- 不可访问 `this`，但可以访问 props 和 context（`setup(props, context)`）
- 用于初始化响应式状态、计算属性、方法和副作用

- **原理**：Vue 在 setup 中收集响应式依赖（reactive、ref）并注册 effect，当数据变化触发 render

```
import { reactive, ref } from 'vue'

  export default {
    setup(props) {
      const count = ref(0)
      const state = reactive({ name: 'Vue3' })
      function increment() {
        count.value++
      }
      return { count, state, increment }
    }
  }
```

### 2. 生命周期函数替代表

|  |  |  |
| --- | --- | --- |
| Vue2 Options API | Vue3 Composition API 替代函数 | 执行阶段 |
| beforeCreate | setup | 创建阶段前 |
| created | setup 内部逻辑 | 创建阶段后 |
| beforeMount | onBeforeMount() | 挂载阶段前 |
| mounted | onMounted() | 挂载阶段后 |
| beforeUpdate | onBeforeUpdate() | 更新阶段前 |
| updated | onUpdated() | 更新阶段后 |
| beforeDestroy / beforeUnmount | onBeforeUnmount() | 销毁前 |
| destroyed / unmounted | onUnmounted() | 销毁后 |
| activated (keep-alive) | onActivated() | 组件激活时 |
| deactivated (keep-alive) | onDeactivated() | 组件停用时 |
| errorCaptured | onErrorCaptured() | 错误捕获 |

### 3. 父子组件嵌套生命周期顺序（Vue3）

- 创建阶段：父 setup → 父 onBeforeMount → 子 setup → 子 onBeforeMount
- 挂载阶段：子 onMounted → 父 onMounted
- 更新阶段：父 onBeforeUpdate → 子 onBeforeUpdate → 子 onUpdated → 父 onUpdated
- 销毁阶段：父 onBeforeUnmount → 子 onBeforeUnmount → 子 onUnmounted → 父 onUnmounted

注意：`setup` 的执行早于挂载，生命周期函数注册在 `setup` 中后，会在相应阶段被调用。

### 4. render 函数执行阶段

- **挂载阶段**：在 `onBeforeMount` → `onMounted` 期间执行
- **更新阶段**：在响应式数据变化后，trigger effect，执行 render 并 patch DOM
- **原理**：

1. setup 初始化响应式数据
2. 收集依赖 effect
3. render 函数根据响应式依赖生成虚拟 DOM
4. patch 更新真实 DOM

### 5. Vue2 与 Vue3 生命周期对比总结

- Vue3 的 **setup** 是新的创建阶段入口，比 Vue2 的 created 更早（但不能访问 this）
- Vue3 的生命周期函数通过导入 API 注册，而不是写在对象选项里
- 原理上 Vue3 内部依旧通过响应式 effect + patch 更新 DOM，底层 render 函数执行时机与 Vue2 类似
- 父子组件顺序与 Vue2 一致，挂载阶段子组件先 mounted，销毁阶段父组件先 beforeUnmount