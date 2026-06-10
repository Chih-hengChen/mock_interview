---
type: source
title: 美团前端面经合集（三轮）
date: 2026-05-02
tags: [interview, meituan, frontend, SSR, React, HTTP, CSS, JavaScript]
source_count: 3
---

# 美团前端面经合集（三轮）

## 来源

- [[raw/archive/interview/美团前端面试面经总结]]
- [[raw/archive/interview/套我的产出包装面的美团二面面经]]
- [[raw/archive/interview/一个比较八股的美团面经整理]]

## 核心内容

美团前端面试三轮面经，涵盖技术一面（八股基础）、二面（项目深挖+底层原理）、综合面（团队匹配）。考察重点：JS 基础、CSS 布局、React 原理、SSR/微前端项目经验、浏览器渲染流程、HTTPS 安全、编码能力。

## 关键要点

### 一面：八股基础（60 分钟，餐饮研发部）

**JS 基础**
- 数组 API 哪些修改原数组：sort 会，map/filter/concat 不会
- 深拷贝 vs 浅拷贝：JSON.stringify 缺点（函数丢失、循环引用报错）
- 箭头函数 vs 普通函数：无 this、无 arguments、无 prototype、不能 new
- 浏览器存储：cookie/localStorage/sessionStorage/区别，同源限制

**CSS**
- 水平垂直居中：flex / absolute+transform / line-height
- Flex 自适应布局：头部固定+中间自适应+底部固定
- justify-content（主轴）vs align-items（交叉轴）

**编码题**
- 手写 Promise.all：遍历+计数器+全部 resolve
- 数组交集/并集/差集：Set + filter
- 数组转树：Map 记录节点 + 父子挂载

**考察重点**：原生 JS 基础、CSS 布局、浏览器基础、编码能力

### 二面：项目深挖+底层原理（SSR 项目）

**SSR vs CSR 深度考察**
- CSR 加载流程：HTML → CSS/JS 并行请求 → JS 阻塞解析 → 构建 DOM → 首次渲染
- JS 与渲染线程互斥：保证 DOM 操作一致性，防止布局抖动
- SSR 优势：服务端返回完整 HTML，减少客户端 JS 下载执行等待

**HTTPS 底层机制**
- 混合加密：非对称加密交换密钥 + 对称加密传输数据
- CA 数字证书确保公钥合法性，防中间人攻击
- 流程：验证 CA 证书 → 公钥加密会话密钥 → 私钥解密 → 对称加密通信

**闭包 & 手写题**
- 闭包概念 + 应用场景（节流、防抖、数据私有化）
- 手写节流函数（10 分钟内完成）

**项目调研表达**
- 用 STAR 模型：场景→任务→行动→结果
- 调研型问题：问题→方案→结论→影响

**高频考点**：SSR/CSR 原理、浏览器渲染流程、HTTPS 细节、闭包应用、架构调研能力

### 面试通用技巧

- 遇到不确定问题保持条理清晰，展示思考过程
- 项目描述用流程化思维（输入 URL → DNS → TCP → 请求 → 渲染）
- 手写题练习：闭包、深浅拷贝、Promise、节流/防抖，10 分钟内完成
- HTTPS 细节和中间人攻击防护要能完整讲出来

## 关联

- [[wiki/sources/bytedance-frontend-interview]] — 字节面经
- [[wiki/sources/frontend-ai-interview-guide-2026]] — 2026 面试全面指南
- [[wiki/sources/interview-high-priority-overview]] — 高优总览
- [[wiki/topics/interview-prep]] — 面试准备
