# 12 多表连接 JOIN

> 一句话理解：数据分散在几张表里（姓名在 students，分数在 scores），JOIN 就是按“共同的列”把它们拼成一张大表。

## 1. 连接的类型

| 类型 | 关键字 | 结果 |
|---|---|---|
| 内连接 | `INNER JOIN` / `JOIN` | 只保留两边都匹配上的行 |
| 左外连接 | `LEFT JOIN` | 保留左表全部行，右表没匹配上就填 NULL |
| 右外连接 | `RIGHT JOIN` | 保留右表全部行，左表没匹配上就填 NULL |
| 自连接 | 表自己 JOIN 自己 | 查“同一张表里行与行”的关系 |

```
students              scores              courses
student_id  ──JOIN──> student_id          course_id ──JOIN──> course_id
```

## 2. 示例 1：内连接（最常用）

```sql
USE school_db;

SELECT s.name, s.class, sc.score
FROM students s
INNER JOIN scores sc ON s.student_id = sc.student_id
WHERE sc.score IS NOT NULL
ORDER BY sc.score DESC
LIMIT 4;
```

预期结果：

| name | class | score |
|---|---|---|
| 孙八 | 软件1班 | 99.00 |
| 李四 | 计科1班 | 95.00 |
| 张三 | 计科1班 | 92.50 |
| 赵六 | 软件1班 | 90.00 |

`ON s.student_id = sc.student_id` 就是“连接条件”：只有当学号相等时，两张表的行才拼在一起。

## 3. 示例 2：三表连接

需求：显示“谁、哪门课、考了多少分”。

```sql
SELECT
  s.name        AS 姓名,
  c.course_name AS 课程,
  c.credit      AS 学分,
  sc.score      AS 分数
FROM scores sc
JOIN students s ON sc.student_id = s.student_id
JOIN courses  c ON sc.course_id  = c.course_id
WHERE sc.student_id = 2;
```

预期结果：

| 姓名 | 课程 | 学分 | 分数 |
|---|---|---|---|
| 李四 | 数据库原理 | 4 | 95.00 |
| 李四 | 大学英语 | 3 | 78.50 |

> 三表连接没有必要写三张表的笛卡尔积！**每加一张表，就配一个 JOIN ... ON 条件。**

## 4. 示例 3：左连接（看“没有成绩的学生”）

```sql
SELECT
  s.name,
  COUNT(sc.score) AS 有成绩的科目数,
  IFNULL(MAX(sc.score), 0) AS 最高分
FROM students s
LEFT JOIN scores sc ON s.student_id = sc.student_id
GROUP BY s.student_id, s.name
ORDER BY s.student_id;
```

预期结果：

| name | 有成绩的科目数 | 最高分 |
|---|---|---|
| 张三 | 2 | 92.50 |
| 李四 | 2 | 95.00 |
| 王五 | 2 | 81.00 |
| 赵六 | 2 | 90.00 |
| 钱七 | 1 | 59.00 |
| 孙八 | 2 | 99.00 |

张三有 3 条成绩记录，但一条是 NULL，`COUNT(sc.score)` 只数非 NULL，所以是 2。

经典用法：找“一门课都没选的学生”。

```sql
SELECT s.name
FROM students s
LEFT JOIN scores sc ON s.student_id = sc.student_id
WHERE sc.score_id IS NULL;
```

预期结果：**空**（示例数据里每个学生都有成绩）。如果往 students 插入一个没有成绩的学生，他就会出现在结果里。

## 5. 示例 4：自连接（自己连自己）

需求：找出住在同一个城市的学生 pair。

```sql
SELECT a.name AS 学生A, b.name AS 学生B, a.city AS 城市
FROM students a
JOIN students b
  ON a.city = b.city
 AND a.student_id < b.student_id;
```

预期结果：

| 学生A | 学生B | 城市 |
|---|---|---|
| 张三 | 王五 | 北京 |

`a.student_id < b.student_id` 的作用是：避免自己和自己配对，也避免“张三-王五”和“王五-张三”重复出现。

## 6. ON 和 WHERE 的区别（左连接高频坑）

```sql
-- 写法 A：条件放 WHERE → 左连接退化成内连接
SELECT s.name, sc.score
FROM students s LEFT JOIN scores sc ON s.student_id = sc.student_id
WHERE sc.score >= 60;

-- 写法 B：条件放 ON → 保留所有学生，不满足的显示 NULL
SELECT s.name, sc.score
FROM students s LEFT JOIN scores sc
  ON s.student_id = sc.student_id AND sc.score >= 60;
```

- 写法 A：先在 ON 阶段拼表，再用 WHERE 过滤掉 NULL 行 → 只有及格的记录，钱七的 59 没了。
- 写法 B：只有“分数 >= 60”的记录才被拼上来，学生行全都保留 → 钱七仍在结果里，score 是 NULL。

**规则：想保留左表全部行，就把“针对右表的筛选条件”写在 ON 后面。**

## 7. 常见坑

1. **忘记写 ON**：`FROM students, scores` 会产生 N×M 行（笛卡尔积，6×12=72 行），结果全是乱配的。
2. **连接条件写错列**：`ON s.student_id = sc.course_id` 语法没问题但逻辑全错；用 `DESC` 确认列名含义。
3. **LEFT JOIN 后用右表列做 WHERE 条件**：会把 NULL 行过滤掉，退化成 INNER JOIN。
4. **重复列名**：两张表都有 `name` 时，写 `name` 会报 `Column 'name' in field list is ambiguous`，要写 `s.name` 或给别名。
5. **多对多**：一个学生多条成绩、一门课多条成绩，JOIN 后行数可能变多，这是正常的；统计时注意先去重。

## 8. 小练习

1. 查询每门课的名字和选课人数（含没人选的课）。
2. 查询张三的所有成绩（显示课程名和分数）。
3. INNER JOIN 和 LEFT JOIN 在“右表没有匹配行”时有什么不同？

<details>
<summary>答案</summary>

1. `SELECT c.course_name, COUNT(sc.score_id) AS 选课人数 FROM courses c LEFT JOIN scores sc ON c.course_id = sc.course_id GROUP BY c.course_id, c.course_name;`
2. `SELECT c.course_name, sc.score FROM scores sc JOIN students s ON sc.student_id=s.student_id JOIN courses c ON sc.course_id=c.course_id WHERE s.name='张三';`
3. INNER JOIN 直接丢掉该行；LEFT JOIN 保留左表行，右表列填 NULL。

</details>

## 9. 一句话总结

**JOIN 用 ON 写连接条件；INNER 只留匹配行，LEFT 保留左表全部，RIGHT 保留右表全部；自连接记得加别名。**
