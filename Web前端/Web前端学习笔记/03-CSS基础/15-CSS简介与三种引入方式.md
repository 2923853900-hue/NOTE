# 15 CSS 简介与三种引入方式

> 对应视频：第 22–23 集 ｜ 模块：CSS 基础

## 一句话理解

CSS 就是给 HTML **"化妆"**：HTML 决定脸上有哪些五官，CSS 决定它们是白是黑、是大是小、在哪摆着。

一个 HTML 骨架 + 一套 CSS 皮肤 = 一个网页。

## CSS 的基本语法

```css
选择器 {
  属性名: 属性值;    /* 一条声明 */
  属性名: 属性值;    /* 记得分号结尾，最后一条可以省但建议写 */
}
```

拆开看：

```css
h1 { color: red; font-size: 30px; }
↑    ↑      ↑     ↑       ↑
选择器 属性   值   属性     值
```

- **选择器**：你要化妆的是谁
- **声明块**：`{ }` 里面，可以写很多条
- **声明**：`属性: 值;`，用分号隔开

## 三种引入方式

### 方式一：行内样式（inline）

写在标签的 `style` 属性里：

```html
<div style="color: red; font-size: 20px; background: #ffe;">我是红字</div>
```

- **优点**：优先级最高，临时改一个地方很方便
- **缺点**：样式和结构混在一起，改十个地方要改十次，完全没法复用

**结论**：练习时偶尔用，做项目基本不用。

### 方式二：内部样式表（internal）

写在 `<head>` 里的 `<style>` 标签：

```html
<head>
  <style>
    .box { color: #333; }
    h1 { color: #ff6700; }
  </style>
</head>
```

- **优点**：一个页面的样式集中在一处，适合单页面 demo
- **缺点**：样式不能跨页面复用，html 文件会变得很长

### 方式三：外部样式表（external，推荐）

单独建 `.css` 文件，用 `<link>` 引进来：

```html
<head>
  <link rel="stylesheet" href="css/index.css">
</head>
```

```css
/* css/index.css */
.box { color: #333; }
```

- **优点**：全站复用、浏览器能缓存（第二次打开更快）、结构样式彻底分离、多人协作方便
- **缺点**：多一个文件，多一次请求（HTTP/2 之后基本不是问题）

**这是真项目 100% 的做法。**

## 优先级怎么算

同一元素被多套样式命中时，谁赢？

```
!important  >  行内 style  >  id 选择器  >  类/属性/伪类  >  标签/伪元素  >  通配符
```

**同级别就看"谁后写"**——后出现的覆盖前面的，这叫层叠（Cascade），CSS 的第一个 C 就是这个意思。

```html
<link rel="stylesheet" href="a.css">  <!-- 里面的 .box{color:red} -->
<link rel="stylesheet" href="b.css">  <!-- 里面的 .box{color:blue} -->
<!-- 结果：蓝色，因为 b.css 在后面 -->
```

## 三种方式的对比表

| 方式 | 写法 | 复用性 | 优先级 | 推荐度 |
| --- | --- | --- | --- | --- |
| 行内 | `style="..."` | ❌ | 最高（1000） | ⭐ |
| 内部 | `<style>` | 仅本页 | 中 | ⭐⭐ |
| 外部 | `<link>` | ✅ 全站 | 中 | ⭐⭐⭐⭐⭐ |

## 值得养成的三个习惯

**1. 一个页面引一个 css 文件，用注释分块**

```css
/* ========== 头部导航 ========== */
...
/* ========== 商品列表 ========== */
...
```

**2. 先清默认样式**

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
```

浏览器给 `body`、`h1`、`ul`、`p` 都加了默认 `margin`，不清掉就会遇到"我明明没设间距，为什么有空隙"。

**3. 颜色、字号统一写在一处（CSS 变量）**

```css
:root {
  --main-color: #ff6700;   /* 主题色 */
  --text-color: #333;
  --gray: #999;
}
.box { color: var(--main-color); }
```

改主题色只改一行，不用全站搜替换。

## 容易踩的坑

- ❌ `<link>` 写成 `<link href="x.css">` 忘了 `rel="stylesheet"` → 样式不生效
- ❌ css 文件路径写错 → 页面完全没样式，先看 F12 的 Network/Console 有没有 404
- ❌ 内部样式写在 `<body>` 里 → 能生效但极不规范
- ❌ 忘了分号 → 后面那条声明被一起吞掉，很难查
- ❌ 中文注释写在不支持 UTF-8 的文件里 → 可能乱码，文件保存为 UTF-8 即可
- ❌ 以为行内样式永远最高 → `!important` 能压过它

## 动手练一练

1. 建 `index.html` 和 `css/index.css`，用 `<link>` 引入
2. 在 css 里给 `body` 设背景色、给 `h1` 设颜色
3. 同一个 `h1` 上再写一个行内 `style="color: red"`，看谁赢
4. 在 css 里加 `!important`，看能否压过行内样式
5. 把 `rel="stylesheet"` 删掉，观察页面变成什么样

## 更多示例：三种方式的现场对照实验

**第 1 步**：建 `index.html`，三种都写进去：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>CSS 引入方式</title>
  <link rel="stylesheet" href="css/index.css">   <!-- 方式三：外部 -->
  <style>                                        <!-- 方式二：内部 -->
    .box { background: #fff0e0; }
  </style>
</head>
<body>
  <div class="box" style="color: #ff6700;">          <!-- 方式一：行内 -->
    三种样式都命中了我
  </div>
</body>
</html>
```

**第 2 步**：`css/index.css` 里写：

```css
.box {
  width: 300px;
  padding: 20px;
  border-radius: 8px;
  color: #333;          /* 会被行内样式的颜色覆盖 */
}
```

**第 3 步**：观察结果

- 背景色生效（内部样式）
- 宽高、圆角生效（外部样式）
- **颜色是橙色**（行内样式优先）

**第 4 步**：在外部样式里加 `!important`：

```css
.box { color: #333 !important; }
```

再刷新，颜色变回深灰——**`!important` 能压过行内样式**。

## 更多示例：用变量统一主题色

```css
:root {
  --primary: #ff6700;
  --text: #333;
  --bg: #f5f5f5;
  --radius: 8px;
}
.btn { background: var(--primary); border-radius: var(--radius); }
.title { color: var(--primary); }
body { color: var(--text); background: var(--bg); }
```

换主题只改 `:root` 那一行：

```css
:root { --primary: #1e88e5; }   /* 全站从橙变蓝 */
```
