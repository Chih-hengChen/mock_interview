---
type: source
title: 字节前端面经（TikTok Shop 二面）
date: 2026-05-02
tags: [interview, bytedance, frontend, SSR, React, Vite, algorithm]
source_count: 1
---

# 字节前端面经（TikTok Shop 二面）

## 来源

[[raw/archive/interview/字节面经]]

## 核心内容

字节跳动国际化电商（TikTok Shop 商家端）技术二面（交叉面），约 1 小时。考察重点：SSR 原理与落地、Vite vs Webpack、React Hooks、跨域方案、CSS margin 重叠、深浅拷贝、算法。

## 关键要点

### 项目经历

**SSR 改造（Next.js）**
- 背景：ToC 场景，接入方多，首屏加载慢
- 方案：Next.js SSR，App Router + React Server Component 区分前后端渲染组件
- 工作：确定服务端/客户端渲染边界、antd-mobile v2→v5 迁移适配 SSR

**SSR 优缺点**
- 优点：避免白屏+JS 下载后再请求接口的延迟、接口服务端请求弱网更稳
- 缺点：增加 Node 层复杂度和稳定性风险、服务端压力大需降级方案（Node 挂掉时降级 CSR）

**Vite 替换 Webpack 调研**
- 开发环境无打包，依赖预构建快
- 按需热更新更高效
- 配置更简洁

### 基础知识

**React**
- useState：局部状态管理
- useContext：跨组件共享状态

**跨域方案**
- 开发环境：devServer proxy
- 生产环境：Nginx 反向代理
- 其他：JSONP（仅 GET）、CORS 响应头

**CSS margin 重叠**
- margin-bottom: 50px + margin-top: 25px → 实际 gap = 50px（取较大值）

**深浅拷贝**
- 浅拷贝：基本类型拷贝值，引用类型拷贝地址
- 根本原因：引用类型存的是地址

### 算法题

**最大数（类似 LeetCode 179）**
- 给定一组数字，拼接成最大整数
- 思路：自定义排序比较 ab vs ba
- 注意：不能只比较末位数字，需拼接对比

### 考察重点总结

- SSR 理解与落地细节（优缺点、首屏优化点）
- Vite vs Webpack 对比
- React 基础 Hooks 区别
- 前端常见问题：跨域、CSS margin、深浅拷贝
- 算法思路严谨性

### 暴露问题

- SSR 原理表述不够清晰（模糊了 CSR 流程与"二次请求"细节）
- 算法题思路开始时不够严谨（只考虑最后一位数）

## 关联

- [[wiki/sources/meituan-frontend-interview]] — 美团面经
- [[wiki/sources/frontend-ai-interview-guide-2026]] — 2026 面试全面指南
- [[wiki/sources/ssr-ssg-hydration]] — SSR/SSG/ISR 详解
- [[wiki/sources/frontend-engineering-build-tools]] — Vite/Webpack 详解
- [[wiki/topics/interview-prep]] — 面试准备
