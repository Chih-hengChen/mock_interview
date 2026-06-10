# react项目介绍

> slug: gk5rxzbuqmdhx8tv

这是几年前写的项目点了，新项目在项目知识库

### 面试结束面试官问你想了解什么

- 部门所做的产品和业务（赛道），产品的用量和规模（看产品是否核心）
- 部门有多少人，有什么角色（问出部门是否规范）
- 项目的技术栈（看技术栈是否老旧）

#### 工作中遇到过哪些项目难点，是如何解决的

**一个示例**

- 问题：编辑器只能回显JSON格式的数据，而不支持老版本的HTML格式
- 解决：将老版本的HTML反解析成JSON格式即可解决
- 成长：要考虑完整的输入输出 + 考虑旧版本用户 + 参考其他产品

防抖的lodash要加useCallback拿来说

### autumn-react

#### rollup和webpack的对比

- 开发应用程序 选用Webpack，大而全
- 开发框架或类库 选用Rollup，小而美

rollup不支持类似HMR的功能

Rollup优势

- 输出结果更加扁平，执行效率更高
- 自动移除未引用的代码
- 打包结果依然完全可读

webpack:

webpack解决模块问题的思路一是：**所有的js依赖，打包到一个文件内，然后自己实现一套require和module.exports，让浏览器可以执行源代码**

1. 源代码的require会被换成 \_\_webpack\_require\_\_
2. 源代码的module.exports不变，会由webpack作为函数的参数传给源代码 **扩展**

**这里只考虑了纯commonjs，那webpack如何处理esm呢？**其他情况1：模块方式是纯的esm

- webpack会做tree shaking，最终的产物，**会和rollup的产物比较接近**，不会有过多的webpack注入的兼容代码

#### 

#### bb范式化state

### 低代码项目

主要分为3个区域：左侧组件区、中间设计区、右侧编辑区。

#### 项目介绍

我负责了JSON的定义，包括了画布和组件的定义，去定义他的一个组件的属性

#### 需求分析和架构设计

#### 定义 JSON

- 定义可拖动的组件类型
- 每个组件类型对应的渲染组件
- 每个组件的属性设置
- 怎么设计属性

- 根据这个组件所需要用到的属性去设置，画布就是首先需要id，name 和 componentData
- 剩下的按预想的功能去添加

用json描述画布和可拖拽的组件。data-》componentData

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1674895213667-391e44a8-6548-44cc-ac02-11d75d9e605b.png)

在根组件引入react-dnd ——useDrag

ts定义一些组件的类型 interface

用了一些联合类型，类型断言

getClientOffset()获取拖拽组件的位置

用useState存数据 props传数据

json 通过状态管理传递，传到UI层里面渲染，根据实际的key也就是id搜索对应的组件

ts：用枚举定义组件的类型 interface定义函数参数的类型

<https://juejin.cn/post/7101148854371745823#heading-8>

<https://github.com/woai3c/Front-end-articles/issues/19>

z-index设置图层层级

删除组件：splice(index, 1)

#### 拖拽hook

#### 撤消、重做

创建一个数组来保存编辑器的快照数据，创建一个索引来读取快照。保存快照就是不停地执行 push() 操作，将当前的编辑器数据push进数组，并增加快照索引。

如果需要撤销，那么就将索引减一，然后取出数据赋给画布。

重做就是加一然后赋值给画布。

##### 数据结构设计

当时在xx上面查相关的实现，但是我觉得这样会造成数据冗余，应该去重新设计一个数据结构去描述他所改变的一个操作（history数组里面放对象）。我是使用对象去描述这样一个修改，他有componentId（对应data里各个对象的id属性），type描述操作，data描述内容。因为修改画布有三种操作：添加，删除，修改组件的属性，故可以去在对象中设计一个标识属性来描述修改画布的操作类似于 type：add type： delete。

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675584754424-f84baef6-9dfb-439a-a1d5-568fa18aaf0a.png)

