# 11 表单 Form（数据提交的入口）

> 对应视频：第 18 集 ｜ 模块：HTML 基础

## 一句话理解

表单就是**网页上的"填单窗口"**：你把姓名、密码填进去，点提交，数据就被送到服务器去了。

去银行办业务要填一张单子，填完递给柜员。`<form>` 就是那张单子，`action` 是"递给谁"，`method` 是"用什么方式递"。

## 最小表单

```html
<form action="https://xxx.com/login" method="post">
  <input type="text" name="username">
  <input type="password" name="pwd">
  <input type="submit" value="登录">
</form>
```

点"登录"，浏览器就把这两个框里的内容打包，发给 `action` 写的地址。

## form 的三个核心属性

**1. `action`：数据提交到哪里**

```html
<form action="save.php">       <!-- 相对路径：提交到同目录的 save.php -->
<form action="/api/login">     <!-- 站点根目录下的接口 -->
<form action="https://xxx.com/api/user">  <!-- 完整地址 -->
<form action="">               <!-- 空值：提交到当前页面自己（默认） -->
```

**2. `method`：用什么方式提交**

| 方式 | 数据在哪 | 安全性 | 长度限制 | 适合 |
| --- | --- | --- | --- | --- |
| `get`（默认） | 拼在网址后面 `?username=xx&pwd=xx` | 差，密码明文露在地址栏和浏览记录里 | 约 2KB | 搜索、筛选、翻页 |
| `post` | 放在请求体里，地址栏看不到 | 好一些 | 基本无限制 | 登录、注册、上传 |

```html
<form action="/search" method="get">   <!-- 搜索用 get，方便分享链接 -->
<form action="/login" method="post">   <!-- 登录必须 post -->
```

**3. `enctype`：数据怎么编码**

```html
<form action="/upload" method="post" enctype="multipart/form-data">
```

- 默认是 `application/x-www-form-urlencoded`（普通文本够用）
- **只要有文件上传（`type="file"`），就必须写 `multipart/form-data`**，否则文件传不上去，服务器只收到一个文件名

## name 属性：绝对不能忘

```html
<input type="text" name="username">
```

后端靠 `name` 认出"这是哪个字段的数据"。**没写 `name` 的输入框，数据根本不会提交**。

这是新手调试表单时最常遇到的"我明明填了，为什么后端收不到"——90% 是忘了 `name`，或者 `name` 拼错了。

## 完整一点的例子

```html
<form action="/register" method="post">
  <!-- 用户名 -->
  <label for="user">用户名：</label>
  <input type="text" id="user" name="username" placeholder="4-16位字母数字">

  <!-- 密码 -->
  <label for="pwd">密码：</label>
  <input type="password" id="pwd" name="password">

  <button type="submit">注册</button>
  <button type="reset">重置</button>
</form>
```

点"重置"会把所有框恢复成初始值（不是清空，是回到 `value` 属性的值）。

## 表单提交时会做什么

```
用户点 submit
   ↓
浏览器检查必填项（有 required 的）
   ↓
把所有带 name 的控件打包
   ↓
按 method 决定放 URL 还是请求体
   ↓
发给 action 的地址
   ↓
页面跳转（默认行为）
```

**默认提交会刷新/跳转页面**，这是很多新手疑惑"为什么点一下就跳走了"的原因。真实项目几乎都是用 JS 拦住默认行为，改成异步提交（后面学 JS 再做）。

## label 的价值（很容易被忽略）

```html
<label for="user">用户名</label>
<input type="text" id="user">
```

`for` 的值 = 输入框的 `id`。效果：**点"用户名"这三个字，光标就跳到输入框里**。

单选/复选时更重要：点文字就能选中，不用非得点那个小圆圈。

```html
<!-- 另一种写法：把 input 包在 label 里面，不用写 for -->
<label><input type="checkbox" name="agree"> 我已阅读用户协议</label>
```

## fieldset 分组

```html
<form>
  <fieldset>
    <legend>基本信息</legend>
    <input type="text" name="name">
  </fieldset>
  <fieldset>
    <legend>联系方式</legend>
    <input type="tel" name="phone">
  </fieldset>
</form>
```

`fieldset` 画一个带边框的分组框，`legend` 是那个框的标题。适合注册页、问卷这种长表单。

## 容易踩的坑

- ❌ 忘了 `name` → 数据提交不上去（最高频错误）
- ❌ 登录用 `get` → 密码出现在网址、浏览器历史、服务器日志里
- ❌ 文件上传没写 `enctype` → 服务器只收到文件名，收不到文件
- ❌ 用 `<input type="button">` 当提交按钮 → 它不会提交，要用 `type="submit"` 或 `<button>`
- ❌ 以为 `action=""` 是"不提交" → 实际是提交给自己
- ❌ 表单里所有的按钮都写成 submit → 加一个按钮就触发表单提交，多余的要写 `type="button"`
- ❌ 用 `div` 排版表单却不写 `label` → 无障碍差，点击体验差

## 动手练一练

写一个"活动报名"表单：

1. `method="post"`，`action` 随便写
2. 姓名（text，加 `required`）
3. 手机号（tel，加 `maxlength="11"`）
4. 性别（两个 radio，`name` 必须一样）
5. 同意条款（checkbox，加 `checked`）
6. 提交 + 重置两个按钮
7. 故意删掉某个 `name`，提交后看网址/地址栏里少了什么

## 更多示例：登录表单（get 与 post 对比）

**post 版（正确姿势）**：

```html
<form action="/login" method="post">
  <div class="row">
    <label for="user">用户名</label>
    <input type="text" id="user" name="username" placeholder="手机号或邮箱" required>
  </div>
  <div class="row">
    <label for="pwd">密码</label>
    <input type="password" id="pwd" name="password" required minlength="6">
  </div>
  <button type="submit">登录</button>
</form>
```

**get 版（用来观察数据去哪了）**：

```html
<form action="/search" method="get">
  <input type="text" name="keyword" placeholder="搜索商品">
  <button type="submit">搜索</button>
</form>
```

在 get 版里输入"耳机"提交，地址栏会变成：

```
/search?keyword=耳机
```

在 post 版里输入账号密码提交，地址栏**什么都没变**——数据在请求体里。

**加一点样式让它不像 1998 年**：

```css
.row { margin-bottom: 16px; }
.row label { display: inline-block; width: 70px; color: #666; }
.row input { width: 240px; padding: 8px 10px; border: 1px solid #ddd; border-radius: 4px; }
.row input:focus { border-color: #ff6700; outline: none; }
button { padding: 8px 24px; background: #ff6700; color: #fff; border: 0; border-radius: 4px; cursor: pointer; }
```
