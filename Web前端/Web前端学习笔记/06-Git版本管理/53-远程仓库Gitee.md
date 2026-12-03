# 53 远程仓库（Gitee / GitHub）

> 对应视频：第 51–52 集 ｜ 模块：Git 版本管理

## 一句话理解

远程仓库就是**"代码的云端备份 + 协作中心"**：你把本地代码推上去，别人能拉下来，换台电脑也能接着写。

本地 Git 只在自己电脑上存档，**电脑一坏，历史全没**。所以必须推到远程。

## 一、常见托管平台

| 平台 | 特点 | 适合 |
| --- | --- | --- |
| **Gitee（码云）** | 国内访问快，中文界面 | 国内学习、个人项目、作业提交 |
| **GitHub** | 全球最大，开源生态 | 开源项目、求职作品集 |
| GitLab | 可私有部署，企业常用 | 公司内部项目 |
| Coding / 阿里云效 | 国内企业服务 | 团队协作 |

**课程用的是 Gitee**（因为国内不用翻墙，速度快）。GitHub 的操作流程**完全一样**，只是地址和界面不同。

## 二、第一次推送的完整流程

```bash
# 1. 在 Gitee 上新建一个仓库（网页操作）
#    建议：不要勾选"初始化仓库"，避免和本地冲突

# 2. 本地关联远程仓库（origin 是给这个地址起的别名）
git remote add origin https://gitee.com/你的用户名/项目名.git

# 3. 确认关联成功
git remote -v

# 4. 第一次推送（-u 把本地分支和远程分支绑定，以后直接 git push）
git push -u origin master
```

**几个关键点**：

- `origin`：远程仓库的默认别名，可以随便起，但大家都用 `origin`
- `-u`：建立"追踪关系"，之后在这个分支上 `git push` 就够了
- `master` / `main`：老版本默认叫 `master`，GitHub 现在默认 `main`，两者只是名字

## 三、常用远程命令

```bash
git remote -v                          # 查看已关联的远程地址
git remote add origin <url>            # 添加上游
git remote set-url origin <新地址>      # 修改地址（换仓库、https 换 ssh）
git remote remove origin               # 解除关联

git push                               # 推送当前分支
git push origin master                 # 指定分支推送
git push -u origin master              # 第一次推送并绑定
git push --force                       # 强制推送（⚠️ 危险，会覆盖远程）

git pull                               # 拉取并合并（= fetch + merge）
git pull --rebase                      # 拉取并把本地提交"接"在最新之后（历史更干净）

git clone <url>                        # 把整个仓库下载到本地
git clone <url> my-project             # 下载并重命名文件夹
```

## 四、HTTPS 还是 SSH

| 方式 | 地址形式 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **HTTPS** | `https://gitee.com/xx/yy.git` | 简单，输账号密码就行 | 每次推要输密码（或用令牌） |
| **SSH** | `git@gitee.com:xx/yy.git` | 配好一次就不用再认证 | 要先配密钥 |

**新手先用 HTTPS**，等嫌麻烦了再配 SSH。

**配 SSH（三步）**：

```bash
# 1. 生成密钥（一路回车）
ssh-keygen -t rsa -C "你的邮箱"

# 2. 复制公钥内容（~/.ssh/id_rsa.pub 里的全部文本）
cat ~/.ssh/id_rsa.pub

# 3. 粘贴到 Gitee/GitHub 的「SSH 公钥」设置里，然后测试
ssh -T git@gitee.com
```

**注意**：推的是 `id_rsa.pub`（公钥），千万别把 `id_rsa`（私钥）发出去。

## 五、克隆别人的项目

```bash
git clone https://gitee.com/xxx/yyy.git
cd yyy
npm install     # 如果是前端项目，装依赖
```

**克隆会自动**：下载全部代码 + 完整历史 + 关联好 `origin`。

## 六、协作的基本循环

```bash
git pull                    # 1. 开工前先拉最新
# ...改代码...
git add . && git commit -m "feat: xxx"     # 2. 本地提交
git pull                    # 3. 提交前再拉一次（防止别人有新东西）
git push                    # 4. 推上去
```

**为什么 push 前还要 pull**：你写代码的这段时间，别人可能已经推了新提交。不先拉，push 会被拒绝。

## 七、冲突怎么解决（协作必学）

**冲突长什么样**：

```
<<<<<<< HEAD
color: red;          ← 你本地改的
=======
color: blue;         ← 远程/别人的
>>>>>>> origin/master
```

**解决步骤**：

1. `git pull` 提示冲突
2. 打开冲突文件，找到 `<<<<<<<`、`=======`、`>>>>>>>` 三段
3. **手动决定保留哪个**（可以只留一边，也可以两边都改写成新的）
4. **删掉这三行标记**
5. `git add` 冲突文件
6. `git commit`（不用写信息，用默认的合并信息即可）
7. `git push`

