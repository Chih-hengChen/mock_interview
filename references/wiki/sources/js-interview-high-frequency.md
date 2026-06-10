---
type: source
title: JS 面试高频问题（2026 重新分析面经版）
date: 2026-05-02
tags: [interview, JavaScript, event-loop, Promise, closure, prototype]
source_count: 1
---

# JS 面试高频问题

## 来源

[[raw/archive/interview/JS 面试高频问题（2026重新分析面经版）]]

## 核心内容

按面经出现频率分四梯队的 JS 面试题，从极高频到中频，附带手写题和场景题。

## 关键要点

### 第一梯队（极高频）
1. **事件循环**：同步→微任务→宏任务→渲染→循环。微任务：Promise.then/MutationObserver/queueMicrotask；宏任务：setTimeout/setInterval/I/O/UI渲染
2. **Promise 状态**：pending→fulfilled/rejected，不可逆。then 返回新 Promise：return value→fulfilled，return promise→跟随，throw→rejected
3. **async/await**：Promise 语法糖，await 后代码进微任务队列
4. **数据类型**：7 原始（number/string/boolean/null/undefined/symbol/bigint）+ object。栈存原始，堆存引用
5. **类型判断**：typeof（基础类型，null 是 bug）→ instanceof（原型链）→ Object.prototype.toString（最准确）
6. **原型链**：实例→prototype→Object.prototype→null。继承：寄生组合继承（推荐）/ class extends
7. **闭包**：函数+词法作用域。应用：数据私有化、柯里化、模块封装。问题：内存泄漏（置 null 解决）
8. **var/let/const**：var 函数作用域+提升，let/const 块级作用域+TDZ，const 引用不可变
9. **箭头函数**：无自己的 this（继承外层）、无 arguments、不能 new、无 prototype

### 第二梯队（高频）
- JS 单线程原因（避免 DOM 冲突+简化模型）→ 异步演进：回调→Promise→Generator→async/await
- Promise.all/race/allSettled/any 区别
- new 过程：创建空对象→原型指向→执行构造函数→判断返回值
- call/apply/bind：call/apply 立即执行（参数形式不同），bind 返回新函数
- this 优先级：new > 显式 > 隐式 > 默认 > 箭头函数
- 深拷贝：JSON（缺陷多）→ structuredClone（不支持函数）→ 递归（WeakMap 处理循环引用）
- 垃圾回收：V8 分代（新生代 Scavenge + 老生代 Mark-Compact），增量标记/惰性清理/并发标记
- 栈和堆：栈存基本类型+调用帧（快、小、自动释放），堆存引用类型（慢、大、GC 管理）

### 面试频率统计
事件循环 10+ > Promise 10+ > 数据类型 8+ > 原型链 7+ > var/let/const 6+ > 箭头函数 5+ > call/apply/bind 5+ > 数组方法 5+ > 深拷贝 4+ > new 4+ > 垃圾回收 3+

## 关联

- [[wiki/sources/frontend-eight-topics-guide]] — 八股文合集
- [[wiki/sources/js-handwriting-exercises]] — 手写题专题
- [[wiki/sources/js-code-output-questions]] — 代码输出题
- [[wiki/topics/interview-prep]] — 面试准备
