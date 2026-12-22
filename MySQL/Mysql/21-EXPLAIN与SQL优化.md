# 21 EXPLAIN 与 SQL 优化

> 一句话理解：EXPLAIN 让 MySQL 告诉你“我打算怎么查”，用它判断有没有走索引、有没有全表扫描。

## 1. 基本用法

```sql
EXPLAIN SELECT * FROM students WHERE student_id = 1;
```

在任意 `SELECT` 前加 `EXPLAIN` 即可；`DESCRIBE SELECT ...` 是同一种写法（考试里可能见到）。

## 2. 结果列的含义

| 列 | 含义 | 关注点 |
|---|---|---|
| `id` | 查询序号 | 越大越先执行；相同 id 从上到下执行 |
| `select_type` | 查询类型 | SIMPLE、PRIMARY、SUBQUERY、DERIVED、UNION |
| `table` | 访问哪张表 | |
| `partitions` | 匹配的分区 | 一般 NULL |
| `type` | **访问类型** | 最重要，见下表 |
| `possible_keys` | 可能用的索引 | |
| `key` | **实际用的索引** | NULL 表示没走索引 |
| `key_len` | 使用的索引长度 | 联合索引用了几列 |
| `rows` | **预估扫描行数** | 越小越好 |
| `filtered` | 过滤后剩余百分比 | |
| `Extra` | 附加信息 | Using index 好；Using filesort / Using temporary 要警惕 |

`type` 从好到差：

```
system > const > eq_ref > ref > range > index > ALL
  最好                                      最差（全表扫描）
```

- `const`：主键/唯一索引命中一行；
- `ref`：普通索引匹配；
- `range`：索引范围查询（`BETWEEN`、`<`、`>`）；
- `index`：扫描整个索引树；
- `ALL`：扫描整张表，需要优化。

## 3. 示例：对比加索引前后

```sql
USE school_db;

-- ① 没有 student_id 索引时（如果 00 建表时建了外键，MySQL 会自动给外键列建索引）
EXPLAIN SELECT * FROM scores WHERE student_id = 3;

-- ② 用主键查
EXPLAIN SELECT * FROM students WHERE student_id = 3;

-- ③ 用没有索引的 age 查
EXPLAIN SELECT * FROM students WHERE age = 20;
```

预期结果（②，主键命中）：

| id | type | possible_keys | key | rows |
|---|---|---|---|---|
| 1 | const | PRIMARY | PRIMARY | 1 |

预期结果（③，没有索引）：

| id | type | possible_keys | key | rows |
|---|---|---|---|---|
| 1 | ALL | NULL | NULL | 6 |

> 注意：`scores.student_id` 因为建了外键，MySQL 会自动给它创建索引，所以 ① 大概率已经是 `ref`。这就是 [17 索引](./17-索引.md) 里加索引前后对比能成立的原因（那张示例表没有外键）。

## 4. 优化案例 1：避免 SELECT *

```sql
-- 不推荐：查回所有列，可能回表
EXPLAIN SELECT * FROM students WHERE name = '张三';

-- 推荐：只查需要的列，配合覆盖索引
ALTER TABLE students ADD INDEX idx_name_age (name, age);
EXPLAIN SELECT name, age FROM students WHERE name = '张三';
```

第二条 `Extra` 里应该出现 `Using index`：**覆盖索引，不用回表**。

## 5. 优化案例 2：最左前缀失效

```sql
ALTER TABLE students ADD INDEX idx_class_age (class, age);

EXPLAIN SELECT * FROM students WHERE class = '计科1班' AND age = 20;
-- key = idx_class_age，type = ref

EXPLAIN SELECT * FROM students WHERE age = 20;
-- key = NULL，type = ALL，索引白建了
```

## 6. 优化案例 3：JOIN 的驱动表

```sql
EXPLAIN
SELECT s.name, c.course_name
FROM students s
JOIN scores sc ON s.student_id = sc.student_id
JOIN courses c ON sc.course_id = c.course_id;
```

预期结果的 id / table 组合（优化器可能调整顺序，这里展示典型情况）：

| id | select_type | table | type | key |
|---|---|---|---|---|
| 1 | SIMPLE | c | ALL | NULL |
| 1 | SIMPLE | sc | ref | PRIMARY 或自动外键索引 |
| 1 | SIMPLE | s | eq_ref | PRIMARY |

原则：**小表驱动大表**（让结果集小的表先查），JOIN 的关联列上必须有索引。

## 7. Extra 里常见的信息

| Extra | 含义 | 好坏 |
|---|---|---|
| `Using index` | 覆盖索引，不回表 | ✅ 好 |
| `Using where` | 用 WHERE 过滤 | 正常 |
| `Using filesort` | 额外排序（不一定用文件） | ⚠️ 关注，可加合适索引 |
| `Using temporary` | 用了临时表（GROUP BY / DISTINCT） | ⚠️ 关注 |
| `Using join buffer` | 没有索引，用连接缓存 | ⚠️ 该加索引了 |

## 8. SQL 优化 checklist（背下来）

1. 只查需要的列，不用 `SELECT *`；
2. WHERE/JOIN/ORDER BY 的列建合适的索引；
3. 遵守联合索引最左前缀；
4. 不在索引列上做函数、运算；
5. LIKE 不用前导 `%`；
6. 用 `EXPLAIN` 验证 `type` 至少到 `range`，`key` 不是 NULL；
7. 分页深翻页用主键范围条件代替大 OFFSET；
8. 避免隐式类型转换（字符串列传数字、数字列传字符串）。

## 9. 常见坑

1. **EXPLAIN 不执行 SQL**：它只看执行计划（部分情况下子查询会实际执行），不会改数据。
2. **rows 是预估值**：基于统计信息，不精确但足够判断趋势；`ANALYZE TABLE 表名;` 可更新统计。
3. **小表不用索引很正常**：优化器觉得“扫 6 行比查目录还快”。
4. **type=index 不等于好**：它仍然扫了整个索引树，大表里也慢。

## 10. 小练习

1. EXPLAIN 结果里，`type` 从好到差排序，写出中间三个：const、___、___、index、ALL。
2. `Extra` 里出现 `Using filesort` 说明什么？

<details>
<summary>答案</summary>

1. `eq_ref`、`ref`、`range`（完整顺序：system > const > eq_ref > ref > range > index > ALL）。
2. 说明 MySQL 需要额外排序（可能用内存或临时文件），ORDER BY 的列没有合适的索引时可考虑优化。

</details>

## 11. 一句话总结

**EXPLAIN 看 type、key、rows、Extra；目标是避免 ALL 全表扫描，争取 const/ref/range 和 Using index。**
