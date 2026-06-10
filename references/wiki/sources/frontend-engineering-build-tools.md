---
type: source
title: 前端工程化与构建工具
date: 2026-05-02
tags: [interview, Vite, Webpack, engineering, Tree-Shaking, HMR, Module-Federation]
source_count: 2
---

# 前端工程化与构建工具

## 来源

- [[raw/archive/interview/Vite 常见面试题与原理精讲]]
- [[raw/archive/interview/前端工程化×构建工具]]

## 核心内容

前端工程化体系全景，Vite 原理精讲（20 题），Webpack 核心机制（Loader/Plugin/HMR/构建流程/性能优化），模块化规范（CJS/AMD/UMD/ESM），Tree Shaking 原理，Webpack 5 新特性（Module Federation）。

## 关键要点

### Vite vs Webpack 核心差异

| 维度 | Vite | Webpack |
|------|------|---------|
| 开发阶段 | 原生 ESM，不打包，按需编译 | 全量打包，构建完整依赖图 |
| 冷启动 | 依赖预构建（esbuild）+ 按需 transform | 先打包再启动，项目越大越慢 |
| HMR | ESM 模块粒度，毫秒级 | 粒度较粗，依赖图越大越慢 |
| 生产构建 | Rollup（tree-shaking/代码拆分） | 自身打包 |
| 依赖预构建 | esbuild（Go 编写，快 10-100x） | N/A |

### Vite 关键机制

**依赖预构建（Pre-Bundling）**
- esbuild 将 CJS/UMD → ESM，合并深层依赖减少 HTTP 请求，缓存到 `.vite/deps`
- 解决：浏览器兼容性、请求性能、依赖一致性

**HMR 原理**
- 原生 ESM + ModuleGraph 追踪依赖 + WebSocket 通知浏览器
- 只更新修改模块及直接依赖，边界收敛最小化更新成本

**生产环境用 Rollup 的原因**
- 静态分析 + tree-shaking + scope hoisting + 代码拆分
- 插件生态成熟，支持 IIFE/UMD 兼容旧浏览器

**环境变量**
- `.env` 文件 + `import.meta.env`，变量需 `VITE_` 前缀

### Webpack 核心

**构建流程**
初始化参数 → 创建 Compiler → 确定入口 → Loader 编译模块 → 递归依赖 → 输出 Chunk → Plugin 处理

**Loader vs Plugin**
- Loader：文件转换器（babel-loader/css-loader/vue-loader），module.rules 配置
- Plugin：扩展功能（HtmlPlugin/MiniCssExtract/BundleAnalyzer），apply 方法 + 钩子

**HMR 原理**
- webpack-dev-server 创建静态服务器 + WebSocket
- watch 模式监听文件变化 → WebSocket 通知浏览器 → 获取新模块 → 局部刷新

**性能优化**
- 打包速度：Loader include/exclude 精准匹配、cache-loader 缓存、HappyPack 多线程、合理 SourceMap
- 打包体积：按需加载（React.lazy + import()）、Tree Shaking、SplitChunksPlugin 分包、MiniCssExtractPlugin

### Tree Shaking 原理

- 本质：ESM 静态分析 + DCE（Dead Code Elimination）
- 流程：构建依赖图 → AST 静态分析 → 标记 unused → 压缩时删除
- 前提：ESM 格式（import/export 静态可分析）、sideEffects: false、生产模式
- CommonJS 的 require() 是动态的，无法安全 tree shaking

### 模块化规范对比

| 规范 | 环境 | 加载方式 | 特点 |
|------|------|---------|------|
| CommonJS | Node.js | 运行时同步加载 | require/module.exports，值的拷贝 |
| AMD | 浏览器 | 异步加载 | define/require，回调 |
| UMD | 通用 | 兼容 CJS+AMD+全局 | 通用包装 |
| ES Module | 浏览器+Node | 编译时静态加载 | import/export，值的引用，支持 tree-shaking |

**ESM vs CJS 核心差异**
- ESM 编译时加载，静态分析；CJS 运行时加载，动态
- ESM 输出值引用（动态绑定）；CJS 输出值拷贝（浅拷贝）
- ESM 支持 tree-shaking；CJS 不支持

### Webpack 5 新特性

**Module Federation**
- 多个独立构建组成一个应用，独立开发部署
- 远程应用 expose 模块，宿主应用 remotes 引用，shared 共享依赖
- `import('remoteApp/Button')` 动态加载远程模块

**持久化缓存**
- 内置缓存模块和 chunk，重复构建更快

### Vite 的劣势

- 首屏加载：Vite 未 bundle 导致大量 HTTP 请求，Webpack 已打包好直接发送
- 懒加载：Webpack dev 构建时已处理所有依赖，Vite 需在响应时处理

## 关联

- [[wiki/sources/babel-transpiler-compilation]] — Babel 转译原理
- [[wiki/topics/interview-prep]] — 面试准备