**原则**：冲突必须**人**来解决，Git 只能告诉你"这两处不一样"。

## 八、分支推到远程

```bash
git push -u origin dev          # 第一次推 dev 分支
git push origin dev             # 之后
git push origin --delete dev    # 删除远程分支

git branch -r                   # 看远程分支
git fetch                       # 只拉远程信息，不合并
git checkout -b dev origin/dev  # 本地建一个跟踪远程 dev 的分支
```

## 九、Pull Request（PR / 合并请求）

团队协作的标准流程（Gitee 叫"Pull Request"，GitHub 也叫 PR）：

```
1. Fork（或直接从仓库切分支）
2. 在分支上开发、提交、推送到自己的远程分支
3. 在平台上发起 PR：源分支 → 目标分支
4. 别人 Review 你的代码
5. 通过后合并
```

**个人项目**也用得上：用来记录"这个功能改了哪些文件"，比直接推 master 更规范。

## 十、几个实用小技巧

```bash
# 1. 看远程仓库地址
git remote -v

# 2. 把 https 换成 ssh（省得每次输密码）
git remote set-url origin git@gitee.com:xx/yy.git

# 3. 拉取时保留本地改动
git stash && git pull && git stash pop

# 4. 只看远程有哪些新提交，不合并
git fetch && git log HEAD..origin/master --oneline
```

## 容易踩的坑

- ❌ 在网页建仓库时勾了"初始化 README" → 本地推送时报 `rejected`，要先 `git pull --rebase`
- ❌ 用 `git push -f` 覆盖别人的提交 → 团队协作大忌
- ❌ HTTPS 方式每次输密码很烦 → 配 SSH，或用平台令牌（Token）
- ❌ 把私钥 `id_rsa` 上传到仓库 → 账号可能被盗
- ❌ 冲突时直接删掉一边的代码 → 可能删了别人的功能
- ❌ `push` 被拒绝就 `-f` → 先 `pull` 看清楚再决定
- ❌ 忘了 `-u` → 每次都要写 `git push origin master`，麻烦但不算错

## 动手练一练

1. 在 Gitee 建一个空仓库（不要初始化 README）
2. 本地项目 `git remote add origin`，`git push -u origin master`
3. 在网页上改一个文件，本地 `git pull` 拉下来
4. 本地改同一个文件的同一行，再 `pull`，制造一次冲突并手动解决
5. 配 SSH 密钥，把 remote 地址改成 SSH 形式，验证不用输密码就能推
6. `git clone` 自己的仓库到另一个文件夹，确认历史完整

## 更多示例：从建仓到推送的完整记录

```bash
# 1. 本地已经有项目了
cd my-web
git init
git add .
git commit -m "feat: 初始化项目"

# 2. 在 Gitee 网页建好空仓库后，拿到地址
git remote add origin https://gitee.com/xiaoming/my-web.git
git remote -v
# origin  https://gitee.com/xiaoming/my-web.git (fetch)
# origin  https://gitee.com/xiaoming/my-web.git (push)

# 3. 第一次推送
git push -u origin master
# 输出：To https://gitee.com/xiaoming/my-web.git
#       * [new branch]      master -> master

# 4. 之后
git add .
git commit -m "feat: 完成轮播"
git push
```

## 更多示例：一次完整的冲突解决

```bash
git pull
# 输出：CONFLICT (content): Merge conflict in index.html
#       Automatic merge failed; fix conflicts and then commit the result.

git status
#  both modified: index.html
```

打开 `index.html`，会看到：

```html
<<<<<<< HEAD
<h1>我的学习主页</h1>
=======
<h1>小明的学习主页</h1>
>>>>>>> origin/master
```

改成最终想要的样子（删掉三行标记）：

```html
<h1>小明的学习主页</h1>
```

然后：

```bash
git add index.html
git commit -m "merge: 解决首页标题冲突"
git push
```

## 更多示例：把 https 换成 ssh

```bash
# 1. 生成密钥（一路回车）
ssh-keygen -t rsa -C "xiaoming@example.com"

# 2. 复制公钥，粘贴到 Gitee「设置 → SSH 公钥」
cat ~/.ssh/id_rsa.pub

# 3. 测试
ssh -T git@gitee.com
# Hi xiaoming! You've successfully authenticated...

# 4. 换地址
git remote set-url origin git@gitee.com:xiaoming/my-web.git
git push
```

## 更多示例：只查看远程有没有新东西

```bash
git fetch                       # 只拉信息，不动本地
git log HEAD..origin/master --oneline   # 看远程比本地多哪些提交
git diff HEAD..origin/master --stat     # 看改了哪些文件
```
