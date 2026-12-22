# 18 事务与 ACID

> 一句话理解：事务把多条 SQL 绑成一个整体——**要么全成功，要么全当没发生过**。

## 1. 经典例子：转账

A 给 B 转 100 元，数据库里要做两件事：

```
A 账户 -100  →  B 账户 +100
```

如果第一步成功、第二步失败（断电/报错），钱就凭空消失了。事务保证这两步同生共死。

## 2. 事务的 ACID 四大特性（必考）

| 特性 | 英文 | 通俗解释 |
|---|---|---|
| 原子性 | Atomicity | 要么全做，要么全不做（回滚） |
| 一致性 | Consistency | 事务前后数据都合法（钱总数不变） |
| 隔离性 | Isolation | 多个事务同时跑，互不干扰 |
| 持久性 | Durability | 提交后数据永久保存，断电也不丢 |

## 3. 基本语法

```sql
START TRANSACTION;   -- 或 BEGIN，开始事务
-- 一组 SQL 操作
COMMIT;              -- 提交：全部生效
ROLLBACK;            -- 回滚：全部撤销

SAVEPOINT 名;        -- 设置保存点
ROLLBACK TO 名;      -- 回滚到保存点
```

MySQL 默认**自动提交**（`autocommit=1`）：每条 SQL 执行完立即生效，不能回滚。开启事务后，直到 COMMIT 才真正保存。

## 4. 示例 1：提交成功

```sql
USE school_db;

CREATE TABLE accounts (
  id      INT PRIMARY KEY,
  name    VARCHAR(20),
  balance DECIMAL(10,2)
);
INSERT INTO accounts VALUES (1, '张三', 1000), (2, '李四', 1000);

START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;

SELECT * FROM accounts;
```

预期结果：

| id | name | balance |
|---|---|---|
| 1 | 张三 | 900.00 |
| 2 | 李四 | 1100.00 |

## 5. 示例 2：回滚（中途出错）

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 50 WHERE id = 1;
SELECT * FROM accounts WHERE id = 1;   -- 当前会话里看到 850
ROLLBACK;
SELECT * FROM accounts WHERE id = 1;   -- 回到 900
```

预期结果（回滚后）：

| id | name | balance |
|---|---|---|
| 1 | 张三 | 900.00 |

## 6. 示例 3：用 SAVEPOINT 部分回滚

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 10 WHERE id = 1;
SAVEPOINT sp1;
UPDATE accounts SET balance = balance - 20 WHERE id = 1;
ROLLBACK TO sp1;   -- 撤销第二次修改，保留第一次
COMMIT;

SELECT balance FROM accounts WHERE id = 1;  -- 预期 890.00
```

## 7. 示例 4：关闭自动提交（了解）

```sql
SELECT @@autocommit;      -- 1 表示自动提交开启
SET autocommit = 0;       -- 关闭：之后每条 SQL 都要手动 COMMIT
-- 用完记得 SET autocommit = 1;
```

注意：DDL 语句（`CREATE`、`ALTER`、`DROP`）**会隐式提交**，无法回滚。

## 8. 隔离级别（面试高频）

MySQL 支持四种隔离级别，隔离性从弱到强：

| 隔离级别 | 脏读 | 不可重复读 | 幻读 |
|---|---|---|---|
| READ UNCOMMITTED（读未提交） | 可能 | 可能 | 可能 |
| READ COMMITTED（读已提交） | 不会 | 可能 | 可能 |
| **REPEATABLE READ（可重复读）** | 不会 | 不会 | 基本不会（InnoDB 用间隙锁解决大部分场景） |
| SERIALIZABLE（串行化） | 不会 | 不会 | 不会 |

MySQL InnoDB 的**默认级别是 REPEATABLE READ**；Oracle、SQL Server 默认是 READ COMMITTED。

三个现象：

- **脏读**：读到别人还没提交的数据（他一回滚，你读的就不存在了）；
- **不可重复读**：同一事务里两次读同一行，结果不一样（别人 UPDATE 提交了）；
- **幻读**：同一事务里两次查同一个范围，第二次多出了新行（别人 INSERT 提交了）。

```sql
-- 查看当前隔离级别
SELECT @@transaction_isolation;

-- 设置（会话级）
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

## 9. 常见坑

1. **DDL 不能回滚**：事务里执行 `CREATE TABLE` 会隐式提交前面的操作。
2. **忘记 COMMIT**：会话断开时未提交的事务会自动回滚，白忙一场。
3. **长事务**：事务开太久不提交，会一直占着锁，别人改不了数据。
4. **MyISAM 引擎不支持事务**：必须用 InnoDB（MySQL 5.5.5 起默认就是 InnoDB）。
5. **回滚只影响数据操作**：AUTO_INCREMENT 的编号不会退回。

## 10. 小练习

1. 事务的四个特性分别叫什么？
2. 执行 `BEGIN; UPDATE ...; ROLLBACK;` 后，UPDATE 的结果还在吗？

<details>
<summary>答案</summary>

1. 原子性、一致性、隔离性、持久性（ACID）。
2. 不在。ROLLBACK 撤销事务里所有 DML 操作。

</details>

## 11. 一句话总结

**BEGIN 开始、COMMIT 提交、ROLLBACK 撤销；ACID 保证数据安全；InnoDB 默认 REPEATABLE READ。**
