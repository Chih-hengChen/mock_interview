# 高频 this 指向面试题√

> slug: tg2m33dmgulysz4k

**本篇是this指向的代码输出题，之前的输出题旨在精简，本次足量，题目顺序****不按****难度考频递增**

## **题目 1：普通函数 vs 箭头函数**

```
const obj = {
  name: 'Alice',
  regular: function() { console.log(this.name); },
  arrow: () => { console.log(this.name); }
};
obj.regular(); // ?
obj.arrow();   // ?
```

**答案：**

- `obj.regular()` → `'Alice'`
- `obj.arrow()` → `undefined`（浏览器全局可能是 `window.name`）

**解析：**

1. **普通函数**`regular`：

- 调用方式是 `obj.regular()`。
- 普通函数的 this 取决于调用的对象。
- 这里调用者是 `obj`，所以 `this === obj`。

2. **箭头函数**`arrow`：

- 箭头函数没有自己的 this，它会继承定义时的上下文。
- 定义在对象字面量中，并不创建自己的 this，而是外层作用域（通常是全局或模块作用域）。
- 所以输出 `undefined`（严格模式下）。

**面试提示：**  
箭头函数适合在回调中使用，因为不会改变 this。

## **题目 2：函数调用 vs 对象方法调用**

```
function show() { console.log(this.value); }
const obj = { value: 42, show: show };
const fn = obj.show;
obj.show(); // ?
fn();       // ?
```

**答案：**

- `obj.show()` → `42`
- `fn()` → `undefined`（严格模式下）或 `window.value`（非严格模式）

**解析：**

1. `obj.show()`：

- 调用方式是“对象方法调用”，this 指向 `obj`。

2. `fn()`：

- 函数赋值后，直接调用成为普通函数，this 默认指向全局对象（严格模式下 undefined）。

3. **关键点：** this 的指向 **由调用方式决定**，而不是定义位置。

## **题目 3：构造函数内箭头函数**

```
function Person(name) {
  this.name = name;
  this.say = () => { console.log(this.name); }
}
const p = new Person('Bob');
p.say(); // ?
```

**答案：**`'Bob'`

**解析：**

1. 构造函数中 `this` 指向新创建的实例。
2. 箭头函数 `say` 绑定定义时的 this，也就是构造函数内部的 this → 实例 `p`。
3. **普通函数 vs 箭头函数区别：**

- 如果 `say` 是普通函数，直接调用也会绑定到实例。
- 箭头函数保证在任何情况下 this 都是实例，不会被重绑定。

## **题目 4：setTimeout 中普通函数**

```
const obj = {
  name: 'Charlie',
  say: function() {
    setTimeout(function() { console.log(this.name); }, 0);
  }
};
obj.say(); // ?
```

**答案：**`undefined`

**解析：**

1. `setTimeout` 回调是普通函数。
2. 普通函数 this 默认指向全局对象（浏览器 window，Node.js global）。
3. 因为严格模式下全局对象没有 `name`，输出 `undefined`。
4. **解决方法：**

- 使用箭头函数继承父作用域的 this：

```
setTimeout(() => { console.log(this.name); }, 0);
```

- 或用 `.bind(this)`：

```
setTimeout(function() { console.log(this.name); }.bind(this), 0);
```

## **题目 5：setTimeout 中箭头函数**

```
const obj = {
  name: 'Charlie',
  say: function() {
    setTimeout(() => { console.log(this.name); }, 0);
  }
};
obj.say(); // ?
```

**答案：**`'Charlie'`

**解析：**

1. 箭头函数不绑定自己的 this，它继承定义时的 this。
2. 定义在 `say` 方法内部，所以 this 指向 `obj`。
3. **面试点：**

- 这是考察**箭头函数 vs 普通函数在异步回调中的 this 指向**。
- 常用于事件处理、Promise、定时器中避免手动 bind。

## **题目 6：对象方法解构**

```
const obj = {
  value: 100,
  getValue() { return this.value; }
};

const { getValue } = obj;
console.log(getValue()); // ?
```

**答案：**`undefined`

**解析：**

1. 解构后 `getValue` 变成普通函数。
2. 普通函数调用，严格模式下 this 指向 `undefined`，非严格模式下指向全局对象。
3. **面试陷阱：**

- 很多人以为 `getValue()` 仍然能访问 obj.value，其实不行。

4. **改写让 this 指向 obj：**

```
const boundGet = getValue.bind(obj);
console.log(boundGet()); // 100
```

## **题目 7：多层嵌套函数**

```
const obj = {
  a: 1,
  foo() {
    function bar() { console.log(this.a); }
    const baz = () => console.log(this.a);
    bar();
    baz();
  }
};
obj.foo(); // ?
```

**答案：**

- `bar()` → `undefined`
- `baz()` → `1`

**解析：**

1. `bar` 是普通函数，调用时 this 指向全局。
2. `baz` 是箭头函数，继承了 `foo` 的 this → 指向 obj。
3. **面试陷阱：**

- 嵌套函数内部使用 this 时，必须判断是普通函数还是箭头函数。

4. **常见解决方法：**

- `var self = this`，或者箭头函数，或者 bind。

## **题目 8：bind 与多次绑定**

```
function f() { console.log(this.x); }
const obj1 = { x: 1 };
const obj2 = { x: 2 };

const fn = f.bind(obj1).bind(obj2);
fn(); // ?
```

**答案：**`1`

**解析：**

1. bind 会创建一个新的函数，并永久绑定 this。
2. 第二次 bind 对新函数无效。
3. **面试陷阱：**

- 很多人误以为后一次 bind 会覆盖前一次。

