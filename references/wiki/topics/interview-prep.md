---
type: topic
title: 面试准备
date: 2026-05-02
tags: [interview, career, frontend, AI]
---

# 面试准备

## 概述

面试准备的综合指南，包含 AI 面试知识、前端八股文、简历策略、表达技巧。

## AI 面试优先级

RAG（最高）> Agent > 前端 AI > Transformer > AI Coding > MCP/Skill

## 前端面试高频考点

### 必背清单
- **JS**：闭包、原型链、事件循环、Promise、this 指向、深浅拷贝、ES6+
- **CSS**：BFC、flex 布局、居中方案、响应式、移动端 1px、选择器优先级、盒模型
- **TypeScript**：extends 四种用法、泛型约束、类型守卫、interface vs type、any vs unknown
- **React**：Fiber 原理（双缓存/时间切片/Lanes）、Hooks 链表存储、useState/useEffect 实现原理、Diff 算法（同层比较/key）、事件委托（根节点）、合成事件、HOC vs Hooks、Redux 三原则、自动批处理、startTransition
- **Vue**：响应式原理（Vue2 defineProperty vs Vue3 Proxy）、Diff 算法（双端比较+LIS）、生命周期（父子顺序）、Composition API、Pinia
- **HTTP**：HTTP/2 特性、HTTPS 握手、缓存策略（强缓存+协商缓存）、TCP 三次握手/四次挥手、HTTP/3 QUIC
- **HTML**：语义化、script defer/async 区别、meta 标签、行内/块级元素
- **工程化**：Vite 原理（ESM/预构建/HMR）、Webpack 流程、Loader vs Plugin、Tree Shaking、Module Federation、Babel 三阶段
- **浏览器**：渲染流程、回流重绘、V8 垃圾回收、进程线程模型
- **安全**：XSS/CSRF 防御、JWT、CSP

### JS 高频考点（按面经频率排序）

**第一梯队（极高频，10+ 次）**
- **事件循环**：同步→微任务→宏任务→渲染→循环。微任务：Promise.then/MutationObserver/queueMicrotask；宏任务：setTimeout/setInterval/I/O
- **Promise**：pending→fulfilled/rejected 不可逆。then 返回新 Promise：return value→fulfilled，throw→rejected
- **async/await**：Promise 语法糖，await 后代码进微任务队列
- **数据类型**：7 原始 + object。typeof/instanceof/Object.prototype.toString 判断方式

**第二梯队（高频，5-10 次）**
- **原型链**：实例→prototype→Object.prototype→null。推荐寄生组合继承
- **闭包**：函数+词法作用域。数据私有化、柯里化、模块封装。注意内存泄漏
- **var/let/const**：var 函数作用域+提升，let/const 块级作用域+TDZ
- **箭头函数**：无自己的 this、无 arguments、不能 new、无 prototype
- **this 优先级**：new > 显式 > 隐式 > 默认 > 箭头函数
- **call/apply/bind**：call/apply 立即执行，bind 返回新函数

**代码输出题核心模式**
- 事件循环题：同步→微任务→宏任务，嵌套的 setTimeout/Promise 逐层分析
- this 指向题：对象方法调用 vs 独立调用 vs bind/new vs 箭头函数
- 闭包题：var 共享 i vs let 块级作用域，闭包捕获引用不是值

### 手写题高频
防抖/节流、深浅拷贝、Promise.all、new、instanceof、flat、call/apply/bind、函数柯里化、数组转树、发布订阅 EventEmitter、虚拟列表

**异步手写模板**
- 顺序执行（串行队列）：TaskQueue + async/await + 链式调用
- 并发限制：running 计数器 + 队列 + finally 触发下一个
- 请求重试：递归 + setTimeout + 计数器
- 高级 Scheduler：并发限制 + 重试 + 队列

### 场景题
白板写组件（轮播图、红绿灯、Input 封装）、长列表渲染、useHttp Hook

