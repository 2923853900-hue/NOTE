# 08 基础查询 SELECT

> 一句话理解：SELECT 就是“告诉我你要看哪几列、哪几行”。

## 1. 基本语法

```sql
SELECT [DISTINCT] 列名1, 列名2, 表达式 AS 别名
FROM 表名
[WHERE 条件]
[GROUP BY 列名]
[HAVING 分组后条件]
[ORDER BY 列名 [ASC|DESC]]
[LIMIT 行数];
```

执行顺序（理解它，写复杂查询就不会懵）：

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

## 2. 最基础的三种查法

```sql
USE school_db;

-- ① 查指定列（推荐：要什么查什么）
SELECT student_id, name, age FROM students;

-- ② 查所有列（* 只在学习/临时查看时用）
SELECT * FROM students;

-- ③ 加条件
SELECT name, age FROM students WHERE age >= 21;
```

预期结果（③）：

| name | age |
|---|---|
| 王五 | 21 |
| 钱七 | 22 |

## 3. 给列起别名（AS）

```sql
SELECT
  name           AS 姓名,
  age            AS 年龄,
  class          AS 班级,
  age + 5        AS 五年后年龄,
  CONCAT(name, '同学') AS 称呼
FROM students
WHERE student_id = 1;
```

预期结果：

| 姓名 | 年龄 | 班级 | 五年后年龄 | 称呼 |
|---|---|---|---|---|
| 张三 | 20 | 计科1班 | 25 | 张三同学 |

说明：

- `AS` 可以省略：`SELECT name 姓名 FROM students;` 效果一样，但写上更清楚；
- `CONCAT()` 用来拼接字符串；
- 别名只是“显示名”，不能用在同级的 `WHERE` 里（见常见坑）。

## 4. 常量列与表达式

```sql
SELECT
  name,
  '在校'        AS 状态,
  score * 1.0  AS 分数,
  score + 5    AS 加分后
FROM scores
WHERE student_id = 1;
```

预期结果：

| name | 状态 | 分数 | 加分后 |
|---|---|---|---|
| 张三 | 在校 | 92.50 | 97.50 |
| 张三 | 在校 | 88.00 | 93.00 |

注意：上面这条 SQL 其实会报错——`scores` 表里根本没有 `name` 列：

```
ERROR 1054 (42S22): Unknown column 'name' in 'field list'
```

**正确写法**要去 `students` 表取姓名（用 JOIN，见 [12 多表连接](./12-多表连接JOIN.md)），或者暂时只查分数：

```sql
SELECT
  student_id,
  '在校'       AS 状态,
  score,
  score + 5    AS 加分后
FROM scores
WHERE student_id = 1;
```

预期结果：

| student_id | 状态 | score | 加分后 |
|---|---|---|---|
| 1 | 在校 | 92.50 | 97.50 |
| 1 | 在校 | 88.00 | 93.00 |
| 1 | 在校 | NULL | NULL |

> 第三条是缺考记录：`NULL + 5` 还是 `NULL`。**NULL 参与任何算术运算，结果都是 NULL。**

## 5. 空值处理：IFNULL

```sql
SELECT
  student_id,
  course_id,
  score,
  IFNULL(score, 0) AS 分数补0
FROM scores
WHERE student_id = 1;
```

预期结果：

| student_id | course_id | score | 分数补0 |
|---|---|---|---|
| 1 | 1 | 92.50 | 92.50 |
| 1 | 2 | 88.00 | 88.00 |
| 1 | 4 | NULL | 0.00 |

> 把缺考当 0 分只是“展示策略”，统计平均分时是否把 NULL 当 0，要听老师的业务定义。

## 6. 常见坑

1. **`SELECT *` 的坏处**：查到不需要的列、网络传输多、表结构一变输出结果就变。写项目代码时明确列名。
2. **别名在 WHERE 里用不了**：`SELECT age + 5 AS a FROM students WHERE a > 25;` 报错 `Unknown column 'a'`。解决：`WHERE age + 5 > 25`，或用子查询/在 HAVING 里用。
3. **列不存在**：`Unknown column 'xxx' in 'field list'` → 用 `DESC 表名;` 看看到底有哪些列。
4. **NULL 的算术**：`NULL + 1 = NULL`，不是 1；想当 0 用 `IFNULL`。
5. **字符串拼接**：MySQL 里用 `CONCAT()`，不用 `+`（`+` 只做加法）。

## 7. 小练习

1. 写出查询：显示所有学生的姓名和所在班级，列名显示为“姓名”“班级”。
2. 为什么 `SELECT name FROM scores` 会报错？

<details>
<summary>答案</summary>

1. `SELECT name AS 姓名, class AS 班级 FROM students;`
2. `scores` 表里没有 `name` 列；姓名在 `students` 表里，要连表查询。

</details>

## 8. 一句话总结

**SELECT 选列、FROM 选表、WHERE 选行；别名让结果好看，NULL 让算术失效。**
