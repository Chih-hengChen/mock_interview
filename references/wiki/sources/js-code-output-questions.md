---
type: source
title: 前端面试之代码输出题
date: 2026-05-02
tags: [interview, JavaScript, event-loop, this, code-output]
source_count: 1
---

# 前端面试之代码输出题

## 来源

[[raw/archive/interview/前端面试之代码输出题]]

## 核心内容

高频代码输出题，主要考查事件循环和 this 指向两大题型。

## 关键要点

### 事件循环题型
- 配合吟唱事件循环原理：微任务宏任务→队列→执行顺序
- 经典模式：同步→微任务→宏任务，嵌套的 setTimeout/Promise 需逐层分析
- async/await 版本：await 后代码等价于微任务
- 嵌套 Promise + setTimeout：注意 resolve 后的 .then 是微任务

### this 指向题型
- 对象方法调用 vs 独立调用 vs bind/new 绑定 vs 箭头函数
- var 声明的全局变量是 window 属性，let 不是
- arguments[0]() 调用时 this 指向 arguments 对象
- fn.call(obj) 显式绑定优先

### 其他题型
- 闭包/作用域链：词法作用域，函数定义时确定
- 变量提升：var 提升声明，function 提升整体

## 关联

- [[wiki/sources/js-interview-high-frequency]] — JS 高频面试题
- [[wiki/sources/js-this-keyword-questions]] — this 指向题
- [[wiki/sources/js-closure-scope-async-output]] — 闭包/作用域/异步题
- [[wiki/topics/interview-prep]] — 面试准备
