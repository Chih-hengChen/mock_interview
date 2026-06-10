---
type: source
title: Vue 原理与高频面试题
date: 2026-05-02
tags: [interview, Vue, reactive, Proxy, Composition-API, Pinia]
source_count: 3
---

# Vue 原理与高频面试题

## 来源

- [[raw/archive/interview/Vue 原理]]
- [[raw/archive/interview/Vue 高频面试题]]
- [[raw/archive/interview/Vue项目专题]]

## 核心内容

Vue 核心原理全面总结，涵盖响应式系统、模板编译、虚拟 DOM/Diff、生命周期、计算属性/侦听器、事件/指令、插槽、Vue Router/Vuex、性能优化、nextTick。附带高频面试 Q&A。

## 关键要点

### 响应式原理

**Vue 2（Object.defineProperty）**
- 遍历 data 每个属性，getter 收集依赖（Dep），setter 触发 watcher 更新
- 数组需重写 7 个变异方法（push/pop/shift/unshift/splice/sort/reverse）
- 局限：无法检测新增/删除属性（需 Vue.set）、深层嵌套性能开销大

**Vue 3（Proxy）**
- 对整个对象代理，get 时 track 收集依赖，set 时 trigger 触发更新
- 天然支持属性新增/删除、数组索引变化
- ref 包装基本类型，内部用 reactive({ value }) 实现
- 按需代理，避免深度递归，性能更优

### 模板编译流程

```
模板字符串 → AST（Parse） → 优化标记静态节点（Optimize） → render 函数（Codegen） → VNode → patch 真实 DOM
```

- Vue 2 标记 staticRoot，Vue 3 支持 Block Tree 更细粒度优化

### 虚拟 DOM 与 Diff 算法

- 逐层比较，不跨层级（降低复杂度）
- key + tag 判断节点是否相同
- Vue 2：双端比较（head-tail 双指针），O(n) ~ O(n²)
- Vue 3：双端比较 + LIS（最长递增子序列）优化，O(n log n)
- Vue 3 额外：PatchFlag 标记动态节点、Block Tree 分组、静态提升

### 计算属性 vs 侦听器

| | Computed | Watch |
|---|---|---|
| 本质 | 派生状态 | 副作用 |
| 缓存 | 有（_dirty 标记） | 无 |
| 执行 | 懒计算 | 数据变化立即执行 |
| 场景 | 模板显示、过滤排序 | 请求接口、防抖、异步操作 |

### 事件与指令

- v-on 模板 → render 中 onClick → patch 阶段 addEventListener
- 修饰符：.stop（stopPropagation）、.prevent（preventDefault）、.once、.capture、.self
- v-model 语法糖：Vue 2 `:value + @input`，Vue 3 支持多个 v-model + 自定义 prop/event

### 插槽

- 普通插槽：父组件传入内容
- 具名插槽：`<slot name="header">` 指定位置
- 作用域插槽：子组件向父传数据，父用函数接收生成 VNode

### Vue Router 原理

- hash 模式：监听 hashchange，URL # 实现
- history 模式：HTML5 History API（pushState/replaceState）
- 导航守卫：beforeEach → beforeResolve → afterEach

### Vuex/Pinia

- state 响应式，mutations 同步修改，actions 异步操作，getters 派生状态
- Vue 3 推荐 Pinia：去除 mutation，action 直接修改 state，更简洁

### nextTick 原理

- Vue DOM 更新是异步批量的，nextTick 返回 Promise，在 DOM patch 完成后、浏览器 repaint 前执行
- 流程：数据变化 → queueJob → 微任务 flushJobs → DOM patch → nextTick 回调
- 核心代码：`const p = currentFlushPromise || resolvedPromise; return fn ? p.then(fn) : p`

### 性能优化

- 组件懒加载：`() => import('./Comp.vue')`
- 静态优化：Vue 2 v-once，Vue 3 Block Tree + PatchFlag
- 虚拟列表：大列表只渲染可视区
- key 不用索引（除非列表固定）
- Object.freeze 冻结非响应式数据
- SSR/hydration 优化首屏

## 关联

- [[wiki/sources/vue-lifecycle-deep-dive]] — Vue 生命周期详解
- [[wiki/sources/vue-diff-algorithm-comparison]] — Vue 2 vs Vue 3 Diff 对比
- [[wiki/topics/interview-prep]] — 面试准备