我觉得可以分别对这三种操作去进行不同的一个属性设计，对于删除的恢复需要一个索引去确定他之前的位置，对于修改，可以将data设为一个对象，其中包含oldValue和newValue还有一个key用来确定是那个属性发生修改。

关于两个按钮的disabled：

- undo：history为空、hisIndex为0
- redo：his为空、idx为length、未被undo（此时idx=-1）

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675503332293-8dda0e8f-0980-4a70-bea7-eb9d5d448161.png)

多次key是因为for循环进行update，把循环放在undate函数里面就可以解决这个问题

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675510129236-cc9a9d30-0510-4a59-841d-699bc5eaf19d.png)

把key和value变成数组 就也可以进行回滚 （lodash的PickBy）

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675510469376-27b31cd9-7650-4934-bbcb-0f06aa3bec24.png)

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675510776339-6459f557-3307-418f-a208-c656b91ac674.png)

##### input修改text优化

防抖 撤销时会有bug 存一个全局变量来解决

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675581692270-83734e38-7523-427b-8b64-b1c1ab6ab4c0.png)

##### history最大条目优化及回滚途中重新编辑的处理

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675582156196-53a3413b-4dfa-47a7-a0f4-8ac81edb489b.png)

检查是否在历史记录的操作中，就是判断idx是不是负一

##### 总结

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1675584616129-dde597cb-709d-492c-b959-30e3a03744e2.png)

#### 快捷键

拷贝图层：新建当前选择元素的一个数据结构，也就是data里面的其中一个对象

粘贴图层：将新建的元素添加到data当中

删除图层：在data当中删除选中的数组

取消选中（不问不说）：currentElement设置为空

元素的上下左右的移动：去更新选中对象的left top等属性

使用 HotKeys 按键响应库 第一个参数是按键 第二个参数就是传入一个函数去执行相应的逻辑

#### 预览

因为没有使用状态管理库

window.open()跳转,sessionStorage去存取getItem（pageID）、setItem，这个pageid通过useParams获取

可以提前准备一下他们的优缺点

单单只为了这个功能引入redux可能会有复杂性和过度使用的缺点，对于简单的应用props也够用，sessionStorage简单易用，在不需要组件通信的情况下也不需要考虑安全性的情况下就比较合适。

#### 如果自己实现拖拽

组件在画布中移动的时候（不是拖拽）

首先需要将画布设为相对定位 position: relative，然后将每个组件设为绝对定位 position: absolute。除了这一点外，还要通过监听三个事件来进行移动：

1. mousedown 事件，在组件上按下鼠标时，记录组件当前的位置，即 xy 坐标（为了方便讲解，这里使用的坐标轴，实际上 xy 对应的是 css 中的 left 和 top。
2. mousemove 事件，每次鼠标移动时，都用当前最新的 xy 坐标减去最开始的 xy 坐标，从而计算出移动距离，再改变组件位置。
3. mouseup 事件，鼠标抬起时结束移动。

默认情况下，图片、链接和文本是可拖动的。HTML5 在所有 HTML 元素上规定了一个 draggable 属性， 表示元素是否可以拖动。图片和链接的 draggable 属性自动被设置为 true，而其他所有元素此属性的默认值为 false。

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1678951487188-bc068851-ac21-448f-8f7a-3db1fb8b6a88.png)

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1678951527562-3e479228-a3a5-4e9c-b5fe-f8fbc1b24500.png)

在 SortableJS 中，拖拽离不开以下几个事件：

- dragstart：作为拖拽元素，按下鼠标开始拖动元素时触发（拖拽周期只触发一次）；
- dragend：作为拖拽元素，当鼠标松开拖放元素时触发（拖拽周期只触发一次）；
- dragover：作为拖拽元素，当拖动元素进行移动，会持续触发，需要在这里取消默认事件，否则元素无法被拖动（松开时元素的预览幽灵图又回去了）；
- drop：作为目标元素，当鼠标松开拖放元素时触发（拖拽周期只触发一次）；
- **dragover** 事件的优先级比 **drop** 事件高，这是为了确保在 **dragover** 事件中可以进行必要的操作，例如取消默认的拖放行为，以便在 **drop** 事件中执行自定义的处理。

