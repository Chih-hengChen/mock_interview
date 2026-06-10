# 编码题题库

面试时从中选 1-2 题，优先选与候选人技术栈匹配的题目。

## 1. 事件循环输出顺序分析

```javascript
console.log('1');
setTimeout(() => {
  console.log('2');
  Promise.resolve().then(() => {
    console.log('3');
  });
}, 0);
Promise.resolve().then(() => {
  console.log('4');
  setTimeout(() => {
    console.log('5');
  }, 0);
});
console.log('6');
```

答案：1, 6, 4, 2, 3, 5

追问：
- "Promise.then 和 setTimeout 分别是宏任务还是微任务？谁先执行？"
- "如果换成 async/await，执行顺序会变吗？"

## 2. Promise 串行执行

```javascript
const tasks = [
  () => Promise.resolve(1),
  () => Promise.resolve(2),
  () => Promise.resolve(3),
];

// 实现串行执行，返回结果数组 [1, 2, 3]
```

参考实现：
```javascript
function serial(tasks) {
  const results = [];
  return tasks.reduce((chain, task) => {
    return chain.then(() => task()).then(val => {
      results.push(val);
      return results;
    });
  }, Promise.resolve());
}
```

追问：
- "如果其中一个 task 失败了怎么处理？"
- "怎么加一个超时控制？"

## 3. 并发限制的异步调度器

```javascript
class Scheduler {
  constructor(maxCount) {
    // 实现
  }
  add(promiseCreator) {
    // 实现：最多同时执行 maxCount 个任务
  }
}

const scheduler = new Scheduler(2);
const addTask = (time, order) => {
  scheduler.add(() => new Promise(resolve => setTimeout(resolve, time)))
    .then(() => console.log(order));
};

addTask(1000, '1');
addTask(500, '2');
addTask(300, '3');
addTask(400, '4');
// 输出顺序：2, 3, 1, 4
```

## 4. 手写 reduce

```javascript
Array.prototype.myReduce = function(callback, initialValue) {
  if (this == null) throw new TypeError('...');
  if (typeof callback !== 'function') throw new TypeError('...');

  const array = Object(this);
  let accumulator = initialValue;
  let startIndex = 0;

  if (accumulator === undefined) {
    if (array.length === 0) throw new TypeError('Reduce of empty array with no initial value');
    accumulator = array[0];
    startIndex = 1;
  }

  for (let i = startIndex; i < array.length; i++) {
    if (i in array) {
      accumulator = callback(accumulator, array[i], i, array);
    }
  }

  return accumulator;
};
```

追问：
- "如果数组是稀疏的（有空洞），你的实现怎么处理？"
- "reduceRight 和 reduce 的区别？"

## 5. 手写防抖

```javascript
function debounce(fn, delay, immediate = false) {
  let timer = null;

  return function(...args) {
    if (timer) clearTimeout(timer);

    if (immediate && !timer) {
      fn.apply(this, args);
    }

    timer = setTimeout(() => {
      if (!immediate) fn.apply(this, args);
      timer = null;
    }, delay);
  };
}
```

## 6. 手写节流

```javascript
function throttle(fn, interval) {
  let lastTime = 0;

  return function(...args) {
    const now = Date.now();
    if (now - lastTime >= interval) {
      lastTime = now;
      fn.apply(this, args);
    }
  };
}
```

追问：
- "防抖和节流分别适用什么场景？"
- "懒加载的滚动监听应该用哪个？为什么？"

## 7. 三栏布局

要求：中间栏先加载（DOM 顺序在前）、宽度随内容自适应且最小 300px、左右栏固定 200px。

```html
<div class="container">
  <div class="center">中间内容</div>
  <div class="left">左侧</div>
  <div class="right">右侧</div>
</div>
```

方案一：float + 负 margin（双飞翼布局）
```css
.center { float: left; width: 100%; min-width: 300px; }
.left { float: left; width: 200px; margin-left: -100%; }
.right { float: left; width: 200px; margin-left: -200px; }
```

方案二：flex
```css
.container { display: flex; }
.left, .right { flex: 0 0 200px; }
.center { flex: 1; min-width: 300px; order: -1; }
```

追问：
- "如果要求中间栏内容区域不被左右遮挡呢？"
- "圣杯布局和双飞翼布局的区别？"

## 8. React Hooks 执行分析

```javascript
function App() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    console.log('effect', count);
    return () => console.log('cleanup', count);
  }, [count]);

  const handleClick = () => {
    setCount(c => c + 1);
    setCount(c => c + 1);
    console.log('click', count);
  };

  return <button onClick={handleClick}>{count}</button>;
}
```

问题：点击按钮后，console 输出的顺序和值分别是什么？

答案：
1. "click" 0（闭包捕获的是当前渲染的 count）
2. "cleanup" 0（清理上一次 effect，count 是上一次的值）
3. "effect" 2（两次 setCount 批处理后 count 变为 2）

追问：
- "为什么 click 打印的是 0 而不是 2？"
- "如果想拿到最新的 count 怎么办？"

## 9. 实现 Promise.all

```javascript
Promise.myAll = function(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let count = 0;
    const len = promises.length;

    if (len === 0) {
      resolve(results);
      return;
    }

    promises.forEach((p, i) => {
      Promise.resolve(p).then(val => {
        results[i] = val;
        count++;
        if (count === len) resolve(results);
      }).catch(reject);
    });
  });
};
```

追问：
- "Promise.allSettled 和 Promise.all 的区别？"
- "如果有一个 promise 永远不 resolve，Promise.all 会怎样？"

## 10. 发布订阅模式

```javascript
class EventEmitter {
  constructor() {
    this.events = {};
  }

  on(event, listener) {
    if (!this.events[event]) this.events[event] = [];
    this.events[event].push(listener);
    return this;
  }

  emit(event, ...args) {
    if (!this.events[event]) return false;
    this.events[event].forEach(listener => listener(...args));
    return true;
  }

  off(event, listener) {
    if (!this.events[event]) return this;
    this.events[event] = this.events[event].filter(l => l !== listener);
    return this;
  }

  once(event, listener) {
    const wrapper = (...args) => {
      listener(...args);
      this.off(event, wrapper);
    };
    this.on(event, wrapper);
    return this;
  }
}
```

追问：
- "once 方法是怎么实现只触发一次的？"
- "如果有多个 listener 监听同一个事件，触发顺序是什么？"
