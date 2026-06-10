---
type: source
title: 浏览器原理完整复习手册
date: 2026-05-03
tags: [interview, browser, V8, Event-Loop, HTTP, security, rendering, performance]
source_count: 40
---

# 浏览器原理完整复习手册

## 来源

- [[raw/archive/browser/浏览器原理-完整复习手册]]（主文档，6 大模块 30+ 章）
- [[raw/archive/browser/browser-principles_modern-web-architecture]]（主题块：现代 Web 架构）
- [[raw/archive/browser/browser-principles_performance-optimization]]（主题块：性能优化实战）
- [[raw/archive/browser/browser-principles_render-pipeline-deep]]（主题块：渲染管线深度）

详细原文（含图片）：
- [[raw/archive/browser/宏观视角上的浏览器]]（6 篇：Chrome 架构/TCP/HTTP 请求/导航/渲染上下/下）
- [[raw/archive/browser/V8工作原理]]（3 篇：栈堆/垃圾回收/编译器解析器）
- [[raw/archive/browser/浏览器中的JavaScript执行机制]]（5 篇：变量提升/调用栈/块级作用域/作用域链闭包/this）
- [[raw/archive/browser/浏览器中的页面循环系统]]（6 篇：消息队列/setTimeout/XHR/宏微任务/Promise/async-await）
- [[raw/archive/browser/浏览器中的页面]]（8 篇：性能分析/DOM/CSS 白屏/分层合成/页面性能/虚拟DOM/PWA/WebComponent）
- [[raw/archive/browser/浏览器中的网络]]（8 篇：HTTP1/2/3/同源策略/XSS/CSRF/沙盒/HTTPS）

补充已有源文档：[[wiki/sources/browser-rendering-performance]]（早期 3 篇资料的摘要）

## 六大模块概览

### 模块一：宏观视角上的浏览器
- **Chrome 多进程架构**：Browser → Renderer → GPU → Network → Plugin，站点隔离
- **TCP 可靠传输**：三次握手/四次挥手/滑动窗口/重传机制
- **HTTP 请求流程**：DNS → TCP → HTTP → 缓存（强缓存/协商缓存）
- **导航流程**：URL → DNS → TCP → HTTP → 响应 → 渲染
- **渲染流程**：HTML → DOM → CSSOM → Layout → Paint → Composite

### 模块二：JS 执行机制
- **变量提升**：var 声明提升到作用域顶部，let/const 暂时性死区（TDZ）
- **调用栈**：最大栈深度限制，递归溢出
- **块级作用域**：let/const 块级绑定，var 函数作用域泄漏
- **作用域链和闭包**：词法作用域 + 闭包捕获外部变量引用
- **this**：默认/隐式/显式/new 绑定，箭头函数继承外层 this

### 模块三：V8 工作原理
- **栈与堆**：原始类型存栈，引用类型存堆，闭包变量也存堆
- **垃圾回收**：新生代 Scavenge（Eden + Survivor）、老生代标记-清除/整理、增量标记
- **编译管线**：Parser → AST → Ignition（解释执行）→ TurboFan（JIT 热点优化）

### 模块四：页面循环系统
- **消息队列 + 事件循环**：主线程循环取宏任务，每个宏任务后清空微任务队列
- **宏任务 vs 微任务**：setTimeout/Promise/MutationObserver 优先级
- **Promise**：then 链式调用、值穿透、错误冒泡
- **async/await**：await 右侧同步求值，整体包裹为 Promise

### 模块五：浏览器中的页面
- **Chrome 性能分析**：Performance 面板、关键时间线（FP/FCP/LCP）
- **DOM 树构建**：HTML Parser 字节→字符→Token→Node→DOM，JS 阻塞 DOM 解析
- **CSS 与白屏时间**：CSS 阻塞渲染，JS 等待 CSSOM
- **分层与合成**：CSS 动画触发合成层，will-change 提升层
- **性能优化**：加载阶段三维模型（关键资源数/关键字节数/关键路径长度）
- **虚拟 DOM**：Diff 算法最小化 DOM 操作，但非银弹
- **PWA**：Service Worker + Cache API 离线能力
- **WebComponent**：Custom Element + Shadow DOM + Template

### 模块六：网络与安全
- **HTTP/1.1**：持久连接、管线化（队头阻塞）
- **HTTP/2**：多路复用、头部压缩（HPACK）、服务器推送、2% 丢包时反降效
- **HTTP/3**：QUIC（UDP）+ 0-RTT + 流独立性
- **同源策略**：协议+域名+端口，CORS 跨域方案
- **XSS**：存储型/反射型/DOM 型，防御：转义+CSP+HttpOnly
- **CSRF**：伪造请求，防御：Token+SameSite+Referer
- **安全沙箱**：进程级隔离，限制渲染进程系统能力
- **HTTPS**：TLS 握手、对称+非对称加密、证书链验证

## 高频错误知识点（22 个 🔴 标记）

TCP 可靠性保证细节、Token 栈规则（文本 Token 不入栈）、全局执行上下文生命周期、对象属性 vs 作用域变量、新生代/老生代回收算法、JIT 编译流程、await 同步求值语义、JS/CSS 阻塞链完整版、强制同步布局 vs 布局抖动、Shadow DOM 隔离范围、HTTP/2 管线化队头阻塞、QUIC 流独立性、XSS vs CSRF 核心区别、对称加密密钥分发问题。

## 关联

- [[wiki/sources/browser-rendering-performance]] — 早期浏览器渲染性能源文档
- [[wiki/entities/V8]] — V8 引擎
- [[wiki/entities/Event-Loop]] — 事件循环
- [[wiki/entities/TCP-IP]] — TCP/IP 协议
- [[wiki/entities/HTTP]] — HTTP 协议
- [[wiki/topics/browser-principles]] — 浏览器原理综合主题