dragApi代码

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
      .aa {
        position: relative;
        left: 200px;
        top: 200px;
        width: 200px;
        height: 200px;
        background-color: pink;
      }
    </style>
  </head>
  <body>
    <div
      id="drag"
      draggable="true"
      style="width: 100px; height: 100px; background-color: red"
    ></div>
    <div class="aa" id="drop"></div>
    <script>
      var dragElement = document.getElementById("drag");
      let drop = document.getElementById("drop");

      dragElement.addEventListener("dragstart", function (event) {
        event.dataTransfer.setData("text/plain", "dragging");
      });
    	drag.addEventListener('dragstart',function(event){
        event.dataTransfer.setData
      })
      drop.addEventListener("dragover", function (event) {
        event.preventDefault(); // 必须要 这个优先级高
      });

      drop.addEventListener("drop", (e) => {
        e.target.appendChild(dragElement);
      });

      dragElement.addEventListener("dragend", function (event) {
        event.dataTransfer.clearData();
      });
    </script>
  </body>
</html>
```

以上代码使用 HTML5 的 dragapi 实现了拖拽。在 dragstart 事件中，设置数据类型为 text/plain 并设置数据为 dragging，表示正在拖拽。在 dragover 事件中，阻止默认行为以允许拖放。在 drop 事件中，计算鼠标指针与元素左上角的偏移量，更新元素的位置。在 dragend 事件中，清除数据以表示拖拽已结束。需要注意的是，需要将 draggable 属性设置为 true 才能启用拖拽。

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1678947439759-f87ade8c-877d-4408-a530-6cb9ab3ee97a.png)

#### 改变图层层级（不问不说系列）

由于拖拽组件到画布中是有先后顺序的，所以可以按照数据顺序来分配图层层级。

例如画布新增了五个组件 abcde，那它们在画布数据中的顺序为 [a, b, c, d, e]，图层层级和索引一一对应，即它们的 z-index 属性值是 01234（后来居上）。用代码表示如下：

<div v-for="(item, index) in componentData" :zIndex="index"></div>

如果不了解 z-index 属性的，请看一下 [MDN 文档](https://developer.mozilla.org/zh-CN/docs/Web/CSS/z-index)。

理解了这一点之后，改变图层层级就很容易做到了。改变图层层级，即是改变组件数据在 componentData 数组中的顺序。例如有 [a, b, c] 三个组件，它们的图层层级从低到高顺序为 abc（索引越大，层级越高）。

如果要将 b 组件上移，只需将它和 c 调换顺序即可：

const temp = componentData[1] componentData[1] = componentData[2] componentData[2] = temp

同理，置顶置底也是一样，例如我要将 a 组件置顶，只需将 a 和最后一个组件调换顺序即可：

const temp = componentData[0] componentData[0] = componentData[componentData.lenght - 1] componentData[componentData.lenght - 1] = temp

#### 吸附（不问不说系列）

什么是吸附？就是在拖拽组件时，如果它和另一个组件的距离比较接近，就会自动吸附在一起。

根据组件的宽高和坐标进行计算，设置一个值 距离小于这个就吸附（设置拖动元素的坐标到靠近元素的值）

#### 重点功能实现

1、页面数据格式的定义

2、拖拽的实现 3、组件与面板的联动 4、画布区渲染 5、文件上传

#### 问题？

数据如何保存 预览功能怎么实现

预览就是div，for循环拿data的数据在组件里生成，外面套一个antd的反馈那里的自定义位置的对话框（Modal·····）

输出的json是谁的消费 生成的放到哪里可以去看

组件嵌套

对于组件嵌套，我们需要修改对于编辑器数据（就是 json 格式数据）的操作逻辑，从原先的「数组插入」，改变为针对某个层级的操作，同时，组件遍历的逻辑也要有所更改。

实现细节

怎么吹

难点？

撤销重做

#### TS 要简单学一下

ts是js类型的超集 支持es6语法 支持面向对象编程的概念 比如说类 继承 泛型 接口

他是一种静态类型检查的语言 在编译阶段需要编译器编译成js运行

用了接口 枚举 和简单的类型批注

### 切图项目

#### 为什么要用style-components写CSS 相关对比

与其他常见方案相比，styled-components 的优点在于更好的组件化、动态样式和样式复用。另外，styled-components 还具有以下特点：

1. 零配置：styled-components 不需要配置，可以直接使用。
2. 无需考虑命名：styled-components 不需要考虑类名的命名，因为它会自动为每个组件生成一个唯一的类名。
3. 支持服务端渲染：styled-components 支持服务端渲染，可以在服务器端生成样式，并将样式与组件一起发送到客户端。
4. 支持多种 CSS 预处理器：styled-components 支持多种 CSS 预处理器，包括 Sass、Less 和 Stylus 等。

然而，styled-components 也有一些缺点，例如：

1. 学习成本：styled-components 与传统的 CSS 编写方式有较大的差异，需要一定的学习成本。
2. 性能问题：因为 styled-components 会将样式转换为类名，并通过 JavaScript 动态生成样式，所以可能会影响性能。不过，这个问题可以通过使用 styled-components 的 Server-Side Rendering（SSR）模式来解决。

#### antd 和 material ui对比

antd中后台

#### react状态管理方案对比

##### 原生hook

只要通过 useState 方法在根组件定义计数器的状态和改变状态的方法，并层层传递给子组件就可以了。

##### 自定义 Hook 写 useStore（）

自己写和 [usesyncexternalstore](https://reactjs.org/docs/hooks-reference.html#usesyncexternalstore) 对比 差了 hydration and time slicing

```
import { useCallback, useEffect, useState } from 'react';

