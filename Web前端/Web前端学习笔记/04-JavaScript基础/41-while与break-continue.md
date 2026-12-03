# 41 while 循环与 break / continue

> 对应视频：第 83–84 集 ｜ 模块：JavaScript 基础

## 一句话理解

`while` 是**"条件成立就一直做"**：不知道要重复几次，只知道"做到什么时候为止"就停。

`break` 是**"不做了，直接出去"**；`continue` 是**"这一轮跳过，下一轮继续"**。

## 一、while

```js
let n = 5;

while (n > 0) {
  console.log(n);   // 5 4 3 2 1
  n--;              // ⚠️ 必须让条件有机会变假，否则死循环
}
```

**执行顺序**：

```
判断条件 n>0 → 真 → 执行循环体 → 判断 → 真 → ...
直到条件为假 → 结束
```

**条件一开始就是假**：循环体一次也不执行。

```js
let n = 0;
while (n > 0) { console.log("不会执行"); }
```

## 二、do...while

```js
let n = 0;

do {
  console.log(n);   // 至少执行一次
  n++;
} while (n < 3);
```

**唯一的区别**：**先执行一次，再判断条件**，所以哪怕条件一开始就是假，也会执行一次。

| 循环 | 判断时机 | 最少执行次数 |
| --- | --- | --- |
| `while` | 先判断 | 0 次 |
| `do...while` | 后判断 | 1 次 |

**实际用途**：至少要做一次的操作，比如"先输入，再问要不要继续"。

## 三、for 和 while 怎么选

| 场景 | 用哪个 |
| --- | --- |
| **知道次数**（遍历数组、循环 10 次） | `for` |
| **不知道次数**（条件满足就一直做） | `while` |
| 至少执行一次 | `do...while` |

**经验**：日常 80% 是 `for`，`while` 主要用于"不确定轮数"的场景。

```js
// 经典：一直取到没有数据为止
let item = queue.shift();
while (item) {
  process(item);
  item = queue.shift();
}
```

## 四、break：跳出整个循环

```js
for (let i = 1; i <= 10; i++) {
  if (i === 5) break;    // 到 5 就整个结束
  console.log(i);        // 1 2 3 4
}
```

**用途**：

1. **找到就停**（比如查找数组里第一个符合条件的元素，找到就没必要继续）
2. **防止无限循环**
3. **错误时立即中止**

```js
const users = [{ id: 1 }, { id: 2 }, { id: 3 }];
let found = null;

for (const u of users) {
  if (u.id === 2) {
    found = u;
    break;              // 找到了，不用再看后面的
  }
}
```

## 五、continue：跳过本次，继续下一轮

```js
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) continue;   // 偶数跳过
  console.log(i);              // 1 3 5 7 9
}
```

**用途**：过滤掉不处理的情况，避免写一大层 `if` 嵌套。

```js
// ❌ 嵌套深
for (const item of list) {
  if (item.price > 0) {
    if (item.stock > 0) {
      // 一大段逻辑
    }
  }
}

// ✅ 用 continue 提前跳过
for (const item of list) {
  if (item.price <= 0) continue;
  if (item.stock <= 0) continue;
  // 一大段逻辑
}
```

## 六、两个关键区别（一定要分清）

```js
for (let i = 1; i <= 5; i++) {
  if (i === 3) break;      // 3 之后全不执行 → 输出 1 2
  console.log(i);
}

for (let i = 1; i <= 5; i++) {
  if (i === 3) continue;   // 只跳过 3 → 输出 1 2 4 5
  console.log(i);
}
```

**记忆**：**`break` 是"退出"，`continue` 是"跳过"**。

## 七、break 只能跳一层

```js
for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 1) break;     // 只跳出内层，外层继续
    console.log(i, j);
  }
}
```

**想一次跳出两层**，三种办法：

