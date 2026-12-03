# 52 Git 常用操作

> 对应视频：第 50 集 ｜ 模块：Git 版本管理

## 一句话理解

日常 90% 的工作就四个命令：**`status` 看状态、`add` 加暂存、`commit` 存档、`push` 推远程**。

其余命令都是"出问题了才用"。

## 一、核心四件套

```bash
git status                     # 看现在改了哪些文件
git add .                      # 把所有改动加入暂存区
git commit -m "完成首页导航"     # 存一次档
git push                       # 推到远程（第一次要 -u）
```

**提交信息怎么写**：写"做了什么"，不是"改了文件"。

```bash
git commit -m "完成首页导航"           # ✅
git commit -m "新增商品列表 hover 效果" # ✅
git commit -m "修改"                  # ❌ 三天后完全想不起改了什么
```

**常见的提交前缀**（团队规范，了解即可）：

| 前缀 | 含义 |
| --- | --- |
| `feat:` | 新功能 |
| `fix:` | 修 bug |
| `style:` | 样式调整（不影响逻辑） |
| `docs:` | 文档 |
| `refactor:` | 重构 |

```bash
git commit -m "feat: 完成小米商城首页轮播"
git commit -m "fix: 修复移动端导航错位"
```

## 二、`git add` 的几种写法

```bash
git add index.html           # 加单个文件
git add css/                 # 加整个目录
git add .                    # 加所有改动（最常用）
git add -A                   # 加所有（包括删除）
git add -p                   # 交互式，逐个选择要不要提交（老手用）
```

**注意 `git add .` 会把"删掉的文件"也一起处理**，`-A` 更彻底。

## 三、查看历史

```bash
git log                      # 完整历史（作者、日期、信息）
git log --oneline            # 一行一条，最常用
git log --oneline --graph    # 带分支图
git log -5                   # 只看最近 5 条
git log --stat               # 看每次改了哪些文件、增删多少行
git log -p                   # 看具体代码 diff
```

**查看某次提交改了什么**：

```bash
git show <commit的hash>
git show HEAD                # 最新一次
git show HEAD~1              # 上一次
```

## 四、查看差异

```bash
git diff                     # 工作区 vs 暂存区（还没 add 的改动）
git diff --staged            # 暂存区 vs 最后一次提交（已经 add 的）
git diff HEAD                # 工作区 vs 最后一次提交（全部改动）
git diff --stat              # 只统计改了哪些文件、几行
```

**提交前一定先 `git diff --staged` 看一眼**，确认没把调试代码、密钥提交上去。

## 五、撤销与后悔药（分场景）

### 场景一：改坏了，还没 add

```bash
git checkout -- index.html     # 恢复到上次提交的样子（本地修改丢弃，慎用！）
git restore index.html         # 新写法，效果一样
```

### 场景二：已经 add 了，想撤出暂存区

```bash
git reset HEAD index.html        # 从暂存区拿出来（文件内容不变）
git restore --staged index.html  # 新写法
```

### 场景三：已经 commit 了，想改提交信息

```bash
git commit --amend -m "新的提交信息"     # 只改最后一次提交
```

### 场景四：已经 commit，想撤销这次提交（保留改动）

```bash
git reset --soft HEAD~1        # 撤销提交，改动回到暂存区（最安全）
git reset HEAD~1               # 撤销提交，改动回工作区
git reset --hard HEAD~1        # 撤销提交，改动全丢（危险！）
```

**口诀**：

- `--soft`：只退提交，代码留着
- 默认（mixed）：退提交 + 退暂存，代码留着
- `--hard`：全抹掉，**没有后悔药**

### 场景五：代码彻底乱，想回到某个版本

```bash
git log --oneline              # 先找到目标版本的 hash
git reset --hard <hash>        # 回到那一版（会丢失之后的改动）
```

**更安全的替代方案**：先开个分支再 reset，或者用 `git revert`（生成一个"反向提交"，历史保留）。

```bash
git revert <hash>              # 撤销某次提交，但保留历史（团队协作推荐）
```

## 六、分支

```bash
git branch                     # 看所有本地分支
git branch dev                 # 创建 dev 分支
git checkout dev               # 切到 dev（老写法）
git switch dev                 # 切分支（新写法，更清楚）
git switch -c feature-login    # 创建并切换（最常用）

git merge feature-login        # 把 feature-login 合并到当前分支
git branch -d dev              # 删除已合并的分支
git branch -D dev              # 强制删除（没合并也删，慎用）
```

**典型工作流**：

