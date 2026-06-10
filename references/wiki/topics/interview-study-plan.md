---
type: topic
title: 前端面试 6 天冲刺计划
date: 2026-05-02
tags: [interview, study-plan, frontend]
---

# 前端面试 6 天冲刺计划

> 基于 wiki 知识库 38 个 source 页制定，6 天冲刺，每天 8 小时
> 每个知识点附 wiki 链接，点击即可跳转学习

---

## Day 1：JavaScript 核心（全天）

### 上午（4h）：理论

- [x] 事件循环机制：同步→微任务→宏任务→渲染
- [x] Promise 三种状态 + then 链 + all/race/allSettled
- [x] async/await 本质（Generator 语法糖）
- [x] 闭包：定义 + 应用场景（防抖/节流/私有变量）
- [x] 原型链：prototype → `__proto__` → Object.prototype → null
- [x] this 指向优先级：new > 显式 > 隐式 > 默认 > 箭头函数
- [x] var/let/const 区别：作用域、提升、TDZ
- [x] 数据类型检测：typeof / instanceof / Object.prototype.toString

**学习资料：**
- [[wiki/sources/js-interview-high-frequency]] — JS 高频面试题（按频率分梯队）
- [[wiki/sources/js-fundamentals-notes]] — JS 基础笔记（Proxy/Promise/原型链/闭包/事件流）

### 下午（4h）：手写 + 输出题

- [x] 防抖函数手写（闭包 + setTimeout）
- [x] 节流函数手写（时间戳/定时器两种）
- [x] 深拷贝手写（递归 + 循环引用 + WeakMap）
- [x] 手写 new / instanceof / call / apply / bind
- [x] 手写 Promise.all + EventEmitter
- [x] 事件循环输出题 5 道
- [x] this 指向输出题 5 道
- [x] 闭包输出题 3 道（var vs let）

**学习资料：**
- [[wiki/sources/js-handwriting-exercises]] — 手写题专题（防抖/节流/深拷贝/Promise.all/EventEmitter）
- [[wiki/sources/js-code-output-questions]] — 代码输出题模式（事件循环+this 两大题型）
- [[wiki/sources/js-this-keyword-questions]] — 17 道 this 指向输出题
- [[wiki/sources/js-closure-scope-async-output]] — 闭包/作用域/异步输出题

---

## Day 2：React + Vue（全天）

### 上午（4h）：React 原理 + 场景

- [x] Fiber 架构：双缓存、时间切片、Lane 调度
- [x] Hooks 链表存储：为什么不能条件调用
- [x] useState / useEffect 实现原理
- [x] Diff 策略：同层比较、key 的作用
- [x] 事件委托：根节点绑定、合成事件
- [x] Redux 三原则 + 自动批处理 + startTransition

**学习资料：**
- [[wiki/sources/react-principles-interview]] — React 原理深度（Hooks 链表/Fiber/Diff/事件委托/Redux）
- [[wiki/sources/react-interview-qa-complete]] — React 八股问题清单 120+ 题

### 下午（4h）：Vue 原理 + React 手写

- [ ] Vue 2 响应式：defineProperty + Dep + Watcher
- [ ] Vue 3 响应式：Proxy + track/trigger
- [ ] Vue 2 vs Vue 3 Diff：双端比较 vs LIS
- [ ] 生命周期：四阶段 + 父子执行顺序
- [ ] Computed vs Watch / Pinia vs Vuex / nextTick
- [ ] React 手写：防抖搜索组件
- [ ] React 手写：useHttp Hook + Modal 组件
- [ ] React 手写：无限滚动 + 全选/反选

**学习资料：**
- [[wiki/sources/vue-principles-interview]] — Vue 原理与面试题（响应式/Diff/生命周期/Pinia/nextTick）
- [[wiki/sources/vue-lifecycle-deep-dive]] — Vue 生命周期详解（四阶段/父子顺序/Composition API）
- [[wiki/sources/vue-diff-algorithm-comparison]] — Vue 2 vs Vue 3 Diff 算法对比
- [[wiki/sources/react-handwriting-scenarios]] — React 手写场景题（防抖搜索/Modal/表单/无限滚动）

---

## Day 3：网络 + 浏览器 + TS + 工程化（全天）

### 上午（4h）：网络 + 浏览器