### CSS 高频考点
- **布局**：两栏/三栏布局（flex 优先）、水平垂直居中（flex/absolute+transform/grid）
- **BFC**：overflow/flex/absolute 触发。解决 margin 重叠、清除浮动、自适应布局
- **响应式**：媒体查询（min-width 移动优先）、vw/vh 适配（推荐）、rem 适配
- **性能**：重排重绘（transform 代替位置属性）、content-visibility 延迟渲染
- **手写**：三角形（border transparent）、Loading 动画、0.5px 边框、文本省略

### 计算机网络高频考点
- **HTTP 版本**：1.1 持久连接+管道化 → 2.0 多路复用+二进制+头压缩 → 3.0 QUIC 彻底解决队头阻塞
- **HTTPS**：混合加密（非对称交换密钥+对称传输）、数字证书+签名、TLS 四次握手
- **TCP**：三次握手确认收发能力、四次挥手双向释放（TIME_WAIT 2MSL）、拥塞控制四阶段
- **缓存**：强缓存（Cache-Control max-age）→ 协商缓存（Etag/304）
- **跨域**：简单请求直接发、复杂请求 OPTIONS preflight

### Vue 高频考点

**响应式原理**
- Vue 2：Object.defineProperty 属性级劫持，getter 收集依赖（Dep），setter 触发 watcher。无法检测新增/删除属性，数组需重写 7 个变异方法
- Vue 3：Proxy 对象级代理，track/trigger 机制，天然支持属性增删和数组索引，按需代理性能更优

**Vue 2 vs Vue 3 核心差异**
- 响应式：defineProperty → Proxy
- API：Options API → Composition API（setup + ref/reactive/computed/watch）
- 编译优化：静态提升、PatchFlag、Block Tree、Tree-shaking
- 新特性：Fragment、Teleport、Suspense、多 v-model

**Diff 算法**
- Vue 2：双端比较（head-tail 双指针），O(n²)
- Vue 3：双端比较 + LIS（最长递增子序列）优化，O(n log n)
- 关键优化：PatchFlag 标记动态节点、Block Tree 分组、静态提升跳过 diff

**生命周期**
- 创建：beforeCreate → created（Vue 3 用 setup 替代）
- 挂载：beforeMount → mounted（子组件先 mounted）
- 更新：beforeUpdate → updated
- 销毁：beforeDestroy → destroyed（Vue 3 为 beforeUnmount → unmounted）
- 父子顺序：创建父→子，挂载子→父，销毁父→子

**Computed vs Watch**
- computed：派生状态，有缓存（_dirty 标记），懒计算
- watch：副作用，无缓存，支持 deep/immediate/异步

**组件通信**
- 父子：props / $emit
- 跨层：provide/inject
- 全局：Pinia（推荐）/ Vuex
- 兄弟：事件总线（mitt）或父组件中转

**Vue Router**
- hash 模式（hashchange）vs history 模式（pushState/replaceState）
- 导航守卫：全局（beforeEach/afterEach）、路由独享（beforeEnter）、组件内（beforeRouteEnter/Leave）

**Vuex/Pinia**
- Vuex：state → mutations（同步）→ actions（异步）→ getters
- Pinia：去除 mutation，action 直接修改 state，更简洁，推荐 Vue 3

**nextTick**
- Vue DOM 更新异步批量，nextTick 返回 Promise，在 DOM patch 后、浏览器 repaint 前执行
- 流程：数据变化 → queueJob → 微任务 flushJobs → patch → nextTick 回调

**性能优化**
- 组件懒加载、路由懒加载
- v-once/v-memo 缓存静态内容
- Object.freeze 冻结非响应式数据
- 虚拟列表处理大列表
- key 不用索引（除非列表固定）

### 工程化高频考点

**Vite 核心原理**
- 开发阶段：原生 ESM + 不打包 + 依赖预构建（esbuild，快 10-100x）+ 按需编译
- HMR：ModuleGraph 追踪 + WebSocket 通知 + ESM 模块粒度更新
- 生产构建：Rollup（tree-shaking + scope hoisting + 代码拆分）
- 环境变量：.env + import.meta.env，需 VITE_ 前缀

