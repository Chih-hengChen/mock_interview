> 本文包含 Mermaid 图表，推荐在支持 Mermaid 渲染的 Markdown 阅读器中查看（如 VS Code、Obsidian、Typora）。

# 主题块总结：渲染管线深度

## 机制总结

```mermaid
graph TD
    A[网络进程: HTML字节流] -->|共享管道| B[HTML解析器]
    B --> C[分词器: 字节流->Token]
    C --> D{Token类型}
    D -->|StartTag| E[压入Token栈 + 创建DOM节点]
    D -->|Text| F[不压栈 直接挂到栈顶节点下]
    D -->|EndTag| G[弹出栈顶匹配的StartTag]
    D -->|script标签| H[暂停DOM解析]

    H --> I{有外部CSS?}
    I -->|是| J[等待CSS下载->构建CSSOM]
    I -->|否| K[执行JS脚本]
    J --> K
    K --> L[恢复DOM解析]

    E --> M[DOM树完成]
    M --> N[DOM + CSSOM -> 布局树]
    N --> O[布局树 -> 层树Layer Tree]
    O --> P[每层生成绘制指令列表]
    P --> Q[合成线程: 图块分割 + 光栅化]
    Q --> R[合成帧 -> 显卡后缓冲区]

    style H fill:#ff6b6b
    style J fill:#ff6b6b
    style R fill:#51cf66
```

## 核心知识点索引

### 5.2 DOM树构建

| 要点 | 内容 |
|------|------|
| DOM 的本质 | HTML字节流→渲染引擎可操作的内部数据结构 |
| 解析时机 | 边下载边解析，不等全部到达 |
| Token栈规则 | StartTag压栈、Text不压栈、EndTag弹栈 |
| JS阻塞 | 遇script暂停DOM解析，JS执行完才恢复 |
| 预解析线程 | 提前扫描并下载HTML中的JS/CSS文件 |
| async vs defer | async下载完立即执行(不保序)；defer按序执行于DOMContentLoaded前 |

### 5.3 CSS与白屏时间

| 要点 | 内容 |
|------|------|
| CSSOM作用 | 提供JS操作样式能力 + 为布局树提供样式基础 |
| CSS间接阻塞DOM | CSSOM → JS执行 → DOM解析，形成依赖链 |
| 白屏三阶段 | 旧页面→空白等待→新页面渲染 |
| CSS放head | 避免FOUC(无样式内容闪烁) |
| 优化策略 | 内联、压缩、async/defer、媒体查询拆分、CDN |

### 5.4 分层和合成

| 要点 | 内容 |
|------|------|
| 三种生成帧方式 | 重排(最慢)→重绘(中等)→合成(最快) |
| 层树 | 布局树→层树，需要独立层的元素单独分层 |
| 图块分割 | 合成线程将图层切成固定大小图块，优先光栅化视口附近 |
| 低分辨率首帧 | 首次用1/2分辨率快速显示，后台替换正常分辨率 |
| 合成线程独立 | 不依赖主线程的DOM/CSSOM/布局数据，只操作已光栅化位图 |
| will-change | 提前告知渲染引擎分配独立层，滥用会导致内存暴涨 |

## 设计模式归纳

1. **流式解析(Streaming Parse)**: 不等数据全部到达，边接收边处理，降低首字节渲染延迟
2. **分层隔离(Layer Isolation)**: 将频繁变化的元素独立分层，局部变化不影响全局
3. **优先级调度(Priority Scheduling)**: 图块按距视口远近确定光栅化优先级
4. **渐进增强(Progressive Enhancement)**: 低分辨率先显示，高分辨率后替换

## 跨主题块关联

- 本主题块的**输出**（合成帧）是显示器直接消费的数据
- 5.5（页面性能优化）会基于本主题块的阻塞分析给出更系统的优化方案
- 5.6（虚拟DOM）会与本主题块的DOM构建和重排机制形成对比