```bash
git switch -c feature-nav        # 1. 从主线切个分支做功能
# ...写代码...
git add . && git commit -m "feat: 导航"    # 2. 在分支上提交
git switch main                  # 3. 回主线
git merge feature-nav            # 4. 合并
git branch -d feature-nav        # 5. 删掉功能分支
```

## 七、暂存现场（切分支时很有用）

```bash
git stash                 # 把还没提交的改动"存起来"
git stash list            # 看存了几份
git stash pop             # 取回最近一份（并从栈里删）
git stash apply           # 取回但不删
git stash drop            # 删掉最近一份
```

**场景**：写到一半，突然要切去修个紧急 bug，但代码还没法提交 → `git stash` 暂存，修完再 `pop` 回来。

## 八、一个完整的日常循环

```bash
git pull                     # 1. 先拉最新代码（防止冲突）
# ...写代码...
git status                   # 2. 看改了什么
git add .
git diff --staged            # 3. 确认改动
git commit -m "feat: xxx"
git push                     # 4. 推上去
```

**为什么先 `pull` 再写**：别人可能已经改了你正在改的文件，先同步能减少冲突。

## 九、常见报错与处理

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `fatal: not a git repository` | 当前目录不是仓库 | `cd` 到项目根目录，或 `git init` |
| `nothing to commit` | 没有新改动 | 正常，说明没东西要提交 |
| `Please tell me who you are` | 没配用户名邮箱 | `git config --global user.name/email` |
| `Updates were rejected` | 远程有你本地没有的提交 | 先 `git pull`，再 `push` |
| `CONFLICT (content)` | 合并冲突 | 手动改文件里的 `<<<<<<<` 标记 |
| `detached HEAD` | 切到了某个提交而不是分支 | `git switch main` 回来 |

## 容易踩的坑

- ❌ 提交信息写"修改"、"更新" → 历史毫无价值
- ❌ `git add .` 前不看 `status` → 把 node_modules、密钥、临时文件全提交了
- ❌ 用 `git reset --hard` 不备份 → 改动永久丢失
- ❌ 忘了先 `pull` 就 `push` → 被拒绝
- ❌ 在 `detached HEAD` 上提交 → 提交"悬空"，切走后找不回来
- ❌ 把 `git checkout -- .` 当"撤销"随手用 → 所有未提交改动全丢
- ❌ 合并冲突时直接删掉 `<<<<<<<` 整段 → 可能把别人的代码删了

## 动手练一练

1. 建仓库，改一个文件，走一遍 `status → add → commit → log`
2. 用 `git diff` 看未暂存的改动，`git diff --staged` 看已暂存的
3. 改坏一个文件，用 `git restore` 恢复
4. 提交后想改提交信息，用 `--amend`
5. 开一个分支写点东西，合并回主线，再删掉分支
6. 故意制造一次冲突（两个分支改同一行），手动解决

## 更多示例：一次"提交到回退"的完整流程

```bash
# 1. 改了两个文件
git status
#  modified:   index.html
#  modified:   css/style.css

# 2. 只提交 html（先看 diff）
git diff index.html
git add index.html
git commit -m "feat: 首页增加轮播结构"

# 3. 提交 css
git add css/style.css
git commit -m "style: 轮播样式"

# 4. 看历史
git log --oneline -3

# 5. 想撤销最后一次提交（保留改动）
git reset --soft HEAD~1
git status
#  Changes to be committed: css/style.css

# 6. 重新提交（用更准确的信息）
git commit -m "style: 轮播圆点与箭头样式"
```

## 更多示例：写代码写到一半要切分支

```bash
git stash                   # 暂存当前改动
git switch hotfix           # 切去修紧急 bug
# ...修完并提交...
git switch -c feature-nav   # 切回自己的功能分支
git stash pop               # 把刚才的改动取回来
```

## 更多示例：查看某次提交改了什么

```bash
git log --oneline
# e12ab34 fix: 修复移动端导航错位
# a1b2c3d feat: 完成首页轮播

git show e12ab34            # 看这次提交的完整 diff
git show e12ab34 --stat     # 只看改了哪些文件
```

## 更多示例：提交信息怎么写才可读

```bash
# ❌
git commit -m "改了点东西"
git commit -m "更新"

# ✅
git commit -m "feat: 新增商品卡片 hover 上浮效果"
git commit -m "fix: 修复 ios 下 sticky 导航抖动"
git commit -m "style: 统一卡片圆角为 8px"
git commit -m "docs: 补充 README 运行说明"
```