**Webpack 核心**
- 构建流程：初始化 → Compiler → 入口 → Loader 编译 → 递归依赖 → Chunk → Plugin
- Loader vs Plugin：Loader 转换文件（module.rules），Plugin 扩展功能（apply + 钩子）
- HMR：dev-server + WebSocket + watch 模式 → 局部刷新
- 性能优化：include/exclude、cache-loader、HappyPack 多线程、按需加载、Tree Shaking、SplitChunks

**Tree Shaking**
- 本质：ESM 静态分析 + DCE（Dead Code Elimination）
- 前提：ESM 格式 + sideEffects: false + 生产模式
- CommonJS 的 require() 是动态的，无法 tree shaking

**模块化规范**
- ESM：编译时静态加载，import/export，值的引用，支持 tree-shaking
- CJS：运行时同步加载，require/module.exports，值的拷贝
- AMD：浏览器端异步加载（RequireJS）；UMD：兼容 CJS+AMD+全局

**Webpack 5 新特性**
- Module Federation：跨应用模块共享，独立开发部署
- 持久化缓存：内置缓存，重复构建更快

### 浏览器/性能高频考点

**渲染管线**
- 解析 → DOM/CSSOM → Render Tree → Layout（回流）→ Paint（重绘）→ Composite（合成）
- 代价排序：reflow > repaint > composite-only
- 优化动画用 transform/opacity（composite-only），避免 left/top/width/height

**Event Loop**
- 宏任务：script/setTimeout/setInterval/I/O/postMessage
- 微任务：Promise.then/MutationObserver/process.nextTick
- 顺序：宏任务 → 清空微任务 → UI 渲染 → 下一个宏任务
- requestAnimationFrame 既不是宏任务也不是微任务，在渲染阶段执行

**浏览器多进程架构**
- 主进程（UI/资源管理）、渲染进程（每 Tab 一个）、GPU 进程、网络进程、插件进程
- 沙箱限制渲染进程权限，IPC 代理访问系统资源

**回流优化**
- 批量读写分离避免 layout thrashing
- contain 限制布局影响范围
- will-change 提示浏览器（慎用）
- 虚拟列表减少 DOM 节点

**SSR/SSG/ISR**
- SSR：服务端每次请求生成 HTML，首屏快、SEO 好、服务器压力大
- SSG：构建时生成静态 HTML，最快、CDN 部署、内容不实时
- ISR：SSG + 增量更新，revalidate 控制刷新频率
- 水合：SSR HTML → 客户端 JS 绑定事件状态，React 18 支持流式/渐进水合

### AI 高频考点

**Agent 核心概念**
- Agent = 模型 + 工具 + 上下文 + 执行策略
- 五层：模型层（推理）→ 工具层（搜索/HTTP/代码执行）→ 记忆/上下文层 → 规划/执行层 → 观测/安全层
- Agent vs AI 应用：Agent 更强调有目标、可调用工具、自主决定下一步

**SSE 流式输出**
- 为什么用 SSE：AI 文本生成是 server push 场景，SSE 基于 HTTP 单向推送，比 WebSocket 更轻量
- 实现：后端调模型流式接口 → chunk 读取 → 包装 SSE；前端 fetch + ReadableStream / EventSource → TextDecoder → SSE 解析
- chunk 不一定是完整 JSON，需按 SSE 消息边界拆分后再 parse
- 中断：fetch 用 AbortController，EventSource 用 close()

**RAG 原理**
- 离线建库：导入 → 解析 → 清洗 → 分块 → embedding → 向量库
- 在线问答：用户输入 → query 向量化 → 检索 chunk → 组装 prompt → 模型生成 → 答案+引用
- 难点：文档解析质量、切片策略、检索质量
- 局限：检索错→生成错、分块丢上下文、长文档窗口限制

**MCP 协议**
- 让模型标准化访问外部工具和上下文的接口/协议
- 解决：工具怎么接、上下文怎么暴露、调用方式怎么标准化

**Tool vs Skill**
- Tool：具体能力单元（搜索/发请求/查数据库）— "能做什么"
- Skill：程序性知识/SOP，组合使用工具的方法 — "怎么做事"
- Skill ≈ Prompt + 场景定义 + 结构化输出 + 约束 + 复用方式

