# 36 数据类型与 typeof

> 对应视频：第 71–72 集 ｜ 模块：JavaScript 基础

## 一句话理解

数据类型就是**给数据"分类"**：这个抽屉里放的是数字、那个是文字、那个是"是/否"。

分不清类型，就会出现"1 + 1 = 11"这种反人类的计算结果。

## 一、8 种数据类型

**7 种原始类型（primitive）**：

| 类型 | 说明 | 例子 |
| --- | --- | --- |
| `Number` | 数字（整数、小数、NaN） | `10`、`3.14`、`-5` |
| `String` | 字符串（文字） | `"你好"`、`'abc'` |
| `Boolean` | 布尔（真假） | `true`、`false` |
| `Undefined` | 未定义（声明了没赋值） | `undefined` |
| `Null` | 空值（主动表示"没有"） | `null` |
| `Symbol` | 唯一标识（ES6） | `Symbol("id")` |
| `BigInt` | 超大整数（ES2020） | `123n` |

**1 种引用类型**：

| 类型 | 说明 | 例子 |
| --- | --- | --- |
| `Object` | 对象（包含数组、函数、日期、正则等） | `{}`、`[]`、`function(){}` |

## 二、Number 的几个特殊值

```js
let a = 10;         // 整数
let b = 3.14;       // 小数
let c = 1e3;        // 科学计数 = 1000
let d = 0.1 + 0.2;  // 0.30000000000000004 ← 浮点数精度问题，不是 bug

let e = NaN;        // Not a Number，"不是一个有效数字"
let f = Infinity;   // 无穷大（除以 0 得到）
let g = -Infinity;
```

**浮点数精度问题**是 JS 的通病（所有语言都有），比较时不要用 `===`：

```js
0.1 + 0.2 === 0.3            // false
Math.abs(0.1 + 0.2 - 0.3) < 1e-10   // true，用误差范围比较
```

**金额计算建议**：都以"分"为单位用整数算，或者用专门的库（如 `decimal.js`）。

**NaN 的特性**：

```js
NaN === NaN        // false ← 它不等于自己
Number.isNaN(NaN)  // true ← 正确的判断方式
isNaN("abc")       // true ← 会先转数字，容易误判，少用
```

## 三、String

```js
let s1 = "双引号";     // 最常用
let s2 = '单引号';     // 效果一样
let s3 = `反引号`;     // 模板字符串，能插变量、能换行

let multi = `第一行
第二行`;               // 反引号支持直接换行
```

**两边的引号要配对**，混用会报错：`"abc'` ❌

## 四、Boolean

```js
let isLogin = true;
let isEmpty = false;
```

只有这两个值。**"假值"和"真值"**（后面条件判断会用到）：

**假值（falsy）只有 8 个**：

```js
false
0
-0
0n          // BigInt 的 0
""          // 空字符串
null
undefined
NaN
```

**除了这些，其他都是真值**——包括 `"0"`、`[]`、`{}`、`"false"`！

```js
if ([]) console.log("空数组是真值！");     // 会打印
if ("false") console.log("字符串也是真值"); // 会打印
```

这是很多 bug 的来源：一个空数组判断"有没有数据"，用 `if (arr)` 永远为真。

## 五、null 和 undefined 的区别

| | `undefined` | `null` |
| --- | --- | --- |
| 来源 | 系统给的（没赋值） | 人为给的（主动置空） |
| 类型 | `"undefined"` | `"object"` |
| 转数字 | `NaN` | `0` |
| 常见场景 | 变量声明未赋值、函数没 return、取不存在的属性 | 表示"我确实没有这个东西" |

```js
let a;                    // undefined
let b = null;             // 主动置空

function fn() {}          // 没 return，调用得到 undefined

const obj = {};
obj.notExist;             // undefined

JSON.parse("null");       // null
```

**实践建议**：

- 变量声明了还没值 → 让它保持 `undefined`
- 要明确表示"这里就是空的"（比如接口返回无数据）→ 用 `null`
- 判断时用 `x == null` 可以同时命中 `null` 和 `undefined`（这是 `==` 的少数正当用途）

## 六、typeof 运算符

```js
typeof 10           // "number"
typeof "abc"        // "string"
typeof true         // "boolean"
typeof undefined    // "undefined"
typeof null         // "object"  ← 著名的历史遗留 bug
typeof {}           // "object"
typeof []           // "object"
typeof function(){} // "function"
typeof Symbol()     // "symbol"
typeof 10n          // "bigint"
```

