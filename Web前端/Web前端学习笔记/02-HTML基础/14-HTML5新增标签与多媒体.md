# 14 HTML5 新增标签与多媒体

> 对应视频：第 21 集 ｜ 模块：HTML 基础

## 一句话理解

HTML5 之前，页面结构全靠一堆 `div` 堆，谁也看不懂谁是谁。

HTML5 新增的语义标签，就是**给每个 `div` 贴上"我是页头""我是导航"的标签**——机器能读懂，你自己半年后也看得懂。

## 语义化标签一览

```html
<body>
  <header>                     <!-- 页头：logo、导航、搜索 -->
    <nav>主导航</nav>           <!-- 导航栏 -->
  </header>

  <main>                       <!-- 主体内容（一个页面只能一个） -->
    <section>                  <!-- 大区块，通常带标题 -->
      <h2>最新课程</h2>
      <article>                <!-- 独立完整的内容，比如一篇文章、一个商品 -->
        <h3>HTML 入门</h3>
        <p>正文…</p>
      </article>
    </section>

    <aside>侧边栏：推荐、广告</aside>
  </main>

  <footer>                     <!-- 页脚：版权、备案号 -->
    <p>© 2026</p>
  </footer>
</body>
```

| 标签 | 含义 | 典型用法 |
| --- | --- | --- |
| `header` | 页头 / 区块头部 | 网站顶部、文章标题区 |
| `nav` | 导航 | 主导航、面包屑 |
| `main` | 主体内容 | 一个页面只能有一个 |
| `section` | 区块 | 按主题划分的段 |
| `article` | 独立内容 | 博客文章、商品卡、评论 |
| `aside` | 侧边栏 / 补充内容 | 相关推荐、广告 |
| `footer` | 页脚 | 版权、联系方式 |
| `figure` + `figcaption` | 图 + 图说明 | 配图带标题 |
| `details` + `summary` | 折叠面板 | FAQ（点开看答案） |
| `mark` / `time` / `progress` / `meter` | 高亮 / 时间 / 进度条 / 度量 | 内容标记 |

**重要认识**：这些标签**本身没有任何样式**，`header` 和 `div` 显示出来是一模一样的。它们的价值在于：

1. 结构清晰，你自己看得懂
2. SEO 友好，搜索引擎知道哪块是正文
3. 无障碍，读屏软件可以按区块跳转
4. 团队协作时别人一眼看懂

## 一个很土的现实问题

`header`、`section` 这些标签在 IE8 及更老浏览器里不认，会被当成"未知行内元素"。现在基本不用担心，但如果老师要求兼容，加一句 CSS：

```css
header, nav, main, section, article, aside, footer { display: block; }
```

## 多媒体：video 和 audio

```html
<video src="movie.mp4"
       controls            <!-- 显示播放控制条 -->
       autoplay            <!-- 自动播放（多数浏览器要求静音才允许） -->
       muted               <!-- 静音，配合 autoplay 才能自动播 -->
       loop                <!-- 循环播放 -->
       poster="cover.jpg"  <!-- 封面图，未播放时显示 -->
       width="600">
  您的浏览器不支持 video 标签（降级提示文字）
</video>
```

```html
<audio src="bgm.mp3" controls loop>
  您的浏览器不支持 audio 标签
</audio>
```

**`controls` 是最常用的属性**，不加它连播放按钮都没有，用户只能看到一个空白区域。

### source 多格式兼容

```html
<video controls poster="cover.jpg">
  <source src="movie.webm" type="video/webm">  <!-- 浏览器从上往下试，用第一个能播的 -->
  <source src="movie.mp4" type="video/mp4">
  您的浏览器不支持视频播放
</video>
```

`<source>` 是空标签，用来自动挑格式。最后那行文字是"兜底提示"，所有格式都不支持时才显示。

### 自动播放的现实规则

浏览器为了不吓到用户，规定：

- **有声音的视频不能自动播放**
- 想自动播，必须加 `muted`
- 手机端更严格，很多机型连静音自动播也不让

