> 本文包含 Mermaid 图表，推荐在支持 Mermaid 渲染的 Markdown 阅读器中查看（如 VS Code、Obsidian、Typora）。

# 主题块总结：现代Web架构思想

## 机制总结

```mermaid
graph TD
    A[Web的传统短板] --> B[DOM操作性能差]
    A --> C[Web不像原生App]
    A --> D[组件化隔离困难]

    B --> E[虚拟DOM]
    E --> E1[JS对象描述DOM结构]
    E --> E2[Diff算法找差异]
    E --> E3[批量更新真实DOM]
    E --> E4[Fiber: 可中断的Diff]

    C --> F[PWA]
    F --> F1[Service Worker: 离线缓存+推送]
    F --> F2[manifest.json: 桌面入口]
    F --> F3[渐进式增强策略]
    F --> F4[运行在浏览器进程]

    D --> G[WebComponent]
    G --> G1[Custom Elements: 自定义标签]
    G --> G2[Shadow DOM: CSS+DOM隔离]
    G --> G3[template: 可复用模板]
    G --> G4[JS不隔离: 自身有作用域]
```

## 5.6 虚拟DOM

| 要点 | 内容 |
|------|------|
| 核心思想 | JS和真实DOM之间的缓冲层 |
| 创建阶段 | 数据 → 虚拟DOM树 → 真实DOM → 渲染 |
| 更新阶段 | 新数据 → 新虚拟DOM → Diff → 批量更新真实DOM |
| 双缓存视角 | 虚拟DOM = DOM的后缓冲区，完整操作后才提交 |
| MVC视角 | 虚拟DOM = View，Redux = Model+Controller |
| Fiber改进 | Stack Reconciler → Fiber Reconciler（可暂停、可中断） |
| 性能定位 | 复杂批量更新有优势；单次精确操作不如直接操作DOM |

## 5.7 PWA

| 要点 | 内容 |
|------|------|
| 核心思想 | 渐进式增强Web，缩短与原生App的差距 |
| Web vs App短板 | 离线使用、消息推送、桌面入口 |
| Service Worker | 页面和网络之间的拦截器 |
| SW运行位置 | 浏览器进程（非渲染进程） |
| SW vs Web Worker | SW有持久存储、可拦截请求、服务多页面、生命周期独立 |
| 安全要求 | 必须HTTPS |
| manifest.json | 定义桌面图标、名称、启动方式 |
| 渐进式策略 | 普通网站 → 可安装 → 支持离线 → 支持推送 |

## 5.8 WebComponent

| 要点 | 内容 |
|------|------|
| 核心问题 | CSS全局污染 + DOM全局可访问 → 组件化困难 |
| 三大技术 | Custom Elements + Shadow DOM + HTML Templates |
| Shadow DOM隔离 | CSS隔离 ✓、DOM查询隔离 ✓、JS不隔离 |
| JS不隔离原因 | JS自身已有作用域机制（函数/块级作用域） |
| 浏览器实现 | DOM查询时跳过Shadow Root；布局树使用内部CSSOM |
| 与框架关系 | 不取代React/Vue，可共存 |

## 设计模式归纳

1. **缓冲层模式(Buffer)**: 虚拟DOM在JS和DOM之间加缓冲，类似图形双缓存
2. **拦截器模式(Interceptor)**: Service Worker在页面和网络之间拦截请求
3. **隔离模式(Isolation)**: Shadow DOM通过边界隔离实现组件自治
4. **渐进式增强(Progressive Enhancement)**: PWA不要求一步到位，按需升级

## 跨主题块/模块关联

- 虚拟DOM（5.6）的性能基础来自主题块A的渲染管线知识
- Service Worker的架构选择（浏览器进程）与模块1的Chrome多进程架构相关
- 模块6（浏览器中的网络）会深入HTTPS原理，解释为什么PWA强制HTTPS