// 创建一个 store 并返回一个包含 getState，setState 和 subscribe 方法的对象
const createStore = initialState => {
  let state = initialState; // 初始化状态
  const listeners = new Set(); // 用 Set 存储所有订阅的函数
  const getState = () => state; // 返回当前状态
  const setState = fn => { // 更新状态的方法
    state = fn(state); // 通过传入一个函数来更新状态
    listeners.forEach(l => l()); // 通知所有订阅者状态已更新
  }
  const subscribe = listener => { // 添加订阅者的方法
    listeners.add(listener); // 将订阅者添加到 Set 中
    return () => listeners.delete(listener); // 返回一个函数，用于取消订阅
  }

  return { getState, setState, subscribe }; // 返回一个对象，包含 getState，setState 和 subscribe 方法
}

// 自定义 hook，实现对 store 的订阅
const useStore = (store, selector) => {
  const [state, setState] = useState(() => selector(store.getState())); // 初始化状态，通过 selector 获取 store 中的指定状态
  useEffect(() => { // 订阅 store 的状态变化
    const callback = () => setState(selector(store.getState())); // 定义回调函数，更新状态并通知组件
    const unsubscribe = store.subscribe(callback); // 订阅 store 的状态变化
    callback(); // 初始化状态
    return unsubscribe; // 返回取消订阅的函数
  }, [store, selector]);
  return state; // 返回经过 selector 处理后的状态
}

// 创建一个 store 对象，初始状态包含 count 和 text 两个属性
const store = createStore({ count: 0, text: 'hello' });

const Counter = () => {
  const count = useStore(
    store,
    useCallback(state => state.count, [])
  );

  const inc = () => {
    store.setState(state => ({
      ...state,
      count: state.count + 1
    }))
  }

  return (
    <div>
      {count}
      <button onClick={inc}>+1</button>
    </div>
  )
}

const TextBox = () => {
  const text = useStore(
    store,
    useCallback(state => state.text, [])
  );

  const setText = e => {
    store.setState(state => ({
      ...state,
      text: e.target.value
    }))
  }

  return (
    <div>
      <input type="text" value={text} onChange={setText}/>
    </div>
  )
}

