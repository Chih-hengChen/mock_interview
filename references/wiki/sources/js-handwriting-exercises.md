---
type: source
title: 手写题专题
date: 2026-05-02
tags: [interview, JavaScript, hand-writing, async, design-pattern]
source_count: 1
---

# 手写题专题

## 来源

[[raw/archive/interview/手写题]]

## 核心内容

JS 手写题模板集合，涵盖异步控制、基础 API 实现、设计模式等。

## 关键要点

### 异步手写题模板
1. **顺序执行（串行队列）**：TaskQueue + async/await + 链式调用（返回 this）
2. **并发限制**：LimitRequest，running 计数器 + 队列 + finally 触发下一个
3. **请求重试**：递归 + setTimeout + 计数器，maxAttempts 控制次数
4. **高级组合（Scheduler）**：并发限制 + 重试 + 队列，attempt 递归重试

### 基础手写题
- **防抖 debounce**：clearTimeout + setTimeout，immediate 参数支持立即执行
- **节流 throttle**：时间戳版（首次立即执行）/ 定时器版（最后也执行）
- **new**：Object.create(fn.prototype) + fn.call(obj, ...args) + 判断返回值
- **深拷贝**：递归 + WeakMap 处理循环引用 + 处理 Date/RegExp/Map/Set
- **instanceof**：遍历 left 的原型链，与 right.prototype 比较
- **flat**：递归 + depth 控制深度
- **call**：Symbol 临时属性 + thisArg + delete
- **函数柯里化**：args.length >= fn.length 时执行，否则返回新函数
- **Promise.all**：计数器 + forEach + Promise.resolve 包装
- **数组 map/filter/reduce**：手写实现
- **发布订阅 EventEmitter**：on/off/emit + events 对象
- **URL 解析**：split("&") + split("=") + decodeURIComponent
- **数组转树**：递归 O(n²) / Map O(n) 两次遍历
- **对象比较**：递归 + Object.keys 长度比较
- **异步并发数限制**：Promise.race + doingTasks 计数
- **大数加法**：双指针从末尾遍历 + 进位

### React 手写
- **useDebounce**：useRef 存 timer + clearTimeout
- **useTimer**：useState + useEffect + setInterval
- **useHttp**：useState 状态 + useRef 错误计数 + useCallback 请求 + 缓存

## 关联

- [[wiki/sources/js-interview-high-frequency]] — JS 高频面试题
- [[wiki/sources/js-code-output-questions]] — 代码输出题
- [[wiki/topics/interview-prep]] — 面试准备
