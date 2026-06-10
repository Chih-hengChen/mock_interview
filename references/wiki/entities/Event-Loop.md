---
type: entity
category: technology
title: Event Loop
tags: [Event-Loop, JavaScript, async, macro-task, micro-task]
---

# Event Loop

浏览器/Node.js 的异步调度核心机制，决定 JS 代码的执行顺序。

## 核心模型

1. 主线程从**宏任务队列**取出一个任务执行
2. 执行中产生的微任务加入**微任务队列**
3. 当前宏任务完毕后，**清空整个微任务队列**
4. 微任务全部执行完，进行 UI 渲染（如果需要）
5. 回到步骤 1

## 宏任务

setTimeout / setInterval / I/O / UI 渲染 / requestAnimationFrame / script 整体

## 微任务

Promise.then/catch/finally / MutationObserver / queueMicrotask

## 关键细节

- 微任务队列**全局共享**，不属于某个宏任务
- `await` 右侧表达式**同步求值**，之后才将后续代码放入微任务
- Promise then 返回值穿透：return 值被包装为新 Promise

## 关联

- [[wiki/sources/browser-principles-complete-guide]]
- [[wiki/entities/V8]]
- [[wiki/sources/js-code-output-questions]]
- [[wiki/topics/browser-principles]]
