# 02 MySQL 安装连接与基本操作

> 一句话理解：先装一个“服务器软件”在后台跑，再用“客户端”连上去输 SQL。

## 1. 两个角色：服务端和客户端

- **MySQL 服务端（mysqld）**：真正存数据、执行 SQL 的程序，开机后一直在后台运行。
- **MySQL 客户端（mysql）**：你打交道的窗口，把 SQL 发给服务端，把结果拿回来显示。

你在课堂里用的 Navicat、DataGrip、Workbench，甚至命令行 `mysql`，都是客户端。

## 2. 安装（课程常见两种方式）

**方式 A：Windows / macOS 官方安装包（MySQL Installer / DMG）**

1. 到 MySQL 官网下载社区版（MySQL Community Server）；
2. Windows 选 MSI Installer，安装时选择 “Server only” 或 “Full”；
3. 设置 root 密码（务必记住，忘了我再帮你也找不回来）；
4. 安装完成后，Windows 服务里会出现 `MySQL80`，确认它正在运行。

**方式 B：集成环境（phpStudy、XAMPP、Docker）**

课程实验常用 phpStudy 一键启动 MySQL，优点是不用配环境变量。

> MySQL 8.0 的默认身份验证插件是 `caching_sha2_password`，一些老客户端（比如旧版 Navicat）连不上。解决办法：升级客户端，或把用户认证方式改为 `mysql_native_password`（见 [19 用户与权限管理](./19-用户与权限管理.md)）。

## 3. 命令行连接

打开终端（Windows 用 PowerShell 或 CMD，macOS/Linux 用 Terminal）：

```bash
# 连接本机 MySQL，用户名 root，回车后会提示输密码
mysql -u root -p

# 连接远程数据库（-h 主机地址，-P 端口，默认 3306）
mysql -h 127.0.0.1 -P 3306 -u root -p
```

连接成功后提示符变成：

```
mysql>
```

## 4. 最常用的几条“客户端命令”

注意：这些是 **mysql 客户端自己的命令**，不是 SQL，不用写分号也能执行（写了也行）。

| 命令 | 作用 |
|---|---|
| `SHOW DATABASES;` | 列出所有数据库 |
| `USE school_db;` | 切换到某个数据库 |
| `SHOW TABLES;` | 列出当前库的所有表 |
| `DESC students;` | 查看表结构（等于 `DESCRIBE students;`） |
| `SHOW CREATE TABLE students\G` | 看建表语句，`\G` 竖着显示更清楚 |
| `SELECT DATABASE();` | 看当前在哪个库 |
| `SELECT VERSION();` | 看 MySQL 版本 |
| `EXIT;` 或 `QUIT;` | 退出 |

示例：

```sql
SHOW DATABASES;
USE school_db;
SHOW TABLES;
SELECT DATABASE(), VERSION();
```

预期结果（最后一行的版本号以你本机为准，例如 8.0.36）：

| DATABASE() | VERSION() |
|---|---|
| school_db | 8.0.36 |

## 5. 示例：从零跑通第一个查询

```sql
-- ① 建库（如果已经按 00 文件建过，跳过）
CREATE DATABASE IF NOT EXISTS school_db DEFAULT CHARACTER SET utf8mb4;
USE school_db;

-- ② 查一下学生表里都有谁
SELECT student_id, name, age FROM students;

-- ③ 只看张三
SELECT * FROM students WHERE name = '张三';
```

预期结果（②）：

| student_id | name | age |
|---|---|---|
| 1 | 张三 | 20 |
| 2 | 李四 | 19 |
| 3 | 王五 | 21 |
| 4 | 赵六 | 20 |
| 5 | 钱七 | 22 |
| 6 | 孙八 | 20 |

预期结果（③）：

| student_id | name | gender | age | class | city |
|---|---|---|---|---|---|
| 1 | 张三 | 男 | 20 | 计科1班 | 北京 |

## 6. 常见坑

1. **忘记 `USE 库名`**：直接 `SELECT * FROM students;` 会报 `ERROR 1046 (3D000): No database selected`。要么先 `USE school_db;`，要么写全名 `school_db.students`。
2. **忘记分号**：SQL 语句以 `;` 结尾；漏了分号，MySQL 会一直等你继续输入，提示符变成 `->`。此时补上 `;` 回车即可。
3. **密码输错**：报 `ERROR 1045 (28000): Access denied for user 'root'@'localhost'`，重置密码需要管理员权限，课堂环境建议找老师/助教。
4. **端口被占用**：报 `ERROR 2003 (HY000): Can't connect to MySQL server`，先确认服务是否启动、端口是否是 3306。

## 7. 小练习

1. 想查看当前 MySQL 里有哪些库，用什么命令？
2. 报 `No database selected` 应该怎么解决？

<details>
<summary>答案</summary>

1. `SHOW DATABASES;`
2. 先执行 `USE 库名;`，或在表名前写库名前缀，如 `SELECT * FROM school_db.students;`

</details>

## 8. 一句话总结

**服务端负责干活，客户端负责下命令；连上后先 `USE` 选库，写 SQL 别忘了分号。**
