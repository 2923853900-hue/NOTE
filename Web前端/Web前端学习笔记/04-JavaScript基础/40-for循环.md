# 40 for 循环

> 对应视频：第 81–82 集 ｜ 模块：JavaScript 基础

## 一句话理解

for 循环就是**"重复做同一件事，直到条件不成立"**：跑圈、点名、累加，本质都是"一遍遍来"。

代码里最典型的场景：遍历列表、批量生成、累加求和。

## 基本语法

```js
for (初始化; 条件; 步进) {
  // 循环体
}
```

```js
for (let i = 0; i < 5; i++) {
  console.log(i);       // 输出 0 1 2 3 4
}
```

三段拆开：

| 位置 | 内容 | 说明 |
| --- | --- | --- |
| 第一段 | `let i = 0` | **只在开始执行一次** |
| 第二段 | `i < 5` | **每轮开始前判断一次**，真才进循环 |
| 第三段 | `i++` | **每轮结束后执行一次** |

**执行顺序**（背下来）：

```
初始化 i=0
 → 判断 i<5 真
 → 执行循环体
 → i++ (i=1)
 → 判断 i<5 真
 → 执行循环体
 → ...
 → 判断 i<5 假 → 结束
```

## 为什么从 0 开始：数组下标

```js
const arr = ["a", "b", "c"];

for (let i = 0; i < arr.length; i++) {
  console.log(arr[i]);   // a b c
}
```

**数组下标从 0 开始**，所以循环也从 0 开始，条件是 `i < arr.length`（不是 `<=`）。

**写成 `i <= arr.length` 会怎样**：最后一次 `arr[3]` 是 `undefined`，输出里多一个 `undefined`。这是常见 bug。

## 累加 / 求和的经典写法

```js
let sum = 0;                    // 1. 准备一个"容器"，初始值不能忘
for (let i = 1; i <= 100; i++) {
  sum += i;                     // 2. 每轮往里加
}
console.log(sum);               // 5050
```

**注意初始值**：

```js
let total = 0;   // 求和用 0
let product = 1; // 求积用 1（用 0 会永远是 0）
```

## 遍历并拼接

```js
const names = ["小明", "小红", "小刚"];
let text = "";

for (let i = 0; i < names.length; i++) {
  text += names[i] + "、";       // 每轮拼一段
}
console.log(text);               // "小明、小红、小刚、"
```

**末尾多一个分隔符**是常见问题，解决方式：

```js
// 方案一：判断是不是最后一个
for (let i = 0; i < names.length; i++) {
  text += names[i];
  if (i < names.length - 1) text += "、";
}

// 方案二：用 join（最省事）
console.log(names.join("、"));
```

## 批量生成 DOM

```js
const list = document.getElementById("list");
let html = "";

for (let i = 1; i <= 10; i++) {
  html += `<li>第 ${i} 项</li>`;   // 先拼成一个字符串
}
list.innerHTML = html;             // 最后一次写进页面
```

**为什么要先拼再一次性赋值**：在循环里每次 `innerHTML +=` 都会触发页面重绘，10 次还行，1000 次会卡。

## 嵌套循环

```js
// 九九乘法表
for (let i = 1; i <= 9; i++) {
  for (let j = 1; j <= i; j++) {
    document.write(`${j}×${i}=${i * j}　`);
  }
  document.write("<br>");
}
```

**规则**：外层循环一次，内层完整跑一轮。所以总次数是 `外 × 内`。

```js
for (let i = 1; i <= 3; i++) {
  for (let j = 1; j <= 3; j++) {
    console.log(i, j);   // 1-1 1-2 1-3 2-1 2-2 2-3 3-1 ...
  }
}
```

**注意变量名**：嵌套时不要都用 `i`，内层用 `j`、`k`。

## 三种写法变体

**1. 省略某一段（能跑但不推荐）**

```js
let i = 0;
for (; i < 5; ) { console.log(i); i++; }   // 把 init/步进挪外面
```

**2. 无限循环（配合 break）**

```js
for (;;) {
  if (someCondition) break;
}
```

