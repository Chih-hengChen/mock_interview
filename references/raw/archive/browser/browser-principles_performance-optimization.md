> 本文包含 Mermaid 图表，推荐在支持 Mermaid 渲染的 Markdown 阅读器中查看（如 VS Code、Obsidian、Typora）。

# 主题块总结：性能优化实战

## 机制总结

```mermaid
graph TD
    A[页面慢?] --> B{哪个阶段?}
    B -->|加载慢| C[加载阶段优化]
    B -->|交互卡顿| D[交互阶段优化]

    C --> C1[Network面板诊断]
    C1 --> C2[Queuing久? -> HTTP/2 域名分片]
    C1 --> C3[TTFB久? -> CDN 服务端缓存 减Cookie]
    C1 --> C4[Download久? -> 压缩 gzip]

    C --> C5[优化关键资源]
    C5 --> C6[减少个数: 内联 async/defer]
    C5 --> C7[减小体积: 压缩 Tree-shaking]
    C5 --> C8[减少RTT: CDN 压缩]

    D --> D1[减少JS执行时间: 拆任务 Web Workers]
    D --> D2[避免强制同步布局: 先读后写]
    D --> D3[避免布局抖动: 循环中不读写交替]
    D --> D4[CSS合成动画: transform/opacity]
    D --> D5[避免频繁GC: 减少临时对象]
```

## 5.1 Chrome性能分析

### 单个请求时间线

| 阶段 | 含义 | 常见瓶颈 |
|------|------|---------|
| Queuing | 排队等待 | 同域名6连接限制、优先级低 |
| Stalled | 停滞 | 连接前延迟 |
| Initial conn/SSL | TCP握手/SSL握手 | HTTPS额外开销 |
| Request sent | 发送请求 | 通常<1ms |
| TTFB | 等待首字节 | 服务端慢、网络远、Cookie大 |
| Content Download | 接收数据 | 文件体积大 |

### 两个关键事件

- **DOMContentLoaded**: DOM构建完成（HTML+JS+CSS解析完毕）
- **Load**: 所有资源加载完毕（含图片等）

## 5.5 系统优化页面

### 加载阶段：三维优化模型

| 维度 | 策略 |
|------|------|
| 关键资源个数 | 内联JS/CSS、async/defer、媒体查询拆分CSS |
| 关键资源大小 | 压缩、去注释、Tree-shaking |
| 关键资源RTT | CDN、压缩减少体积 |

### 交互阶段：五大要点

1. **减少JS执行时间** — 长任务拆分、Web Workers
2. **避免强制同步布局** — 不在同一任务中写DOM后立刻读布局属性
3. **避免布局抖动** — 循环中不读写交替
4. **CSS合成动画** — transform/opacity + will-change
5. **避免频繁GC** — 减少临时对象创建

### 强制同步布局识别模式

```
危险模式: 写 → 读 → 写 → 读 ...（同一任务内）
安全模式: 读 → 读 → 写 → 写 ...（先读后写分离）
```

## 跨主题块关联

- 加载阶段优化直接依赖主题块A的渲染流水线知识（CSSOM阻塞、JS阻塞DOM）
- 交互阶段的合成动画优化（5.5）是主题块A分层合成机制（5.4）的应用
- 6.1-6.3（HTTP/1→HTTP/2→HTTP/3）会深入解释为什么HTTP/2解决了连接数限制
