---
type: source
title: Vue 生命周期深度解析
date: 2026-05-02
tags: [interview, Vue, lifecycle, Composition-API]
source_count: 1
---

# Vue 生命周期深度解析

## 来源

[[raw/archive/interview/Vue 生命周期详解]]

## 核心内容

Vue 生命周期四阶段详解，父子组件嵌套生命周期执行顺序，Vue 2 与 Vue 3 Composition API 生命周期对比。

## 关键要点

### 四阶段与钩子

| 阶段 | Vue 2 钩子 | Vue 3 Composition API | 作用 |
|------|-----------|----------------------|------|
| 创建 | beforeCreate | setup（更早执行） | 数据/事件未初始化 |
| 创建 | created | setup 内部逻辑 | data/props/methods 可访问，DOM 未生成 |
| 挂载 | beforeMount | onBeforeMount | render 函数已编译，DOM 未渲染 |
| 挂载 | mounted | onMounted | DOM 渲染完成，可操作真实 DOM |
| 更新 | beforeUpdate | onBeforeUpdate | 数据变化，DOM 未更新（可访问旧 DOM） |
| 更新 | updated | onUpdated | DOM 已更新 |
| 销毁 | beforeDestroy | onBeforeUnmount | 可清理定时器/事件 |
| 销毁 | destroyed | onUnmounted | 实例销毁，响应式解绑 |

### 父子组件执行顺序

**创建阶段（父→子）**
父 beforeCreate → 父 created → 子 beforeCreate → 子 created

**挂载阶段（子→父）**
子 beforeMount → 子 mounted → 父 beforeMount → 父 mounted

**更新阶段**
父 beforeUpdate → 子 beforeUpdate → 子 updated → 父 updated

**销毁阶段（父→子）**
父 beforeUnmount → 子 beforeUnmount → 子 unmounted → 父 unmounted

### 关键面试点

- mounted 后才能操作 DOM
- setup 执行在 beforeCreate 之前，不能访问 this
- 挂载阶段子组件先 mounted（父要等子 DOM 生成才能完成自身挂载）
- beforeUpdate 可访问旧 DOM，updated 才是新 DOM
- render 函数在 beforeMount→mounted 之间执行，更新时由响应式 effect 触发

### Vue 3 setup 特点

- 执行时机：组件实例创建后、挂载前（相当于 beforeCreate+created）
- 不能访问 this，通过 props 和 context 获取外部数据
- 通过 onMounted/onBeforeUnmount 等函数注册钩子

## 关联

- [[wiki/sources/vue-principles-interview]] — Vue 原理与面试题
- [[wiki/topics/interview-prep]] — 面试准备