function App() {
  return (
    <div className="App">
      <Counter/>
      <Counter/>
      <TextBox/>
      <TextBox/>
    </div>
  );
}
```

例子：<https://www.youtube.com/watch?v=oPfSC5bQPR8&t=694s>

concurrent render 在渲染过程中会被中断。也就是说在使用 startTransition 或 Suspense 等一些并发功能时，React 可以暂停去做别的事情。在这些暂停之间，一些更新会更改用于渲染的数据，这可能会导致同一份数据在 UI 上展示出两种不同的值。

当使用 startTransition 启用并发渲染时，使用useref，ref可能会在渲染过程中进行更新，计算量很大时会产生不一样的值，造成tearing

库无法确保使用者是否开启并发渲染 所以要保证在这种情况下的安全

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1678354106961-e742334e-0181-4042-b4df-c854a05916ae.png)

用这个hook代码量小 启用并发渲染下是安全的 不用的话临界情况会有bug

在这个基础上，加上 shallow 和 middleware 的功能，基本就是 zustand 的源码了，用法也基本相似。

文档API ：<https://reactjs.org/docs/hooks-reference.html#usesyncexternalstore>

##### redux 和 toolkit 和 hook 相关

在一些复杂的应用 在一些地方需要用到大量的全局状态，应用状态更新频繁，更新的逻辑比较复杂

- [单一数据源](https://cn.redux.js.org/understanding/thinking-in-redux/three-principles#%E5%8D%95%E4%B8%80%E6%95%B0%E6%8D%AE%E6%BA%90)

- **整个应用的** [全局 state](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#state) **被储存在一棵 object tree 中，并且这个 object tree 只存在于唯一一个** [store](https://cn.redux.js.org/understanding/thinking-in-redux/glossary#store) **中。**

- [State 是只读的](https://cn.redux.js.org/understanding/thinking-in-redux/three-principles#state-%E6%98%AF%E5%8F%AA%E8%AF%BB%E7%9A%84)

- **唯一改变 state 的方法就是触发** [action](https://cn.redux.js.org/understanding/thinking-in-redux/glossary)**，action 是一个用于描述已发生事件的普通对象。**

- [使用纯函数来执行修改](https://cn.redux.js.org/understanding/thinking-in-redux/three-principles#%E4%BD%BF%E7%94%A8%E7%BA%AF%E5%87%BD%E6%95%B0%E6%9D%A5%E6%89%A7%E8%A1%8C%E4%BF%AE%E6%94%B9)

#### 常用的自定义 Hook

自定义hook原则：

① 驱动条件

② 顺序原则 不能在if里用hook

③ 条件限定 通过context取值处理返回会使浅比较失效 产生一系列问题 可以使用useref进行缓存

④ 考虑可变性

比如上面的例子🌰中，如果 defaultContext 中的 value 是可变的，那么如果还像上述用 useRef 这么写，就会造成 context 变化，得不到最新的 value 值的情况发生。

所以为了解决上述可变性的问题：

- 对于依赖于可变性状态的执行逻辑，可以用 useMemo 来处理。
- 对于可变性状态的执行副作用，可以用 useEffect 来处理。
- 对于依赖可变性状态的函数或者属性，可以用useCallback来处理。 于是需要把上述自定义 hooks 改版。

##### 防抖hook

第二个项目用到了 用节流去做监听滚动的优化 用在做一个滑动到一定位置有一个动画出现

```
import { useEffect, useState } from "react";
import { throttle } from "underscore"