## **题目 9：箭头函数与 call/apply**

```
const obj = { x: 10 };
const arrow = () => console.log(this.x);
arrow.call(obj); // ?
```

**答案：**`undefined`

**解析：**

1. 箭头函数的 this 在定义时就固定，不能被 call/apply/bind 改变。
2. **面试陷阱：**

- 新手看到 call 就以为能改变 this。

## **题目 10：事件回调 this**

```
<button id="btn">Click</button>
  <script>
  const obj = { name: 'Gina' };

document.getElementById('btn').addEventListener('click', function() {
  console.log(this.id);
});

document.getElementById('btn').addEventListener('click', () => {
  console.log(this.name);
});
</script>
```

**答案：**

- 普通函数 → `'btn'`
- 箭头函数 → `undefined`（this 指向外层作用域，浏览器全局）

**解析：**

1. DOM 事件中，**普通函数 this 指向触发事件的元素**。
2. 箭头函数继承外层作用域 this，不指向触发元素。
3. **面试提示：**

- 事件回调中 this 的指向取决于函数类型。
- 如果想让箭头函数也能访问事件元素，可以使用 event.target。

## **题目 11：类方法与箭头函数**

```
class A {
  constructor(name) {
    this.name = name;
  }
  sayHi() {
    console.log(this.name);
  }
  sayArrow = () => {
    console.log(this.name);
  }
}

const a = new A('Henry');
const { sayHi, sayArrow } = a;
sayHi();    // ?
sayArrow(); // ?
```

**答案：**

- `sayHi()` → `undefined`
- `sayArrow()` → `'Henry'`

**解析：**

1. `sayHi` 是普通方法，解构赋值后直接调用 → this 指向全局（严格模式下 undefined）。
2. `sayArrow` 是类实例的箭头函数属性，定义时绑定了实例的 this → 调用无论如何都指向实例。
3. **面试陷阱：**

- 类属性箭头函数可以避免解构导致 this 丢失。

## **题目 12：对象嵌套方法**

```
const obj = {
  x: 1,
  nested: {
    x: 2,
    foo() { console.log(this.x); }
  }
};

const bar = obj.nested.foo;
obj.nested.foo(); // ?
bar();            // ?
```

**答案：**

- `obj.nested.foo()` → `2`
- `bar()` → `undefined`

**解析：**

1. 对象方法调用 → this 指向调用它的对象 → `nested`。
2. 函数赋值后直接调用 → this 指向全局（严格模式下 undefined）。
3. **面试陷阱：**

- 多层嵌套时，调用者对象不同，this 也不同。

## **题目 13：setTimeout 与箭头函数继承**

```
const obj = {
  name: 'Ivy',
  delay() {
    setTimeout(() => {
      console.log(this.name);
    }, 0);
  }
};
const fn = obj.delay;
fn(); // ?
```

**答案：**`undefined`

**解析：**

1. `fn = obj.delay` → 解构赋值，直接调用 → this 指向全局。
2. 虽然箭头函数继承 this，但继承的是 delay 函数内部 this → delay 直接调用，this 指向全局。
3. **正确使用：**

```
obj.delay(); // 'Ivy'
```

## **题目 14：箭头函数嵌套普通函数**

```
const obj = {
  x: 5,
  foo: () => {
    function bar() {
      console.log(this.x);
    }
    bar();
  }
};
obj.foo(); // ?
```

**答案：**`undefined`

**解析：**

1. `foo` 是箭头函数 → this 继承外层（全局）。
2. `bar` 是普通函数 → this 指向全局（严格模式下 undefined）。
3. **面试点：**

- 外层箭头函数并不影响内层普通函数的 this。

## **题目 15：事件回调与箭头函数结合**

```
const obj = {
  name: 'Jack',
  init() {
    document.body.addEventListener('click', function() {
      console.log(this); // A
    });

    document.body.addEventListener('click', () => {
      console.log(this); // B
    });
  }
};

obj.init();
```

**答案：**

- `A` → 触发事件的元素 `document.body`
- `B` → `obj`

**解析：**

1. 普通函数事件回调 → this 指向触发事件的元素。
2. 箭头函数事件回调 → 继承 init 方法的 this → 指向 obj。
3. **面试坑点：**

- 箭头函数可以“锁定”对象上下文，普通函数则取决于事件触发目标。

## **题目 16：Promise / async 回调中的 this**

```
const obj = {
  val: 5,
  async foo() {
    await Promise.resolve();
    console.log(this.val);
  }
};
const fn = obj.foo;
fn(); // ?
obj.foo(); // ?
```

**答案：**

- `fn()` → `undefined`
- `obj.foo()` → `5`

**解析：**

1. `fn = obj.foo` → 直接调用 → this 指向全局（严格模式 undefined）。
2. async 函数内部的 this **不会改变**，箭头函数和 async 内部也继承调用时 this。
3. **面试点：** async / Promise 内部 this 继承 async 函数的调用 this，而不是全局。

## **题目 17：对象多层嵌套 + 解构 + 箭头函数**

```
const obj = {
  a: 1,
  nested: {
    b: 2,
    fn: () => console.log(this.a)
  }
};

const { fn } = obj.nested;
fn(); // ?
obj.nested.fn(); // ?
```

**答案：**

- `fn()` → `undefined`
- `obj.nested.fn()` → `undefined`

**解析：**

1. `fn` 是箭头函数，定义时继承 **obj.nested 的外层作用域** → 全局 / 模块。
2. this 不会因对象调用而变化。
3. **面试陷阱：**

- 对象嵌套 + 箭头函数时，this 并不指向调用者对象，而是定义环境。