- [ ] HTTP 版本演进：1.1 → 2.0 → 3.0
- [ ] HTTPS 握手：混合加密 + CA 证书 + 防中间人
- [ ] TCP 三次握手/四次挥手 + TIME_WAIT
- [ ] 缓存策略：强缓存 → 协商缓存（Etag/304）
- [ ] 跨域方案：proxy / CORS / JSONP
- [ ] 浏览器渲染管线：DOM/CSSOM → Layout → Paint → Composite
- [ ] 回流 vs 重绘：代价排序、优化手段
- [ ] Event Loop：宏任务/微任务/requestAnimationFrame

**学习资料：**
- [[wiki/sources/computer-network-interview]] — 计算机网络面试题（HTTP/HTTPS/TCP/缓存/WebSocket）
- [[wiki/sources/browser-rendering-performance]] — 浏览器原理与渲染性能（多进程架构/Event Loop/回流重绘）
- [[wiki/sources/html-interview-basics]] — HTML 基础（语义化/script defer async/meta）

### 下午（4h）：CSS + TS + 工程化

- [ ] CSS 居中 3 种方案手写
- [ ] 两栏/三栏布局手写
- [ ] BFC 触发条件与应用场景
- [ ] CSS 三角形手写 + flex 自适应布局
- [ ] TS extends 四种用法 + 泛型约束
- [ ] 类型守卫 / interface vs type / any vs unknown
- [ ] Vite 原理：ESM + 预构建 + HMR
- [ ] Webpack vs Vite / Tree Shaking / Module Federation

**学习资料：**
- [[wiki/sources/css-interview-guide]] — CSS 面试全面指南（选择器/BFC/Flex/Grid/响应式/重排重绘）
- [[wiki/sources/css-handwriting-exercises]] — CSS 手写题（两栏/三栏/居中/三角形/Loading）
- [[wiki/sources/ts-interview-high-frequency]] — TypeScript 高频面试题（extends/泛型/类型守卫）
- [[wiki/sources/frontend-engineering-build-tools]] — 前端工程化与构建工具（Vite/Webpack/Tree Shaking/Module Federation）
- [[wiki/sources/babel-transpiler-compilation]] — Babel 转译原理

---

## Day 4：项目表达 + 简历 + 组件设计（全天）

### 上午（4h）：项目包装

- [ ] STAR 法则练习：每个项目写 Before→After→Impact
- [ ] 简历四大弱点应对（时间线/全栈/技术栈/业务价值）
- [ ] 后台管理系统项目描述（CMS 模板 + Monorepo 优缺点）
- [ ] 组件设计六步框架：业务背景→目标→Schema→拆分→扩展→取舍
- [ ] SSR 项目表达：调研目标→方案→结论→影响
- [ ] 问题解决案例：antd-mobile Dialog 声明式 vs 指令式

**学习资料：**
- [[wiki/sources/resume-review-conversation]] — 简历弱点应对 + React 底层 + 微前端
- [[wiki/sources/interview-skills-reflection]] — 面试表达能力诊断（度量习惯/去虚向实/表达框架）
- [[wiki/sources/admin-system-project-guide]] — 后台管理系统包装指南（CMS 示例/Monorepo/axios 封装）
- [[wiki/sources/component-design-methodology]] — 组件设计方法论（Schema 驱动/六步框架/扩展机制）
- [[wiki/sources/problem-solving-narratives]] — 问题解决案例（antd-mobile Dialog 问题）

### 下午（4h）：手写巩固

- [ ] 函数柯里化手写
- [ ] 数组转树手写
- [ ] 手写 flat（数组扁平化）
- [ ] 手写简化版 Axios（XMLHttpRequest + Promise）
- [ ] 手写图片上传函数（File + FormData + fetch）
- [ ] 手写 isPromise（thenable 判断）
- [ ] TodoList 完整实现（Vue/React 都写一遍）
- [ ] 打字机组件 + 五星评分组件

**学习资料：**
- [[wiki/sources/js-handwriting-exercises]] — 手写题专题
- [[wiki/sources/frontend-scenario-questions]] — 前端场景题合集（倒计时/Tooltip/TodoList/打字机/五星评分）
- [[wiki/sources/react-handwriting-scenarios]] — React 手写场景题

---

## Day 5：AI 方向 + SSR/安全/性能（全天）

### 上午（4h）：AI 方向