export function useScrollPosition() {
  const [scrollX, setScrollX] = useState(0)
  const [scrollY, setScrollY] = useState(0)

  useEffect(() => {
    const handleScroll = throttle(function() {
      setScrollX(window.scrollX)
      setScrollY(window.scrollY)
    }, 100)
    window.addEventListener("scroll", handleScroll)
    return () => {
      window.removeEventListener("scroll", handleScroll)
    }
  }, [])

  return { scrollX, scrollY }
}
```

#### 写hook遇到的问题

<https://juejin.cn/post/6844904142968717319>

如果useEffect没有传入依赖数组 重新渲染的时候setInterval的回调函数的闭包包住的还是当时render的上下文，useState用setTimeout时候直接拿改变state的话就会获取到过期的state值 这个时候需要使用函数来更新state值（使其能获取到最新的值）

解决过期闭包最好的方法就是在useEffect中合理管理依赖变量，或者是在useState中使用函数更新状态。

能够访问其他函数内部变量的函数，被称为 **闭包**。

上面这个定义比较难理解，简单来说，**闭包就是函数内部定义的函数，被返回了出去并在外部调用**。

1. 编译阶段，变量和函数被声明，作用域即被确定。

#### 二次封装axios

- 针对单独接口的处理

- 请求前的参数处理：baseURL、timeout
- 请求后的返回值处理：使用拦截器，如果报错就return err

- 针对所有接口的处理：使用 .request

- Post
- Get
- Put
- Del

- 可以加一个拦截器做鉴权，防止用户未登录进行请求

#### 设计实现KeepAlive功能

keep-alive就是不销毁组件，或者队列达到了一定数量之后，再从队列里面删掉元素，维护一个数组数组里面存放组件，根据路由找对应的组件进行展示，通过css的样式把不想被看到的组件隐藏起来实现组件的隐藏与显示

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1677919056479-02112c55-0e4b-4cf4-a456-fc9fc31a62c0.png)

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1677919123114-730c62fe-a820-4e5b-b75d-2257eb6d0c74.png)

我们设计的这个工具库至少有三个对外的 api。

- 1 一个缓存组件的容器 KeepaliveItem。
- 2 一个全局的管理作用域 KeepaliveScope。
- 3 一个可以清除缓存的自定义 hooks useCacheDestroy。

用了这个就不必在低代码里面引入redux，在实习见到vue类似功能去新加

##### 核心原理

**控制 DOM 元素显示与隐藏**

本质上设置元素的 style 的 display 属性为 none

```
function hideInstance(){
    instance = instance;
    var style = instance.style; /* 获取元素 style */
    /* 设置元素的 style 的 display 属性为 none */
    if (typeof style.setProperty === 'function') {
        style.setProperty('display', 'none', 'important');
    } else {
        style.display = 'none';
    }
}
```

**保持 React 组件状态存活：**

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1677917738239-6dce5765-69b2-45aa-8668-d7e5823cb0db.png)

如何解决这个问题呢？答案实际很简单，就是让 Content 组件在 KeepaliveItem 之外渲染，那么在 KeepaliveItem 之外渲染，具体在哪里呢？上面提到在整个应用外层通过有一个缓存状态的作用域 KeepaliveScope ，把 context 交给 KeepaliveScope 去渲染挂载，就不会担心 KeepaliveItem 被卸载导致 context 也被卸载的情况。

**回传 DOM 元素**

##### 架构设计

上述分别从初始化缓存组件挂载，组件卸载，组件再次激活三个方向介绍了缓存的实现思路。我们接着看这三个过程中核心的实现细节。

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1677919022746-16b3017c-0c61-4377-b678-7cd32f647908.png)

设计出缓存状态：创建、激活、休眠、摧毁

##### KeepaliveScope

**const****KeepaliveContext** = **React**.**createContext**({})

**初始化阶段：**

初始化的时候，首先在 KeepaliveScope 形成一个渲染列表，这个列表用于渲染我们真正需要缓存的组件，并给每一个缓存的 item 设置自己的状态

**卸载组件阶段：**把 display 属性设置为 none

**再次挂载组件，启动缓存：**

当再次挂载的时候，keepaliveItem 可以通过 cacheId 来向 Scope 查询组件是否缓存过，因为已经缓存过，所以直接使用 ScopeItem 的状态和 dom 元素就可以了。

KeepaliveScope 具体实现：

```
const KeepaliveContext = React.createContext({})

