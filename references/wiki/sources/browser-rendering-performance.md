---
type: source
title: 浏览器原理与渲染性能优化
date: 2026-05-02
tags: [interview, browser, rendering, performance, Event-Loop, reflow, repaint]
source_count: 3
---

# 浏览器原理与渲染性能优化

## 来源

- [[raw/archive/interview/浏览器原理]]
- [[raw/archive/interview/浏览器渲染原理延伸前端性能优化]]
- [[raw/archive/interview/性能优化]]

## 核心内容

浏览器多进程架构、渲染进程线程模型、Event Loop（宏任务/微任务）、URL 到页面渲染全流程、渲染管线（DOM→CSSOM→Render Tree→Layout→Paint→Composite）、回流重绘优化、性能优化清单。

## 关键要点

### 浏览器多进程架构

**为什么多进程**
- 单进程：不稳定（插件崩溃→全崩）、不流畅（JS 死循环→卡死）、不安全
- 多进程：进程隔离、沙箱（Sandbox）限制渲染进程权限

**核心进程**
- 浏览器主进程：页面创建/销毁、网络资源管理、UI
- 渲染进程（每个 Tab 一个）：HTML/CSS/JS → 可交互网页
- GPU 进程：3D 绘制、图层合成
- 网络进程：网络资源加载
- 插件进程：插件运行隔离

### 渲染进程线程模型

| 线程 | 职责 |
|------|------|
| GUI 渲染线程 | 解析 HTML/CSS，构建 DOM/CSSOM/Render Tree，布局绘制 |
| JS 引擎线程 | 解析执行 JS（V8），与 GUI 互斥 |
| 定时器触发线程 | setTimeout/setInterval 计时 |
| 事件触发线程 | 管理任务队列，回调排队 |
| 异步 HTTP 请求线程 | XMLHttpRequest/Fetch 网络请求 |

### Event Loop

**执行顺序**
1. 执行一个宏任务（script 整体代码）
2. 清空微任务队列（全部执行完）
3. UI 渲染（如需要）
4. 下一轮宏任务

**宏任务 vs 微任务**
- 宏任务：script/setTimeout/setInterval/I/O/UI Rendering/postMessage
- 微任务：Promise.then/MutationObserver/process.nextTick
- 微任务在当前宏任务结束后、下一个宏任务前执行，具有"插队"能力

**注意点**
- requestAnimationFrame 既不是宏任务也不是微任务，在渲染阶段执行
- async 函数立即执行，await 后代码进微任务队列

### URL 到页面渲染全流程

**导航阶段**
1. URL 解析（搜索/URL 补全）
2. 查找缓存（强缓存 → 协商缓存）
3. DNS 解析（浏览器→系统→hosts→本地 DNS→根 DNS）
4. TCP 三次握手（确认收发能力）
5. 发送 HTTP 请求（HTTPS 先 TLS 握手）
6. 服务器处理 → 返回响应
7. 检查状态码（301/302 重定向，200 检查 Content-Type）
8. 准备渲染进程（同根域名复用）
9. 提交文档（IPC 通信，更新地址栏/历史状态）

**渲染阶段**
1. 构建 DOM 树（HTML 解析器）
2. 构建 CSSOM 树（CSS 阻塞渲染）
3. 执行 JS（阻塞 DOM 解析，async/defer 可优化）
4. 构建 Render Tree（DOM + CSSOM，剔除 display:none）
5. Layout（计算位置和尺寸，代价最高）
6. Paint（生成绘制指令 Display List）
7. 分层 → 栅格化（GPU）→ 合成 → 显示

### 回流/重绘/合成

| 操作 | 代价 | 触发条件 |
|------|------|---------|
| Composite-only | 最低 | transform/opacity 改变 |
| Repaint | 中等 | 颜色/背景/visibility 改变 |
| Reflow | 最高 | width/height/位置/添加删除 DOM/字体改变 |

**优化策略**
- 用 transform/opacity 做动画（composite-only）
- 批量读写分离，避免 layout thrashing
- requestAnimationFrame 做帧同步
- 虚拟列表减少 DOM 节点
- contain 限制布局影响范围
- will-change 提示浏览器（慎用，动画结束后移除）

### 性能优化清单

- 内联关键 CSS，非关键 CSS 延迟加载
- JS 加 defer/async 或放 body 底部
- gzip/brotli 压缩静态资源
- 图片懒加载 + WebP + srcset
- IntersectionObserver 替代 scroll 监听
- HTTP/2 多路复用
- CDN 加速

## 关联

- [[wiki/sources/ssr-ssg-hydration]] — SSR/SSG 与水合
- [[wiki/topics/interview-prep]] — 面试准备