- [ ] RAG 完整流程：离线建库 + 在线问答 + 难点局限
- [ ] Agent 五层架构：模型→工具→记忆→规划→观测
- [ ] SSE 流式输出：为什么用 SSE、chunk 解析、中断方式
- [ ] MCP 协议：解决什么问题、与 Function Call 区别
- [ ] Tool vs Skill 区别 + Skill 设计五步法
- [ ] AI Coding 占比 + 四层 review + Prompt 三层
- [ ] 系统设计：AI 对话系统前端四层（交互/状态/协议/可用性）
- [ ] 面试答题框架：背景→目标→方案→实现→难点→权衡

**学习资料：**
- [[wiki/sources/ai-interview-agent-sse-rag]] — AI 面试真题（Agent/SSE/RAG/MCP/AI Coding/Prompt）
- [[wiki/sources/ai-skill-design-guide]] — AI Skill 设计指南（Skill vs Prompt/5 个实战 Skill）
- [[wiki/sources/ai-interview-qa]] — AI 前端面试 10 大主题 Q&A

### 下午（4h）：SSR + 安全 + 性能 + 补缺

- [ ] SSR vs SSG vs CSR vs ISR 区别
- [ ] React 水合原理 + 缓存方案
- [ ] XSS / CSRF 防御 + JWT + CSP
- [ ] 浏览器存储：cookie / localStorage / sessionStorage
- [ ] 性能优化清单：懒加载/虚拟列表/代码分割/图片优化
- [ ] Vue Router：hash vs history + 导航守卫
- [ ] 手写 Promise（完整版）
- [ ] 回顾 Day 1-4 标记的薄弱项

**学习资料：**
- [[wiki/sources/ssr-ssg-hydration]] — SSR/SSG/ISR 与水合（渲染策略对比/React 水合/缓存方案）
- [[wiki/sources/frontend-ai-interview-guide-2026]] — 2026 前端+AI 面试全面指南
- [[wiki/topics/interview-prep]] — 面试准备完整清单（必背清单/高频考点/安全/性能优化）

---

## Day 6：真题模拟 + 查漏补缺（全天）

### 上午（4h）：真题模拟

- [ ] 美团一面：数组 API、Promise.all、数组转树、Flex 自适应、async/defer
- [ ] 美团二面：SSR vs CSR 流程、HTTPS 细节、闭包+节流手写
- [ ] 字节二面：SSR 优缺点、Vite vs Webpack、跨域、最大数算法
- [ ] 模拟面试：随机抽 10 道题，限时作答

**学习资料：**
- [[wiki/sources/meituan-frontend-interview]] — 美团前端面经合集（三轮）
- [[wiki/sources/bytedance-frontend-interview]] — 字节前端面经（TikTok Shop 二面）
- [[wiki/sources/interview-high-priority-overview]] — 高优总览（面试速成清单+字节面经示例）

### 下午（4h）：查漏补缺

- [ ] 回顾所有标记的重点复习项
- [ ] 虚拟列表实现原理（口述 + 简单实现）
- [ ] 发布订阅 vs 观察者模式区别
- [ ] 进程 vs 线程、浏览器多进程架构
- [ ] HTTP 状态码：200/301/302/304/400/401/403/404/500/502/504
- [ ] 最后过一遍 interview-prep 必背清单，查缺补漏

**学习资料：**
- [[wiki/topics/interview-prep]] — 面试准备完整清单
- [[wiki/sources/frontend-eight-topics-guide]] — 八股文合集（大厂 30+ 面经真题）
- [[wiki/sources/frontend-ai-interview-guide-2026]] — 2026 面试全面指南

---

## 每日节奏

| 时间 | 内容 |
|------|------|
| 9:00-11:00 | 理论学习（读 wiki source 页） |
| 11:00-12:00 | 手写练习（在编辑器/白板上写） |
| 14:00-16:00 | 继续理论/场景题 |
| 16:00-17:00 | 手写练习 + 输出题 |
| 20:00-21:00 | 复盘 + 用 `/query` 提问不理解的点 |

## 快速查询

遇到不理解的概念，直接问我：

- "React Fiber 的双缓存是什么？"
- "手写一个 Promise.all"
- "SSR 和 CSR 的区别？"
- "HTTPS 怎么防中间人攻击？"

我会从 wiki 综合回答，比翻资料快。

## 关联

- [[wiki/topics/interview-prep]] — 面试准备（必背清单+高频考点）
- [[wiki/topics/career-planning]] — 职业规划
- [[wiki/index]] — Wiki 索引
