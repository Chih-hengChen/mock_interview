---
type: topic
title: 浏览器原理
date: 2026-05-03
tags: [browser, rendering, V8, Event-Loop, HTTP, performance, security]
---

# 浏览器原理

综合浏览器从架构到渲染到网络的完整知识体系，覆盖 6 大模块。

## 知识地图

```
浏览器架构（多进程）
  ├─ 渲染进程
  │   ├─ JS 执行（V8：解释→JIT→GC）
  │   ├─ 事件循环（宏任务→微任务→渲染）
  │   └─ 渲染管线（DOM→CSSOM→Layout→Paint→Composite）
  ├─ 网络进程
  │   ├─ TCP/IP（可靠传输）
  │   └─ HTTP（1.1→2→3 演进）
  └─ GPU 进程（合成层）
```

## 面试高频考点

### 架构层
- Chrome 为什么是多进程？站点隔离的意义
- 从输入 URL 到页面展示的完整链路

### 执行层
- Event Loop 的宏任务/微任务执行顺序
- V8 垃圾回收：新生代 Scavenge vs 老生代标记-清除
- 闭包的内存模型：变量存堆，不随函数销毁

### 渲染层
- DOM 构建过程：字节→字符→Token→Node→DOM
- CSS 阻塞渲染、JS 阻塞 DOM 解析的完整阻塞链
- 合成层优化：will-change、transform 触发 GPU 加速
- 回流（Layout）vs 重绘（Paint）vs 合成（Composite）

### 网络层
- HTTP/2 多路复用 vs HTTP/1.1 管线化
- HTTP/3 为什么换 UDP（QUIC 解决 TCP 队头阻塞）
- HTTPS 握手流程：非对称交换密钥→对称加密传输

### 安全层
- XSS 三种类型与防御手段
- CSRF vs XSS 的核心区别
- 同源策略与 CORS 预检机制

## 易错点（来自 🔴 标记）

1. TCP 可靠性≠只靠重传，还有序号、校验和、滑动窗口
2. 文本 Token 不入 Token 栈，只有开始标签 Token 入栈
3. 全局执行上下文生命周期 = 页面生命周期
4. 对象属性 ≠ 作用域变量，对象字面量不创建执行上下文
5. await 右侧同步求值，不是整体异步
6. 虚拟 DOM 不是银弹，大量节点时 Diff 本身有开销
7. HTTP/2 在 2% 丢包时反降效，因为 TCP 层队头阻塞未解
8. HttpOnly 防 XSS 窃取 Cookie 但不防 CSRF

## 关联

- [[wiki/sources/browser-principles-complete-guide]] — 完整复习手册（6 模块 30+ 章）
- [[wiki/sources/browser-rendering-performance]] — 早期渲染性能源文档
- [[wiki/entities/V8]] — V8 引擎实体
- [[wiki/entities/Event-Loop]] — 事件循环实体
- [[wiki/entities/TCP-IP]] — TCP/IP 协议实体
- [[wiki/entities/HTTP]] — HTTP 协议实体
- [[wiki/topics/react-rendering]] — React 渲染机制
- [[wiki/topics/interview-prep]] — 面试准备总览
