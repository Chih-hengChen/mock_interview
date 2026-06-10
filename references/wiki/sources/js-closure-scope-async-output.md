---
type: source
title: 闭包、作用域与异步操作代码输出题
date: 2026-05-02
tags: [interview, JavaScript, closure, scope, async, var-let]
source_count: 1
---

# 闭包、作用域与异步操作代码输出题

## 来源

[[raw/archive/interview/闭包、作用域与异步操作代码输出题（更低频）]]

## 核心内容

5 道代码输出题，考查 var/let 作用域差异、闭包与循环、setTimeout 异步行为、this 在闭包中的问题。

## 关键要点

### 题目模式
1. **var vs let 在循环中**：var 函数作用域（共享 i），let 块级作用域（每次循环新 a）
2. **闭包与 var 循环**：所有闭包共享同一个 i → 输出都是最终值。解决：用 let
3. **setTimeout + var**：异步回调在循环后执行，捕获的是最终的 i
4. **闭包 + 异步**：setTimeout 回调中 push(i) → 都是最终值
5. **this 在闭包中**：setTimeout 普通函数回调 this→全局（NaN），箭头函数继承外层 this

### 核心考点
- var 是函数作用域，let/const 是块级作用域
- 闭包捕获变量引用，不是值
- setTimeout 回调在同步代码执行完后才执行
- 箭头函数解决 this 丢失问题

## 关联

- [[wiki/sources/js-interview-high-frequency]] — JS 高频面试题
- [[wiki/sources/js-this-keyword-questions]] — this 指向题
- [[wiki/sources/js-code-output-questions]] — 代码输出题
- [[wiki/topics/interview-prep]] — 面试准备
