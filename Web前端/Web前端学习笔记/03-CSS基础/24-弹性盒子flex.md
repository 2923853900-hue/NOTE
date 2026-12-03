# 24 弹性盒子 Flex 布局

> 对应视频：第 32 集 ｜ ★ 模块：CSS 基础（现代布局的主力）

## 一句话理解

Flex 就是**把一排东西自动"排队"并分配空间**：谁站前面、怎么对齐、空隙怎么分、放不下要不要换行。

以前用 `float` 拼布局，麻烦得要命；有了 flex，一行代码就能居中——这是前端这些年最大的进步。

## 两个角色：容器和项目

```html
<div class="container">      <!-- 容器：display: flex 加在它身上 -->
  <div class="item">1</div>  <!-- 项目：容器的直接子元素 -->
  <div class="item">2</div>
  <div class="item">3</div>
</div>
```

```css
.container { display: flex; }   /* 一句开启弹性布局 */
```

**关键规则**：只有**直接子元素**才是 flex 项目。孙子辈不受影响（除非它也设了 flex）。

开启 flex 后，子元素会**自动变成一行排列**，而且不再区分块级/行内——它们的 `display` 值会被忽略。

## 主轴和交叉轴（必须先搞懂）

flex 的一切都围绕两根轴：

```
flex-direction: row（默认）

   ────────────────────────────→ 主轴（main axis，水平）
   │  ┌───┐ ┌───┐ ┌───┐
   │  │ 1 │ │ 2 │ │ 3 │
   ↓  └───┘ └───┘ └───┘
   交叉轴（cross axis，垂直）
```

```
flex-direction: column

   ─────────────→ 交叉轴（水平）
   │  ┌───┐
   │  │ 1 │
   ↓  ├───┤
   主 │ 2 │
   轴 ├───┤
      │ 3 │
      └───┘
```

**一句话**：`justify-content` 管**主轴**，`align-items` 管**交叉轴**。方向一变，两者的视觉效果就对调。

## 容器上的 6 个属性

### 1. flex-direction：主轴方向

```css
flex-direction: row;            /* 默认，从左到右横排 */
flex-direction: row-reverse;    /* 从右到左 */
flex-direction: column;         /* 从上到下竖排 */
flex-direction: column-reverse; /* 从下到上 */
```

### 2. justify-content：主轴对齐

```css
justify-content: flex-start;    /* 靠主轴起点（默认） */
justify-content: flex-end;      /* 靠主轴终点 */
justify-content: center;        /* 主轴居中 */
justify-content: space-between; /* 两端贴边，中间均分空隙 */
justify-content: space-around;  /* 每个项目左右都有空隙（边缘是中间的一半） */
justify-content: space-evenly;  /* 所有空隙完全相等（含边缘） */
```

图示（横排）：

```
flex-start:    [1][2][3]----------
flex-end:      ----------[1][2][3]
center:        -----[1][2][3]-----
space-between: [1]----[2]----[3]
space-around:  --[1]---[2]---[3]--
space-evenly:  --[1]--[2]--[3]--
```

### 3. align-items：交叉轴对齐（单行）

```css
align-items: stretch;    /* 默认：拉伸填满交叉轴（项目高度自动撑满容器） */
align-items: flex-start; /* 顶部对齐 */
align-items: flex-end;   /* 底部对齐 */
align-items: center;     /* 垂直居中（最常用） */
align-items: baseline;   /* 文字基线对齐（文字混排时好看） */
```

**注意默认值是 `stretch`**，所以你会发现 flex 里的子元素"自动变得一样高"了——这不是 bug，是 `stretch` 的效果。

### 4. flex-wrap：换行

```css
flex-wrap: nowrap;      /* 默认，不换行，空间不够就挤压项目 */
flex-wrap: wrap;        /* 放不下就换到下一行 */
flex-wrap: wrap-reverse;/* 反着换行（从下往上） */
```

**做商品列表必须 `wrap`**，否则一行塞十个，全挤变形。

### 5. align-content：多行对齐

```css
align-content: flex-start;
align-content: center;
align-content: space-between;
```

**只在有多行（配合 `wrap`）时生效**，管的是"行与行之间"的分布。单行时它不干活（那是 `align-items` 的活）。

### 6. gap：间距（最省事）

```css
gap: 20px;             /* 行列间距都是 20 */
gap: 20px 10px;        /* 行间距 20，列间距 10 */
row-gap: 20px;
column-gap: 10px;
```

**`gap` 比用 margin 干净得多**：不会在边缘多出空隙，不用写 `:last-child` 清理。

## 项目上的属性

### flex：放大缩小比例（核心）

```css
.item { flex: 1; }        /* 等价 flex: 1 1 0%，平分剩余空间 */
.item { flex: 0 0 200px; }/* 不放大、不缩小，固定 200px */
.item { flex: 2; }        /* 占两份，别人 flex:1 占一份 */
```

`flex` 是三个属性的缩写：

| 子属性 | 含义 | 默认值 |
| --- | --- | --- |
| `flex-grow` | 剩余空间**怎么分**（放大的比例） | `0`（不放大） |
| `flex-shrink` | 空间不够时**怎么缩** | `1`（可以缩） |
| `flex-basis` | 分配前的**基础宽度** | `auto` |

