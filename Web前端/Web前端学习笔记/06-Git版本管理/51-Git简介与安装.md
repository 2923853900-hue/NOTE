# 51 Git 简介与安装

> 对应视频：第 49 集 ｜ 模块：Git 版本管理

## 一句话理解

Git 是**代码的"存档系统"**：每完成一个小功能就存一次档，出问题能随时回退，多人合作也不会互相覆盖。

就像打游戏存盘——只不过它存的是代码，而且能存无数个档、能开分支走另一条剧情。

## 一、为什么必须学 Git

**不用 Git 会怎样**：

```
项目v1.zip
项目v1-最终.zip
项目v1-最终-真的最终.zip
项目v1-最终-真的最终-改bug.zip
```

**用 Git 之后**：只有一个项目文件夹，历史全在版本库里，随时能看"三天前改了哪一行"。

**核心价值**：

1. **版本回退**：改坏了，一条命令回去
2. **历史可查**：谁、什么时候、改了什么
3. **多人协作**：各写各的，最后合并
4. **分支试验**：大胆试新功能，不行就删分支
5. **备份**：推到远程仓库，电脑坏了代码还在

## 二、安装

**Windows**：官网 `git-scm.com` 下载，一路下一步就行。

安装完成后验证：

```bash
git --version
# git version 2.4x.x
```

**第一次使用必做的两条全局配置**（提交时会带上这些信息）：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

查看配置：

```bash
git config --list
```

## 三、三个概念区域（理解这个就懂 Git 了）

```
工作区（Working Directory）   你正在编辑的文件
        ↓ git add
暂存区（Staging Area）        准备提交的"候选区"
        ↓ git commit
本地仓库（Repository）        正式存档，有历史记录
        ↓ git push
远程仓库（Remote）            云端备份（Gitee / GitHub）
```

**类比**：

- 工作区 = 你桌上正在写的作业
- 暂存区 = 装进书包准备交的作业
- 本地仓库 = 交上去存档的作业
- 远程仓库 = 老师办公室的备份

**为什么要有暂存区**：让你能"挑着提交"——改了 5 个文件，可以只提交其中 2 个相关的，让每次提交都是一个完整的小功能。

## 四、三种文件状态

```bash
git status
```

| 状态 | 意思 | 怎么处理 |
| --- | --- | --- |
| Untracked（未跟踪） | 新文件，Git 还没管它 | `git add` |
| Modified（已修改） | 老文件改了，还没暂存 | `git add` |
| Staged（已暂存） | 已经进了暂存区，等提交 | `git commit` |
| Unmodified（未修改） | 和上次提交一样 | 不用管 |

## 五、一次完整的最小流程

```bash
mkdir my-project && cd my-project
git init                                  # 1. 初始化仓库（生成隐藏的 .git 文件夹）
echo "# 我的项目" > README.md
git status                                # 2. 查看状态（会显示 README.md 未跟踪）
git add README.md                         # 3. 加到暂存区
git commit -m "初始化项目"                 # 4. 提交一次存档
git log --oneline                         # 5. 查看提交历史
```

**这五行的顺序不能乱**：`init → add → commit`。

## 六、.gitignore：哪些文件不该进仓库

```bash
node_modules/
dist/
.DS_Store
*.log
.env
```

**必须忽略的东西**：

- `node_modules`（依赖包，几百 MB，别人 `npm install` 就有）
- 编译产物（`dist`、`build`）
- 密钥、密码（`env`、`config` 里的私密信息）
- 系统文件（`.DS_Store`、`Thumbs.db`）

**已经提交了才发现要忽略**：

```bash
git rm --cached node_modules -r     # 从版本库移除，但不删本地文件
```

## 七、新手最容易犯的错误

```bash
# ❌ 这些是 Git 的"事故"
git push -f                 # 强推，可能覆盖别人的代码
git reset --hard            # 硬重置，本地改动全没了
git checkout .              # 丢弃所有本地修改
```

**规则**：在用 `--hard`、`-f`、`reset` 之前，**先确认自己有备份，或者先 `git stash`**。

## 八、安装后的两个小配置（提升体验）

```bash
# 换行符处理（Windows 团队常见坑）
git config --global core.autocrlf true

# 让命令行支持中文显示
git config --global core.quotepath false
```

## 容易踩的坑

- ❌ 忘了配置 `user.name / user.email` → 提交时报错或显示奇怪的作者名
- ❌ 在错误的目录里 `git init` → 建了一堆没用的仓库
- ❌ 没写 `.gitignore` 就 `git add .` → 把 node_modules 全提交了，仓库巨大
- ❌ 不 `git status` 就提交 → 提交了一堆无关文件
- ❌ 把 `.git` 文件夹删了 → 历史全没了（但代码还在，只是不再是仓库）
- ❌ 以为提交就等于备份 → 必须 `push` 到远程才算真备份

## 动手练一练

1. 装 Git，验证 `git --version`
2. 配置 `user.name` 和 `user.email`
3. 在一个空文件夹 `git init`，看有没有生成 `.git` 目录
4. 建一个 `README.md`，`git status` 看它的状态
5. `git add` + `git commit`，再用 `git log --oneline` 看历史
6. 写一个 `.gitignore`，把 `node_modules` 忽略掉

## 更多示例：第一次完整的终端记录

```bash
# 1. 建目录 + 进目录
mkdir my-web && cd my-web

# 2. 初始化仓库
git init
# 输出：Initialized empty Git repository in /Users/xxx/my-web/.git/

# 3. 建一个文件
echo "# 我的第一个项目" > README.md

# 4. 看状态
git status
# 输出：Untracked files: README.md

# 5. 加入暂存区
git add README.md
git status
# 输出：Changes to be committed: new file: README.md

# 6. 提交
git commit -m "初始化项目，添加 README"
# 输出：[master (root-commit) abc1234] 初始化项目，添加 README
#       1 file changed, 1 insertion(+)

# 7. 看历史
git log --oneline
# 输出：abc1234 初始化项目，添加 README
```

## 更多示例：第一次配置

```bash
git config --global user.name "小明"
git config --global user.email "xiaoming@example.com"

# 验证
git config --global --list
# user.name=小明
# user.email=xiaoming@example.com
```

## 更多示例：一个标准的 .gitignore

```bash
# 依赖
node_modules/

# 构建产物
dist/
build/

# 日志
*.log

# 系统文件
.DS_Store
Thumbs.db

# 密钥
.env
*.pem
```

**验证生效**：在项目里新建 `node_modules/a.js`，`git status` 里应该完全看不到它。
