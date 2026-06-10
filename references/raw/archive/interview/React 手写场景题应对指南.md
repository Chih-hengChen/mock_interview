# React 手写场景题应对指南

> slug: qr2ccc7r56nebttk

## 面试官到底在考什么（核心本质）

很难中原题，原题只能看八股知识库场景题特别高频的了。

### 1. 状态建模能力

- 状态怎么拆？
- 哪些是 source of truth？
- 有没有冗余状态？

面试官最怕你：到处 useState，状态混乱

### 2. 数据流设计

- 单向数据流是否清晰
- 父子通信是否合理

### 3. 副作用控制能力

- useEffect 是否滥用
- 是否有竞态问题
- cleanup 是否完整

### 4. 性能意识

- 是否会避免重复 render
- 是否考虑 debounce / throttle

### 5. 代码结构

- 是否具备组件抽象能力
- 是否可维护

# 高频手写场景题

## 1. 防抖搜索（超高频）

### 题目

实现一个搜索框：

- 输入时调用接口
- 需要防抖
- 只展示最新结果

### 正确解法核心

```
const [keyword, setKeyword] = useState('')
const [list, setList] = useState([])

useEffect(() => {
  const timer = setTimeout(() => {
    fetchData(keyword).then(res => setList(res))
  }, 300)

  return () => clearTimeout(timer)
}, [keyword])
```

### 必讲点（加分）

- 竞态问题（重点！）

```
let latest = useRef(0)

useEffect(() => {
  const id = ++latest.current

  fetchData(keyword).then(res => {
    if (id === latest.current) {
      setList(res)
    }
  })
}, [keyword])
```

这一点说出来，直接拉开差距

## 2. Tabs / 切换组件

### 题目

实现 Tabs：

- 点击切换
- 支持受控 / 非受控

### 核心设计

```
const Tabs = ({ activeKey: controlledKey, onChange }) => {
  const [innerKey, setInnerKey] = useState('1')

  const activeKey = controlledKey ?? innerKey

  const handleChange = (key) => {
    if (!controlledKey) setInnerKey(key)
    onChange?.(key)
  }
}
```

### 面试关键点

- 受控 vs 非受控组件（必考）
- API 设计能力

## 3. Modal / 弹窗组件

### 题目

实现一个 Modal：

- 支持打开关闭
- 点击遮罩关闭
- 支持销毁

### 核心点

- Portal
- 事件冒泡控制

```
ReactDOM.createPortal(
  <div className="mask" onClick={onClose}>
    <div onClick={e => e.stopPropagation()}>
      content
    </div>
  </div>,
  document.body
)
```

### 加分点

- 动画（transition）
- 销毁时机（unmount vs hidden）

## 4. 表单 + 校验

### 题目

实现一个简单表单：

- 输入
- 校验
- 提交

### 核心模型

```
const [form, setForm] = useState({ name: '' })
const [errors, setErrors] = useState({})

const validate = () => {
  const errs = {}
  if (!form.name) errs.name = '必填'
  setErrors(errs)
  return Object.keys(errs).length === 0
}
```

### 面试官关注

- 是否分离数据 & 校验逻辑
- 是否可扩展

## 5. 无限滚动 / 下拉加载

### 题目

滚动到底加载更多

### 解法

- IntersectionObserver（推荐）
- 或 scroll 监听

```
useEffect(() => {
  const observer = new IntersectionObserver(([entry]) => {
    if (entry.isIntersecting) loadMore()
  })

  observer.observe(ref.current)

  return () => observer.disconnect()
}, [])
```

### 加分点

- loading 状态控制
- 防止重复请求

## 6. 自定义 Hook

### 题目

封装一个 useDebounce / useRequest

### 示例

```
function useDebounce(value, delay) {
  const [val, setVal] = useState(value)

  useEffect(() => {
    const timer = setTimeout(() => setVal(value), delay)
    return () => clearTimeout(timer)
  }, [value])

  return val
}
```

### 核心考点

- hooks 抽象能力
- 副作用管理

## 7. 状态同步问题

### 题目

props 改变后 state 不同步怎么办？

### 错误写法

```
const [value, setValue] = useState(props.value)
```

### 正确处理

```
useEffect(() => {
  setValue(props.value)
}, [props.value])
```

### 面试重点

- 是否理解“单一数据源”

## 8. 列表选择 / 全选

### 题目

实现 checkbox：

- 单选
- 全选
- 半选

### 核心状态设计

```
const [selected, setSelected] = useState(new Set())

const isAll = selected.size === list.length
const isPartial = selected.size > 0 && !isAll
```

### 加分点

- Set 优于数组（性能）
- 状态推导而非冗余存储

# 面试话术

## 1. 主动讲“状态设计”

我先拆一下状态

## 2. 主动提“边界条件”

比如：

- 空数据
- loading
- 错误处理
- 竞态问题

## 3. 主动讲“优化点”

即使题目没要求：

- 可以做 debounce
- 可以 memo
- 可以拆组件

## 4. 主动抽象 Hook

从“写功能”升级到“写框架”

# 答题模板

写任何 React 场景题都可以按这个说：

```
1. 明确需求
2. 状态拆分（核心）
3. 数据流设计
4. 实现功能
5. 处理副作用
6. 补充边界条件
7. 性能优化点
```