**常用三件套**：

```css
flex: 1;          /* 平分空间，做"左固定右自适应"的右侧 */
flex: 0 0 200px;  /* 固定 200px，不被压缩，做左侧导航 */
flex: none;       /* = 0 0 auto，按内容大小 */
```

### align-self：单个项目单独对齐

```css
.item:nth-child(2) { align-self: flex-end; }  /* 只有它一个人在底部 */
```

### order：排序

```css
.item { order: 2; }   /* 数字越小越靠前，默认 0 */
```

用来在**不改 HTML 顺序**的情况下调整显示位置（移动端把重要信息提到前面时很有用）。

## 三个最常用场景

**场景一：水平垂直居中（一句话解决）**

```css
.center {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

**场景二：左固定 + 右自适应**

```css
.layout { display: flex; }
.sidebar { flex: 0 0 200px; }   /* 左边固定 200 */
.main    { flex: 1; }           /* 右边吃掉剩下的 */
```

**场景三：一行三个卡片，自动换行**

```css
.list {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}
.card {
  flex: 0 0 calc((100% - 40px) / 3);  /* 三列，减去两个 gap */
}
```

更简单的写法：

```css
.card { flex: 1 1 300px; }  /* 最小 300，能放几个放几个 */
```

**场景四：导航栏左右分开**

```css
.nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

**场景五：底部固定**

```css
.page { display: flex; flex-direction: column; min-height: 100vh; }
.content { flex: 1; }   /* 中间撑开，footer 自然被推到底部 */
```

这个"sticky footer"技巧做网页时非常常用。

## 容易踩的坑

- ❌ 以为设了 `display: flex` 所有后代都受影响 → 只有直接子元素
- ❌ 忘了默认 `align-items: stretch` → 子元素被拉成等高，还以为是 bug
- ❌ 子元素设了 `width` 但被 flex 压缩 → 用 `flex-shrink: 0` 或 `flex: 0 0 auto`
- ❌ 用 `justify-content` 想垂直居中 → 那是主轴，竖排时才是垂直
- ❌ `flex: 1` 写在所有子元素上 → 它们平分，不是你想要的宽度
- ❌ 在 flex 里给子元素用 `margin: auto` → 会产生"自动分配空间"的特殊效果，容易失控，改用 gap
- ❌ 旧版本浏览器不支持 `gap` → 现在基本没问题，但要知道有这个历史
- ❌ flex 容器里的文本溢出：子元素默认 `min-width: auto`，不会缩到比内容更小 → 加 `min-width: 0` 才能正确省略

## 动手练一练

1. 三个方块，用 `justify-content` 的六个值各试一遍，截图对比
2. 把 `flex-direction` 改成 `column`，观察 `justify-content` 变成"垂直"了
3. 做一个左右固定 + 中间自适应的三栏布局
4. 做一行卡片带 `wrap` 和 `gap`，缩放窗口看它自动换行
5. 用 `flex-direction: column` + `flex: 1` 做 sticky footer

## 更多示例：四个高频布局一次写完

```html
<!-- 1. 导航：左右分开 -->
<nav class="nav">
  <div class="logo">LOGO</div>
  <ul class="menu"><li>首页</li><li>手机</li><li>电视</li></ul>
</nav>

<!-- 2. 三栏：左固定、中自适应、右固定 -->
<div class="layout">
  <aside class="side">左</aside>
  <main class="main">中</main>
  <aside class="side">右</aside>
</div>

<!-- 3. 卡片网格：自动换行 -->
<div class="grid">
  <div class="card">1</div>
  <div class="card">2</div>
  <div class="card">3</div>
  <div class="card">4</div>
</div>

<!-- 4. 页脚吸底 -->
<div class="page">
  <header>头</header>
  <main class="content">内容很少时页脚也该在底部</main>
  <footer>脚</footer>
</div>
```

```css
/* 1 */
.nav { display: flex; justify-content: space-between; align-items: center; padding: 0 16px; height: 60px; }
.menu { display: flex; gap: 24px; list-style: none; margin: 0; padding: 0; }

/* 2 */
.layout { display: flex; min-height: 300px; }
.side { flex: 0 0 200px; background: #fafafa; }
.main { flex: 1; background: #fff; }

/* 3 */
.grid { display: flex; flex-wrap: wrap; gap: 14px; }
.card { flex: 1 1 220px; height: 120px; background: #fff; }   /* 最小 220，能放几个放几个 */

/* 4 */
.page { display: flex; flex-direction: column; min-height: 100vh; }
.content { flex: 1; }
```

## 更多示例：一个"被压缩"的经典问题

```css
.title { flex: 0 0 200px; }   /* 固定 200，不会被压缩 */
.body  { flex: 1; min-width: 0; }   /* min-width: 0 让长文本能正确省略 */
```

不加 `min-width: 0` 的话，`body` 里的长英文/长链接会把整个 flex 撑破，`text-overflow: ellipsis` 也不生效——这是 flex 里最常见的坑。