```js
// 方案一：用标签（label）
outer:
for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 1) break outer;   // 直接跳出外层
  }
}

// 方案二：用标志变量
let shouldStop = false;
for (let i = 0; i < 3 && !shouldStop; i++) {
  for (let j = 0; j < 3; j++) {
    if (j === 1) { shouldStop = true; break; }
  }
}

// 方案三：写成函数，用 return（最推荐）
function findTarget() {
  for (...) {
    for (...) {
      if (match) return result;   // return 直接结束整个函数
    }
  }
}
```

## 八、死循环怎么排查

```js
let i = 0;
while (i < 10) {
  console.log(i);   // ❌ 忘了 i++，无限输出，浏览器卡死
}
```

**排查三步**：

1. 看条件里的变量**有没有在循环体里被修改**
2. 修改的方向**是不是朝着"条件变假"**去（`while (i < 10)` 里应该是 `i++`，不是 `i--`）
3. 用 `Ctrl + Shift + Esc` 关掉卡死的标签页，别硬等

## 九、实战：倒计时

```js
let seconds = 10;
const timer = setInterval(() => {
  if (seconds <= 0) {
    clearInterval(timer);   // 到 0 就停，类似 break 的作用
    console.log("时间到");
    return;
  }
  console.log(seconds);
  seconds--;
}, 1000);
```

**注意**：`setInterval` 里不能用 `break`（它不在循环里），要用 `clearInterval`。

## 容易踩的坑

- ❌ `while` 忘了改变条件变量 → 死循环
- ❌ 条件永远为真（`while (true)` 且没有 break）→ 死循环
- ❌ `break` 和 `continue` 搞混 → 一个全停、一个只跳过本次
- ❌ 以为 `break` 能跳出两层 → 只能跳一层
- ❌ `do...while` 忘了末尾的分号 → `} while (x);` 必须有 `;`
- ❌ 在 `forEach` 里用 `break` → 语法错误，`forEach` 不支持中断（要用 `for...of` 或 `some/every`）
- ❌ 循环里用 `var` 声明计数器 → 闭包问题

## 动手练一练

1. 用 `while` 打印 10 到 1
2. 用 `do...while` 做"至少执行一次"的输入提示
3. 在 `for` 里用 `break` 找数组里第一个大于 50 的数
4. 用 `continue` 跳过数组里所有空字符串
5. 写一个嵌套循环，用 label 一次跳出两层
6. 故意写一个死循环，体验一下 `Ctrl + Shift + Esc` 怎么救

## 更多示例：猜数字（不知道循环几次）

```js
const target = 42;
let guess = 25;     // 假装用户输入的数
let count = 0;

while (guess !== target && count < 10) {
  count++;
  if (guess < target) {
    guess = Math.round((guess + 60) / 2);   // 往大猜
  } else {
    guess = Math.round(guess / 2);          // 往小猜
  }
}
console.log(count, guess);
```

**关键**：`while` 里的 `guess` 必须变化，否则永远猜不中、也永远停不下来。

## 更多示例：用 continue 过滤脏数据

```js
const rows = [
  { name: "小明", score: 90 },
  { name: "", score: 80 },        // 姓名为空，跳过
  { name: "小红", score: -1 },    // 分数异常，跳过
  { name: "小刚", score: 70 },
];

const valid = [];
for (const r of rows) {
  if (!r.name) continue;
  if (r.score < 0) continue;
  valid.push(r);
}
console.log(valid);   // 小明、小刚
```

## 更多示例：label 一次跳出两层

```js
outer:
for (let i = 0; i < 3; i++) {
  for (let j = 0; j < 3; j++) {
    if (i * j > 2) break outer;    // 直接跳出最外层
    console.log(i, j);
  }
}
```

## 更多示例：do...while 至少执行一次

```js
let input;
do {
  input = Math.floor(Math.random() * 10);   // 先输入
} while (input > 5);                        // 不合适就再来一次
console.log(input);                         // 一定 <= 5
```
