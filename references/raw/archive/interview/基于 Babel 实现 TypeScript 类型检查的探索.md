# 基于 Babel 实现 TypeScript 类型检查的探索

> slug: eahimchtm87dxhgt

## 引言

我们知道，Babel 能够解析 TypeScript 语法，这让不少开发者好奇：是否可以基于 Babel 来实现类型检查？通常，我们都是使用 `tsc`（TypeScript 编译器）来完成类型检查，但它背后具体做了什么呢？本文将带你一步步理解类型、类型检查的原理，以及如何用 Babel 来实现一个简单版的 TypeScript 类型检查器。

## 什么是类型？

类型代表了变量存储的内容及其操作约束。类型不仅决定了这块内存需要多少空间，还决定了可以对它进行哪些操作。

举例来说：

- `number` 和 `boolean` 会分配不同字节数的内存；
- `Date` 和 `String` 也能调用各自不同的方法。

类型是一种可能性，它告诉我们可以在这块内存放什么内容，以及允许执行的操作。

类型有两种形式：

- **动态类型**：在运行时确定，比如 JavaScript 的变量类型可以变化；
- **静态类型**：在编译期间就明确类型信息，比如 TypeScript。

静态类型让我们在代码编写阶段就能发现错误，提前避免 bug，提升代码的可维护性。这正是 TypeScript 越来越受欢迎的原因。

## 类型检查的原理

类型检查的核心是检查变量的值是否符合声明的类型。要理解代码内容，我们首先需要将代码转换成抽象语法树（AST），因此类型检查本质上是对 AST 结构的分析与验证。

举个简单的例子：

```
let name: string;
name = 111; // 这里的赋值就有类型错误
```

类型检查器会检测到 `name` 声明为 `string`，但被赋值了 `number`，从而报错。

当涉及到泛型或者高级类型，类型检查器需要先解析类型参数，确定具体类型，再与实际代码进行对比。

## 用 Babel 实现简单的类型检查

### 1. 解析代码生成 AST

我们可以利用 Babel 的 `@babel/parser`，开启 TypeScript 插件，将代码解析成 AST：

```
const parser = require('@babel/parser');

const sourceCode = `
  let name: string;
  name = 111;
`;

const ast = parser.parse(sourceCode, {
  plugins: ['typescript']
});
```

### 2. 获取变量类型信息

Babel 提供了访问作用域和类型注解的 API，可以拿到变量声明的类型和赋值表达式右侧的类型：

```
AssignmentExpression(path) {
  const leftBinding = path.scope.getBinding(path.get('left'));
  const leftType = leftBinding.path.get('id').getTypeAnnotation();
  const rightType = path.get('right').getTypeAnnotation();
  // 需要将类型对象转换为字符串表示
}
```

### 3. 类型字符串化与对比

我们定义一个辅助函数，将 Babel 的类型节点转成 `string`，例如 `"string"`、`"number"`：

```
function resolveType(typeNode) {
  const map = {
    TSStringKeyword: 'string',
    TSNumberKeyword: 'number',
  };
  if (typeNode.type === 'TSTypeAnnotation') {
    return map[typeNode.typeAnnotation.type];
  }
  return undefined;
}
```

然后，直接比较左右两边的类型是否一致，不一致则报错。

### 4. 美化错误信息

借助 `@babel/code-frame`，我们能打印出带有代码高亮的错误提示，让报错信息更友好：

```
path.get('right').buildCodeFrameError(`${rightType} cannot assign to ${leftType}`, Error);
```

### 5. 收集所有错误统一输出

通过 Babel 插件的 `pre` 和 `post` 钩子，我们可以收集整个文件的错误，最后统一打印：

```
pre(file) {
  file.set('errors', []);
},
visitor: {
  AssignmentExpression(path, state) {
    // 收集错误到 file 中
  }
},
post(file) {
  console.log(file.get('errors'));
}
```

## 进阶：函数调用参数类型检查

函数调用的参数类型检查思路类似：

1. 找到调用的函数声明；
2. 获取函数参数的类型注解；
3. 逐个对比调用参数类型是否符合声明参数类型。

```
CallExpression(path, state) {
  const calleeName = path.get('callee').toString();
  const functionDeclarePath = path.scope.getBinding(calleeName).path;
  const declareParamsTypes = functionDeclarePath.get('params').map(param => resolveType(param.getTypeAnnotation()));

  const argumentTypes = path.get('arguments').map(arg => resolveType(arg.getTypeAnnotation()));

  argumentTypes.forEach((type, index) => {
    if (type !== declareParamsTypes[index]) {
      // 报错
    }
  });
}
```

## 支持泛型类型检查

泛型是类型参数化的体现。实现泛型类型检查需要：

- 从函数调用中获取传入的类型参数；
- 将泛型参数映射为实际类型；
- 在函数声明中用具体类型替换泛型参数，再做类型检查。

```
const realTypes = path.node.typeParameters.params.map(item => resolveType(item));
const functionDeclarePath = path.scope.getBinding(calleeName).path;
const realTypeMap = {};
functionDeclarePath.node.typeParameters.params.forEach((param, i) => {
  realTypeMap[param.name] = realTypes[i];
});
const declareParamsTypes = functionDeclarePath.get('params').map(param => resolveType(param.getTypeAnnotation(), realTypeMap));
```

## 支持高级类型计算

TypeScript 支持条件类型等高级类型，例如：

```
type Res<Param> = Param extends 1 ? number : string;
```

实现这类类型，需要对类型 AST 进行求值：

- 判断条件（`Param extends 1`）是否成立；
- 根据结果返回对应类型。

求值函数示例：

```
function typeEval(node, params) {
  let checkType;
  if(node.checkType.type === 'TSTypeReference') {
    checkType = params[node.checkType.typeName.name];
  } else {
    checkType = resolveType(node.checkType);
  }
  const extendsType = resolveType(node.extendsType);
  if (checkType === extendsType) {
    return resolveType(node.trueType);
  } else {
    return resolveType(node.falseType);
  }
}
```

有了最终类型后，类型检查过程与泛型类似。

## 小小总结

- **类型定义了变量存储的数据和操作能力；静态类型使我们能在编译期间捕获错误。**
- **类型检查通过解析 AST，比较变量声明类型与实际使用类型来实现。**
- **Babel 解析 TypeScript 语法，可以用它来做简单的类型检查。**
- **支持泛型和高级类型则需要更复杂的类型替换和类型计算。**
- **实现完整的 TypeScript 类型检查器非常复杂，但核心思路其实并不难理解。**

本文通过简单示例展示了基于 Babel API 如何逐步实现类型检查，并了解理解类型检查器的底层原理。