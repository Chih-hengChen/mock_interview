# 如何利用 AI 协作前端开发

> slug: nfakhvtlg63tr1kg

简单的思路：制定一套规则和流程，让 AI 能自动生成、辅助维护、快速理解长上下文，同时和前端项目（组件、MD、示例、文档）协作。下面我帮你梳理一套可落地方案：

## **一、目标**

1. **规范化输出**：AI 生成的 Markdown、示例代码、文档统一规范，便于团队使用。
2. **上下文管理**：通过 MCP（Memory Context Pool 或 Multi-Chunk Processor）分块管理长上下文，AI 可快速读取并理解整个项目状态。
3. **前端协作**：AI 不直接改动生产环境，而是生成代码片段、示例、文档、测试用例，开发者审阅后整合。

## **二、规则制定**

可以建立三类规则：**文件规范、内容格式、交互方式**

### **1. 文件与目录规范**

- `docs/` → 所有 Markdown 文档、组件示例
- `examples/` → 可执行前端代码示例
- `llm/` → LLM 辅助生成的辅助文件，如 `llm.txt`、MCP 输出
- `src/` → 实际组件源码
- `tests/` → 单元/集成测试

### **2. Markdown 规范**

- **Header 规范**：

```
# 组件名称
## 功能说明
## Props & 类型
## 示例代码
## 注意事项
```

- **示例代码块**：

```
<Button type="primary" onClick={() => alert('hello')}>
  Click Me
</Button>
```

- **Props 表格**：

|  |  |  |  |
| --- | --- | --- | --- |
| Prop | 类型 | 默认值 | 说明 |
| type | string | 'default' | 按钮类型 |

- **所有示例必须可直接在 Storybook 或 Codesandbox 中运行**

### **3. MCP / txt 协作规则**

- **Chunk 分块规则**：

- 按功能模块分块（如组件/页面/Hook）
- 每块包含：名称、文件路径、功能描述、关键 Props/状态、示例、依赖

- **txt 生成规则**：

- 每个块一行 JSON，字段固定：

```
{
  "name": "Button",
    "path": "src/components/Button/index.tsx",
    "description": "通用按钮组件，支持 primary/secondary 类型",
    "props": [
    {"name":"type","type":"string","default":"default","desc":"按钮类型"},
    {"name":"onClick","type":"() => void","default":"-","desc":"点击回调"}
  ],
    "examples": ["<Button type='primary'>Click</Button>"]
}
```

- **用途**：AI 可以读取 .txt 快速理解组件状态、调用示例，避免重复上下文传输

### **4. AI 协作模式**

1. **生成代码**：AI 根据 `txt`文件 + Markdown 模板生成可运行示例
2. **补全文档**：AI 根据组件源码和 props 自动生成 Markdown 文档
3. **规范审查**：AI 可以检查代码或文档是否符合 Markdown/TSX/Props 表格规范
4. **测试用例生成**：AI 自动生成基础单元测试或 Storybook 场景
5. **跨模块协作**：使用 MCP 读取所有模块信息，AI 可以分析依赖、优化组件组合或重构

### **5. 工作流程示例**

```
graph LR
A[开发者提交组件] --> B[AI 读取 llm.txt]
B --> C[生成 Markdown 文档 & Example]
C --> D[生成 Storybook / Codesandbox 示例]
D --> E[开发者审阅 & 合并]
E --> F[更新 llm.txt / MCP]
F --> B
```

- 每次组件更新或新增一些 txt 自动更新
- AI 通过 MCP 能“理解整个项目上下文”，辅助开发、文档维护