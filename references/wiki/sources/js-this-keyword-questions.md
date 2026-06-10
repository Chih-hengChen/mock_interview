---
type: source
title: 高频 this 指向面试题
date: 2026-05-02
tags: [interview, JavaScript, this, arrow-function, bind]
source_count: 1
---

# 高频 this 指向面试题

## 来源

[[raw/archive/interview/高频 this 指向面试题]]

## 核心内容

17 道 this 指向代码输出题，覆盖普通函数/箭头函数/构造函数/setTimeout/解构/嵌套/事件回调/Promise 等场景。

## 关键要点

### 核心规则
- **普通函数 this**：由调用方式决定（对象方法→对象，独立调用→全局/undefined）
- **箭头函数 this**：定义时继承外层，不可被 call/apply/bind 改变
- **构造函数 this**：指向新创建的实例，箭头函数保证始终指向实例
- **解构赋值**：方法解构后变成独立调用，this 丢失
- **setTimeout 回调**：普通函数→全局，箭头函数→继承外层
- **事件回调**：普通函数→触发元素，箭头函数→外层作用域
- **bind 优先级**：bind 只生效一次，后续 bind 无效
- **嵌套函数**：普通函数内部的普通函数 this→全局，箭头函数继承外层

### 高频陷阱题
- 对象方法解构后 this 丢失 → 用 bind 或箭头函数
- 嵌套对象方法调用 → this 指向最近的调用者
- 类属性箭头函数 → 解构后 this 仍指向实例
- Promise/async 回调中 this → 继承 async 函数的调用 this

## 关联

- [[wiki/sources/js-interview-high-frequency]] — JS 高频面试题
- [[wiki/sources/js-code-output-questions]] — 代码输出题
- [[wiki/topics/interview-prep]] — 面试准备
