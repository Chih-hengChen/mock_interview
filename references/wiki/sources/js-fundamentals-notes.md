---
type: source
title: JS 基础笔记：Proxy/Promise/原型链/闭包/事件流/事件循环
date: 2026-05-02
tags: [interview, JavaScript, Proxy, Promise, prototype, closure, event-loop]
source_count: 1
---

# JS 基础笔记：Proxy/Promise/原型链/闭包/事件流/事件循环

## 来源

[[raw/archive/interview/JS]]

## 核心内容

JS 核心知识点个人笔记，涵盖 Proxy、Promise、async/await、原型与原型链、ES6 新特性、闭包、内存管理 GC、事件流（捕获/冒泡/事件代理）、事件循环机制、数据类型检测。

## 关键要点

### Proxy

创建对象代理，拦截基本操作（属性查找、赋值、枚举、函数调用）。`const p = new Proxy(target, handler)`

### Promise

- 三种状态：pending → fulfilled / rejected，不可逆
- executor 立即执行，传入 resolve/reject
- resolve 传入值决定 then 回调：普通值→直接传入、Promise→决定原状态、thenable→执行 then 方法
- then 回调执行时 pending，返回结果时 fulfilled，抛异常时 rejected
- 常用方法：then、catch、all、race、finally、allSettled

### async/await

- Generator 语法糖，内置执行器，可读性更好
- async 函数返回 Promise，await === promise.then
- Promise 搭配 async/await 是正解

### 原型与原型链

- 构造函数 prototype（显式原型）→ 实例 `__proto__`（隐式原型）
- 查找属性：自身 → `__proto__` → 原型对象的 `__proto__` → Object.prototype → null
- `hasOwnProperty()` 判断属性是否属于原型链

### 闭包

内部函数访问外部函数变量，外部函数执行结束后变量仍保留在内存。作用：独立作用域、缓存计算结果、创建私有变量。运用：防抖/节流、模拟块级作用域、私有变量。

### 事件流

- 捕获阶段：document → 目标元素（不具体→具体）
- 目标阶段：事件在目标元素处理
- 冒泡阶段：目标元素 → document（具体→不具体）
- `addEventListener(event, handler, useCapture)`：useCapture=true 捕获阶段执行
- 事件代理：利用冒泡，将子元素事件委托给父元素，节省内存、支持动态元素

### 事件循环

- 同步代码 → 主线程执行
- 微任务清空：Promise.then / process.nextTick / MutationObserver
- 宏任务取出第一个：setTimeout / setInterval / I/O
- 循环往复

### 数据类型检测

- typeof：数组/对象/null 判断为 object
- instanceof：检测构造函数的 prototype 是否在原型链上
- Object.prototype.toString：最准确

## 关联

- [[wiki/sources/js-interview-high-frequency]] — JS 高频面试题
- [[wiki/sources/js-handwriting-exercises]] — 手写题专题
- [[wiki/sources/js-closure-scope-async-output]] — 闭包/作用域/异步题
- [[wiki/topics/interview-prep]] — 面试准备