function Scope({ children }) {
    /* 产生一个 keepalive 列表的管理器 */
    const keeper = useKeep()
    const { cacheDispatch, cacheList, hasAliveStatus } = keeper
    /* children 组合模式 */
    const renderChildren = children
    /* 处理防止 Scope 销毁带来的问题。 */
    useEffect(() => {
        return function () {
            try {
                for (let key in beforeScopeDestroy) {
                    beforeScopeDestroy[key]()
                }
            } catch (e) { }
        }
    }, [])
    const contextValue = useMemo(() => {
        return {
            /* 增加缓存 item | 改变 keepalive 状态 | 清除 keepalive  */
            cacheDispatch: cacheDispatch.bind(keeper),
            /* 判断 keepalive 状态 */
            hasAliveStatus: hasAliveStatus.bind(keeper),
            /* 提供给 */
            cacheDestroy: (payload) => cacheDispatch.call(keeper, { type: ACTION_DESTROY, payload })
        }
    }, [keeper])
    return <KeepaliveContext.Provider value={contextValue}>
        {renderChildren}
        { /* 用一个列表渲染  */ }
        {cacheList.map(item => <ScopeItem {...item} dispatch={cacheDispatch.bind(keeper)} key={item.cacheId} />)}
    </KeepaliveContext.Provider>
}

// 自定义 hook 
export const ACITON_CREATED    = 'created'       /* 缓存创建 */
export const ACTION_ACTIVE     = 'active'        /* 缓存激活 */
export const ACTION_ACTIVED    = 'actived'       /* 激活完成 */
export const ACITON_UNACTIVE   = 'unActive'      /* 缓存休眠 */
export const ACTION_UNACTIVED  = 'unActived'     /* 休眠完成 */
export const ACTION_DESTROY    = 'destroy'       /* 设置摧毁状态 */
export const ACTION_DESTROYED  = 'destroyed'     /* 摧毁缓存 */
export const ACTION_CLEAR      = 'clear'         /* 清除缓存 */
export const ACTION_UPDATE     = 'update'        /* 更新组件 */

class Keepalive {
    constructor(setState, maxLimit) {
        this.setState = setState
        this.maxLimit = maxLimit
        this.cacheList = []
        this.kid = -1
    }
    /* 暴露给外部使用的切换状态的接口 */
    cacheDispatch ({
        type,
        payload
    }) {
        this[type] && this[type](payload)
        type !== ACITON_CREATED && this.setState({})
    }
    /* 获取每一个 item 的状态 */
    hasAliveStatus (cacheId) {
        const index = this.cacheList.findIndex(item => item.cacheId === cacheId)
        if(index >=0 ) return this.cacheList[index].status
        return null
    }
    /* 删掉缓存 item 组件 */
    destroyItem(payload){
        const index = this.cacheList.findIndex(item => item.cacheId === payload)
        if(index === -1 ) return
        if(this.cacheList[index].status === ACTION_UNACTIVED ){
             this.cacheList.splice(index,1)
        }
    }
    /* 更新 item 状态 */
    [ACTION_UPDATE](payload){
        const { cacheId, children } = payload
        const index = this.cacheList.findIndex(item => item.cacheId === cacheId)
        if(index === -1 ) return
        this.cacheList[index].updater = {}
        this.cacheList[index].children = children
    }
    /* 初始化状态，创建一个item */
    [ACITON_CREATED](payload) {
        const {
            children,
            load,
            cacheId
        } = payload
        const cacheItem = {
            cacheId: cacheId || this.getKid(),
            load,
            status: ACITON_CREATED,
            children,
            updater:{}
        }
        this.cacheList.push(cacheItem)
    }
    /* 正在销毁状态 */
    [ACTION_DESTROY](payload) {
        if (Array.isArray(payload)) {
             payload.forEach(this.destroyItem.bind(this))
        } else {
             this.destroyItem(payload)
        }
    }
    /* 正在激活状态 */
    [ACTION_ACTIVE](payload){
        const { cacheId, load } = payload
        const index = this.cacheList.findIndex(item => item.cacheId === cacheId)
        if(index === -1 ) return
        this.cacheList[index].status = ACTION_ACTIVE
        this.cacheList[index].load = load
    }
}
/* 激活完成状态，正在休眠状态，休眠完成状态 */
[ACITON_UNACTIVE, ACTION_ACTIVED, ACTION_UNACTIVED].forEach(status => {
    Keepalive.prototype[status] = function (payload) {
        for (let i = 0; i < this.cacheList.length; i++) {
            if (this.cacheList[i].cacheId === payload) {
                this.cacheList[i].status = status
                break
            }
        }
    }
})