所以别写 `autoplay` 就以为它会播，实际项目通常要靠 JS 或用户交互触发。

## 其他实用的 HTML5 标签

```html
<!-- 折叠面板：点标题展开内容 -->
<details>
  <summary>点击查看答案</summary>
  这里是答案内容。
</details>

<!-- 进度条 -->
<progress value="30" max="100">30%</progress>

<!-- 度量条（评分、磁盘占用） -->
<meter value="0.7" min="0" max="1">70%</meter>

<!-- 高亮 -->
<p>重点是 <mark>盒子模型</mark></p>

<!-- 时间 -->
<time datetime="2026-12-02">2026年12月2日</time>

<!-- 图片 + 说明 -->
<figure>
  <img src="pic.jpg" alt="示例">
  <figcaption>图 1：页面结构示意</figcaption>
</figure>
```

## 语义化怎么选：一个判断法

| 你在写什么 | 用什么 |
| --- | --- |
| 页面最上面那一块 | `header` |
| 一排导航链接 | `nav` |
| 页面主要的内容区 | `main` |
| 一个主题明确的段落区 | `section`（要有标题，否则用 `div`） |
| 一篇能独立拿走的内容（文章、评论、商品） | `article` |
| 边上的推荐、广告 | `aside` |
| 页面最下面 | `footer` |
| **说不清语义的纯布局容器** | 老老实实用 `div` |

**最后一条最重要**：`div` 不是错的。只有"确实没有语义"时才用 `div`，不要为了显得高级硬套 `section`。

## 容易踩的坑

- ❌ 全站都是 `div`，一个语义标签都不用 → 代码可读性极差
- ❌ 一个页面写好几个 `main` → 规范只允许一个
- ❌ 用 `section` 但里面没有标题 → 语义不足，应该用 `div`
- ❌ 忘了 `controls` → 视频/音频没法播放
- ❌ 写了 `autoplay` 没写 `muted` → 不播，还以为是代码错了
- ❌ 视频只给一种格式 → 部分浏览器放不了，要配 `<source>`
- ❌ 把 `header` 当成"所有标题区"到处用 → 一个页面可以多个 `header`（比如每篇文章一个），但网站顶部那个是主要的

## 动手练一练

1. 把之前做的"个人主页"改造成 HTML5 语义结构：`header` + `nav` + `main` + `aside` + `footer`
2. 加一个 `video`，带 `controls` 和 `poster`
3. 加一个 `details/summary` 做"常见问题"
4. 用 F12 对比 `header` 和 `div`，确认它们显示效果一样（这说明样式全靠 CSS）

## 更多示例：一个语义化的课程页

```html
<body>
  <header class="site-header">
    <h1>前端学习站</h1>
    <nav>
      <a href="/">首页</a>
      <a href="/html">HTML</a>
      <a href="/css">CSS</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>最新课程</h2>

      <article class="course">
        <figure>
          <img src="cover.jpg" alt="课程封面">
          <figcaption>图 1：课程封面</figcaption>
        </figure>
        <h3>HTML 从入门到能写页面</h3>
        <p>共 11 节，包含表格、表单、语义标签……</p>
        <time datetime="2026-12-02">2026 年 12 月 2 日更新</time>
      </article>
    </section>

    <section>
      <h2>试看视频</h2>
      <video controls muted poster="poster.jpg" width="480">
        <source src="demo.webm" type="video/webm">
        <source src="demo.mp4" type="video/mp4">
        你的浏览器不支持视频播放
      </video>

      <details>
        <summary>课程常见问题</summary>
        <p>不需要任何基础，会打字就行。</p>
      </details>
    </section>
  </main>

  <aside>
    <h3>推荐</h3>
    <p>CSS 盒子模型精讲</p>
  </aside>

  <footer>
    <p>&copy; 2026 前端学习站 · 学习用途</p>
  </footer>
</body>
```

**自查一题**：把 `<header>` 换成 `<div>`，页面上会有什么变化？答案是**完全没有变化**——这说明语义标签的价值在于"给机器和人看"，不在于"好看"。
