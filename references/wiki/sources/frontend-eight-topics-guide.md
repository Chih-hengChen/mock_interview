---
type: source
title: 八股文合集（选自秋招真题、面试前自查）
date: 2026-05-02
tags: [interview, frontend, JavaScript, CSS, React, Vue, HTTP, webpack]
source_count: 1
---

# 八股文合集

## 来源

[[raw/archive/interview/八股文合集（选自秋招真题、面试前自查）]]

## 核心内容

来自大厂 30+ 面试的真实面经整理，覆盖面极广的前端八股文合集。格式为面试真题 + 标准答案模式。

## 关键要点

### JavaScript 核心
- 数据类型：7 基本（Undefined/Null/Boolean/Number/String/Symbol/BigInt）+ Object
- 闭包：延伸变量作用域、保持变量在内存中；缺陷：常驻内存、可能内存泄漏
- 原型链：`__proto__` 沿链查找，直到 Object.prototype
- 事件循环：同步→微任务（Promise/process.nextTick）→宏任务（setTimeout/setInterval）
- ES6+：let/const、箭头函数、Promise、解构赋值、展开运算符、class、Generator
- 深浅拷贝：JSON.parse(JSON.stringify()) 的 6 大缺陷（Date/RegExp/function/undefined/NaN/循环引用）
- this 指向：箭头函数继承外层 this，不具有自己的 this
- bind/call/apply：call/apply 立即调用，bind 返回新函数；apply 传数组

### CSS 核心
- BFC：隔离容器，触发条件（float/absolute/inline-block/overflow≠visible/flex 子项）
- 垂直居中：flex+align-items / absolute+transform / table-cell+vertical-align
- 响应式：媒体查询/rem/百分比/vwvh
- 移动端 1px：transform: scaleY(0.5) + 伪元素
- CSS 方案：原生 CSS（BEM）→ CSS Modules → CSS-in-JS，各有适用场景

### React 核心
- Fiber：增量渲染、可中断与恢复、优先级调度；基于 requestIdleCallback polyfill
- Hooks：useState（状态）、useEffect（副作用）、useMemo（缓存值）、useCallback（缓存函数）、useRef（持久引用）
- Hooks 不能在分支语句中使用：必须按相同顺序调用
- React.memo vs useMemo：前者是 HOC 防重渲染，后者是 Hook 缓存计算
- 不可变数据：性能优化、跟踪变化、数据稳定性
- setState：React 18 后默认所有操作批处理（异步），flushSync 可同步
- 合成事件：17+ 事件委托移到 root 节点，原生事件先执行，合成事件后冒泡

### Vue 核心
- 响应式原理：观察者模式 + 发布-订阅思想；Vue2 用 Object.defineProperty，Vue3 用 Proxy+Reflect
- 设计模式：Dep 作为调度中心，Watcher 订阅响应式属性

### HTTP/网络
- HTTP/2：二进制协议、多路复用、数据流、头信息压缩、服务器推送
- HTTP vs HTTPS：HTTPS = SSL/TLS + HTTP，端口 443，CA 证书
- 缓存：强缓存（Cache-Control/Expires）+ 协商缓存（ETag/If-None-Match + Last-Modified/If-Modified-Since）
- TCP 三次握手 / 四次挥手；UDP 无连接、不可靠但低延迟
- 跨域：JSONP / CORS / 代理
- 同源策略：协议+域名+端口

### 工程化
- Webpack 流程：Entry→Module Resolution→Loaders→Transformation→Bundling→Code Splitting→Output→Plugins
- Loader vs Plugin：Loader 转换模块（翻译官），Plugin 扩展功能（事件流 Tapable）
- Tree Shaking：ES6 模块静态分析，移除未使用代码
- Vite vs Webpack：Vite 开发时用 ESM 原生加载，Webpack 全量打包
- pnpm：解决幽灵依赖，符号链接共享依赖，安装更快
- monorepo：多项目同一版本库，方便依赖管理和跨项目协作

### 浏览器
- 渲染流程：HTML→DOM Tree + CSS→CSSOM Tree → Render Tree → Layout → Paint → Display
- 回流 > 重绘：改变宽高/边距/DOM 触发回流；改变 color/text-decoration 触发重绘
- 进程：主进程 / GPU 进程 / 渲染进程（GUI 线程 + JS 引擎线程 + 事件触发线程 + 定时器线程 + HTTP 线程）
- V8 垃圾回收：分代（新生代 Scavenge + 老生代 Mark-Compact）；增量标记减少全停顿
- 内存泄漏：全局变量、闭包、事件监听未移除

### 安全
- XSS：注入恶意脚本；防御：输入过滤、CSP、HttpOnly Cookie
- CSRF：利用 Cookie 同源携带；防御：Token、SameSite Cookie、Referer 检查
- JWT：Header.Payload.Signature，base64 编码 + 数字签名

### 手写题
- 发布订阅 EventEmitter：on/emit/off
- 洗牌算法：Fisher-Yates shuffle
- 虚拟列表：监听滚动、计算可见区域、只渲染可见 DOM
- 红绿灯：setTimeout + setInterval 嵌套循环
- useHttp Hook：useRef 错误重试 + useEffect 缓存 + useState 状态管理

## 关联

- [[wiki/sources/frontend-ai-interview-guide-2026]] — 同批导入的 AI 面试指南
- [[wiki/sources/interview-high-priority-overview]] — 同批导入的高优总览
- [[wiki/topics/react-rendering]] — React Fiber 架构详解
- [[wiki/topics/interview-prep]] — 面试准备主题