export default function useKeep(CACHE_MAX_DEFAULT_LIMIT) {
    const keeper = React.useRef()
    const [, setKeepItems] = React.useState([])
    if (!keeper.current) {
        keeper.current = new Keepalive(setKeepItems, CACHE_MAX_DEFAULT_LIMIT)
    }
    return keeper.current
}
```

##### ScopeItem

KeepaliveScope 中管理着每一个 ScopeItem ，ScopeItem 负责挂载真正的组件，形成真实 dom ，回传 dom。

##### keepaliveItem

KeepaliveItem 负责着组件缓存状态变更，还有就是与 Scope 的通信。

##### 总结

表单富文本希望保存

自定义hook 里面useref + 外面useContext

通过display：none， createProtal，createContext,定义状态的常量

- 1 一个缓存组件的容器 KeepaliveItem。
- 2 一个全局的管理作用域 KeepaliveScope。-createContext
- 3 一个可以清除缓存的自定义 hooks useCacheDestroy。

内容包在keepaliveitem里面，在kpalscope渲染，类暴露3个方法，删除缓存，查询状态，更新状态

KeepaliveItem 的核心逻辑是：

- 当 KeepaliveItem 第一次加载，所以应该没有缓存，直接调用 created 指令，创建一个 ScopeItem

- **const** first = **useRef**(false) 去判断

- 如果 KeepaliveItem 父组件更新，那么触发 update 来更新 updater 对象，让缓存的组件重新渲染。
- 当组件挂载的时候，会下发 active 指令，激活组件，接下来 ScopeItem 会把 dom 元素回传给 KeepaliveItem。当卸载的时候会下发 unActive 指令，dom 元素会重新插入到 document body 中，借此整个流程都走通了。

阿里终面版：

引入redux比较复杂，有额外的成本，而且一些dom的状态无法被保存比如说不由数据驱动而由js去操纵的

diaplay：none，让内容组件在kpalscope渲染：做法如下：

- 因为能够在 KeepaliveItem 中通过 children 属性获取到，
- 初始化的时候，首先在 KeepaliveScope 形成一个渲染列表，这个列表用于渲染我们真正需要缓存的组件，并给每一个缓存的 item 设置自己的状态

new Keepalive 状态管理器中会通过 cacheDispatch 方法来改变 item 的状态

## Vue 脚手架+组件库

![](https://cdn.nlark.com/yuque/0/2023/png/27092124/1681357826195-dbe97ef1-97a5-4393-b67f-af78ca040b99.png)

怎么去引入使用

#### 脚手架作用

统一开发规范，定制模板和集成一些工具，内置代码检测工具去保证代码的质量，提供一些常用的功能，像路由、状态管理、组件库

### 需求分析和架构设计

#### 需求分析

##### 抽奖功能需要哪些接口？

抽奖接口、用户信息接口、引导分享

埋点统计：PV/UV => 分享比例

##### 浅层需求

- 用户信息

- 登录（短信验证码登录）
- 注册
- 获取用户信息

- 作品

- 创建、保存、发布、获取作品信息、获取作品列表

- 模板

- 模板列表
- 使用模板创建

##### 深度需求

- 作品的管理

- 删除和恢复
- 转增（离职交接）
- 复制

- 作品统计

- 统计
- 分渠道统计，对运营人员非常重要——从哪个广告位PV高 url？channel=a， = b 进行分别统计

- 作品发布

- url不能变

- H5

- 分享——对业务增长负责

- 后台管理

- 数据统计
- 作品管理，能快速下线作品，防止有违规内容
- 用户管理，能快速冻结用户，防止有违规用户
- 模板管理，能控制哪些模块展示，哪些不展示

- 设为HOT，设为NEW，设为公开展示

#### 架构设计