**3. 遍历数组的现代写法**

```js
const arr = [10, 20, 30];

// for...of：直接拿值，最推荐
for (const v of arr) console.log(v);

// forEach：拿值和下标
arr.forEach((v, i) => console.log(i, v));

// for...in：拿"键"（数组里是下标字符串）
for (const i in arr) console.log(i);   // "0" "1" "2"
```

| 写法 | 拿到什么 | 能 break 吗 | 适合 |
| --- | --- | --- | --- |
| `for (i=0;...)` | 下标 | ✅ | 需要下标、需要控制步长 |
| `for...of` | 值 | ✅ | 遍历数组/字符串（推荐） |
| `forEach` | 值+下标 | ❌ | 纯遍历、不想中断 |
| `for...in` | 键 | ✅ | 遍历对象属性（别用于数组） |

## 倒序循环

```js
for (let i = arr.length - 1; i >= 0; i--) {
  console.log(arr[i]);
}
```

**倒序的一个实用场景**：边遍历边删除数组元素，倒着删不会打乱下标。

## 循环中修改数组长度的坑

```js
const arr = [1, 2, 3, 4];
for (let i = 0; i < arr.length; i++) {
  arr.push(arr[i]);   // ❌ 长度一直变，循环停不下来
}
```

**规则**：`for` 循环的条件每轮都重新计算 `arr.length`，循环里改长度会导致不可预期的结果。要么先把长度存下来，要么别在循环里改它。

## 容易踩的坑

- ❌ `i <= arr.length` → 多一次 `undefined`
- ❌ 忘写 `i++` → 死循环，浏览器卡死
- ❌ 循环里用 `var i` → 闭包里全是同一个值（用 `let`）
- ❌ 嵌套循环内外都用 `i` → 变量被覆盖
- ❌ 在循环里 `innerHTML +=` → 性能差
- ❌ 用 `for...in` 遍历数组 → 拿到的是字符串下标，还可能遍历到原型属性
- ❌ 死循环了不知道怎么停 → 关掉标签页，或 `Ctrl + Shift + Esc` 结束进程

## 动手练一练

1. 打印 1 到 100 的和，验证等于 5050
2. 用 `for` 遍历数组，把每个元素拼成 `"a-b-c"`（不许用 join）
3. 打印 9×9 乘法表（嵌套循环）
4. 倒序打印数组，再用 `for...of` 正序打印，对比写法
5. 故意写 `i <= arr.length`，看多出来的 `undefined`

## 更多示例：三个必练的小程序

**1. 1 到 100 求和**

```js
let sum = 0;
for (let i = 1; i <= 100; i++) sum += i;
console.log(sum);   // 5050
```

**2. 渲染一组列表项**

```html
<ul id="list"></ul>

<script>
  const list = document.getElementById("list");
  let html = "";
  for (let i = 1; i <= 5; i++) {
    html += `<li>第 ${i} 条内容</li>`;      // 先拼，后面一次性塞进页面
  }
  list.innerHTML = html;
</script>
```

**3. 九九乘法表**

```html
<div id="table"></div>

<script>
  let html = "";
  for (let i = 1; i <= 9; i++) {
    for (let j = 1; j <= i; j++) {
      html += `${j}×${i}=${i * j}　`;
    }
    html += "<br>";
  }
  document.getElementById("table").innerHTML = html;
</script>
```

## 更多示例：倒序遍历删除元素

```js
const arr = [1, 2, 3, 4, 5];
for (let i = arr.length - 1; i >= 0; i--) {
  if (arr[i] % 2 === 0) arr.splice(i, 1);   // 倒着删，下标不会错乱
}
console.log(arr);   // [1, 3, 5]
```

## 更多示例：三种写法对照

```js
const arr = [10, 20, 30];

for (let i = 0; i < arr.length; i++) console.log(i, arr[i]);  // 下标 + 值
for (const v of arr) console.log(v);                          // 只有值
arr.forEach((v, i) => console.log(i, v));                     // 值 + 下标，不能 break
```