**AI Coding**
- AI 占比：整体编码/调试/方案验证 30%-40%，核心架构/技术选型/业务逻辑自己主导
- 四层 review：功能需求 → 现有代码风格 → 复杂度合理性 → 性能/边界/类型/异常风险
- Prompt 三层：角色层 → 任务层 → 约束层。确定性任务重约束，探索性任务重引导

**答题框架**
- 标准结构：背景 → 目标 → 方案 → 实现 → 难点 → 权衡 → 扩展
- 万能保命句："这个点我更偏工程实现角度理解"、"区分'做过'和'了解过'"

## 简历四大弱点应对

| 弱点 | 策略 |
|------|------|
| 履历时间线异常 | "已转正+架构调整"，客观不抱怨 |
| 强行包装全栈 | "大前端+Node.js BFF层" |
| 技术栈大杂烩 | 三层：精通→熟练→了解 |
| 业务价值模糊 | STAR 法则 + 工程数据量化 |

## 表达能力核心原则

**根因：做事关注结果不关注过程。**

### 度量习惯
每个 PR 写三行：Before → After → Impact

### 去虚向实
- 具体 > 抽象
- 讲清楚**为什么快**，不只是**快了多少**

### 表达框架
名词（技术/数据）→ 动词（做了什么）→ 形容词（评价，能删就删）

### 自检口诀
> 有名字吗？有数字吗？有原因吗？三个都有就是好答案。

## 杀手锏技术方向

- React 渲染机制（Fiber 调度底层）
- 微前端架构（Wujie 选型 + 填坑）

## 关联

- [[wiki/topics/react-rendering]]
- [[wiki/topics/micro-frontend]]
- [[wiki/topics/career-planning]]
- [[wiki/sources/ai-interview-qa]]
- [[wiki/sources/frontend-ai-interview-guide-2026]]
- [[wiki/sources/frontend-eight-topics-guide]]
- [[wiki/sources/interview-high-priority-overview]]
- [[wiki/sources/resume-review-conversation]]
- [[wiki/sources/interview-skills-reflection]]
- [[wiki/sources/js-interview-high-frequency]]
- [[wiki/sources/js-handwriting-exercises]]
- [[wiki/sources/js-this-keyword-questions]]
- [[wiki/sources/js-closure-scope-async-output]]
- [[wiki/sources/js-code-output-questions]]
- [[wiki/sources/css-interview-guide]]
- [[wiki/sources/css-handwriting-exercises]]
- [[wiki/sources/ts-interview-high-frequency]]
- [[wiki/sources/computer-network-interview]]
- [[wiki/sources/html-interview-basics]]
- [[wiki/sources/babel-ts-type-checking]]
- [[wiki/sources/react-principles-interview]]
- [[wiki/sources/react-interview-qa-complete]]
- [[wiki/sources/react-handwriting-scenarios]]
- [[wiki/sources/react-project-experience]]
- [[wiki/sources/vue-principles-interview]]
- [[wiki/sources/vue-lifecycle-deep-dive]]
- [[wiki/sources/vue-diff-algorithm-comparison]]
- [[wiki/sources/frontend-engineering-build-tools]]
- [[wiki/sources/babel-transpiler-compilation]]
- [[wiki/sources/browser-rendering-performance]]
- [[wiki/sources/ssr-ssg-hydration]]
- [[wiki/sources/ai-interview-agent-sse-rag]]
- [[wiki/sources/ai-skill-design-guide]]
- [[wiki/sources/meituan-frontend-interview]]
- [[wiki/sources/bytedance-frontend-interview]]
- [[wiki/sources/js-fundamentals-notes]]
- [[wiki/sources/frontend-scenario-questions]]
- [[wiki/sources/component-design-methodology]]
- [[wiki/sources/admin-system-project-guide]]
- [[wiki/sources/problem-solving-narratives]]
- [[wiki/entities/Transformer]]
- [[wiki/entities/Function-Calling]]