**三个必须记住的坑**：

1. **`typeof null === "object"`**：JS 出生时的设计失误，改不了（改了会破坏无数老代码）
2. **`typeof` 数组也是 `"object"`**：判断数组要用 `Array.isArray()`
3. **`typeof` 函数是 `"function"`**：函数是特殊的对象

## 七、怎么正确判断类型

```js
// 数字
typeof x === "number" && !Number.isNaN(x)

// 字符串
typeof x === "string"

// 数组（唯一可靠）
Array.isArray(x)

// 对象（排除数组和 null）
x !== null && typeof x === "object" && !Array.isArray(x)

// 函数
typeof x === "function"

// 数字（含小数）
Number.isInteger(x)      // 是否整数
Number.isFinite(x)       // 是否有限数（排除 NaN、Infinity）
```

## 八、类型转换

**显式转换（推荐，清楚）**：

```js
Number("10")     // 10
Number("")       // 0
Number("abc")    // NaN
Number(true)     // 1

parseInt("10px")  // 10 ← 遇到非数字就停，做宽高解析常用
parseFloat("3.14m") // 3.14

String(123)        // "123"
(123).toString()   // "123"

Boolean(0)         // false
Boolean("0")       // true ← 非空字符串都是真
```

**隐式转换（危险，要认识它）**：

```js
"1" + 1      // "11" ← + 号遇到字符串变拼接
"1" - 1      // 0    ← - 号强制转数字
"2" * "3"    // 6
"5" / "abc"  // NaN
true + 1     // 2    ← true 转成 1
```

**一句话规则**：`+` 有字符串就拼接，其他算术运算符都强制转数字。

## 九、实战：表单取值

```js
const input = document.getElementById("age").value;  // 永远是字符串
const age = Number(input);      // 必须显式转
if (Number.isNaN(age)) {
  console.log("你输的不是数字");
}
```

## 容易踩的坑

- ❌ 以为 `"0"` 是假值 → 它是真值
- ❌ 用 `if (arr.length)` 判断"有没有数据" → 长度 0 是假值，这样是对的；但用 `if (arr)` 就永远真
- ❌ 用 `typeof` 判断数组 → 得到 `"object"`
- ❌ 用 `NaN === NaN` 判断 → 永远 false
- ❌ 用 `0.1 + 0.2 === 0.3` 做金额校验 → 精度问题
- ❌ 表单值没转数字就相加 → 字符串拼接
- ❌ `null` 和 `undefined` 混用 → 逻辑判断时常漏一个

## 动手练一练

1. 用 `typeof` 打印 8 种类型的值，特别注意 `null` 和数组
2. 判断一个变量是不是数组，分别用 `typeof` 和 `Array.isArray`，对比结果
3. 打印 `0.1 + 0.2`，看看到底是多少
4. 测试 `if ("0")`、`if ([])`、`if (0)` 三者的真假
5. 写一个表单，输入两个数字，输入框取值后相加，验证字符串拼接的坑，再修好

## 更多示例：一张表跑完 8 种类型

```js
const samples = [
  42, "abc", true, undefined, null, Symbol("s"), 10n, {}, [], function () {}
];

samples.forEach(v => console.log(String(v).padEnd(22), typeof v));
```

输出里特别注意两行：`null → object`、`[] → object`。

## 更多示例：表单取值必须转类型

```html
<input id="price" value="19.9">
<input id="count" value="3">
<p id="out"></p>

<script>
  const price = document.getElementById("price").value;   // "19.9"，字符串！
  const count = document.getElementById("count").value;   // "3"，字符串！

  console.log(price * count);            // 59.7，乘号强制转数字，没问题
  console.log(price + count);            // "19.93"，加号变拼接！

  const total = Number(price) * Number(count);
  document.getElementById("out").textContent = `总价：￥${total.toFixed(2)}`;
</script>
```

## 更多示例：假值只有 8 个

```js
[false, 0, -0, 0n, "", null, undefined, NaN]
  .forEach(v => console.log(v, Boolean(v)));     // 全部 false

// 这几个都是"真"
["0", [], {}, "false", -1, " "].forEach(v => console.log(v, Boolean(v)));
```

## 更多示例：金额别用浮点直接比

```js
console.log(0.1 + 0.2);                       // 0.30000000000000004
console.log((0.1 + 0.2).toFixed(2));          // "0.30"，展示时修正
console.log(Math.round((0.1 + 0.2) * 100) / 100);   // 0.3，先放大成整数再算
```
