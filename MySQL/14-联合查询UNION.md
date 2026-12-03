# 14 联合查询 UNION

> 一句话理解：UNION 把**两个查询结果上下摞起来**，变成一列结果。

## 1. 基本语法

```sql
SELECT 列1, 列2 FROM 表A WHERE 条件
UNION [ALL]
SELECT 列1, 列2 FROM 表B WHERE 条件;
```

- `UNION`：自动**去重**（相同行只留一条）；
- `UNION ALL`：**不去重**，性能更好；
- 上下两个 SELECT 的**列数必须相同**，对应列的类型最好兼容；
- 结果列名取**第一个 SELECT** 的列名。

## 2. 示例 1：UNION 与 UNION ALL 的区别

```sql
USE school_db;

-- 计科1班 + 计科2班的学生
SELECT student_id, name, class FROM students WHERE class = '计科1班'
UNION
SELECT student_id, name, class FROM students WHERE class = '计科2班';

-- 故意制造重复行看区别
SELECT name FROM students WHERE class = '计科1班'
UNION ALL
SELECT name FROM students WHERE name = '张三';
```

预期结果（第一句）：

| student_id | name | class |
|---|---|---|
| 1 | 张三 | 计科1班 |
| 2 | 李四 | 计科1班 |
| 3 | 王五 | 计科2班 |
| 5 | 钱七 | 计科2班 |

预期结果（第二句，`UNION ALL` 保留重复）：

| name |
|---|
| 张三 |
| 李四 |
| 张三 |

如果第二句改成 `UNION`（不加 ALL），结果只有“张三、李四”，重复的张三被去掉。

## 3. 示例 2：用 UNION 模拟“一个条件下的两种统计”

需求：分别统计 90 分以上和 60 分以下的人数，放在同一列结果里。

```sql
SELECT '优秀(>=90)' AS 档次, COUNT(*) AS 人数 FROM scores WHERE score >= 90
UNION ALL
SELECT '及格(60~89)' AS 档次, COUNT(*) AS 人数 FROM scores WHERE score BETWEEN 60 AND 89
UNION ALL
SELECT '不及格(<60)' AS 档次, COUNT(*) AS 人数 FROM scores WHERE score < 60
UNION ALL
SELECT '缺考(NULL)' AS 档次, COUNT(*) AS 人数 FROM scores WHERE score IS NULL;
```

预期结果：

| 档次 | 人数 |
|---|---|
| 优秀(>=90) | 4 |
| 及格(60~89) | 6 |
| 不及格(<60) | 1 |
| 缺考(NULL) | 1 |

核对：>=90 的有 92.5、95、90、99 = 4 条；60～89 的有 88、78.5、67、81、85.5、73 = 6 条；<60 的 59 = 1 条；NULL = 1 条；合计 12 条 ✓

## 4. UNION 与 JOIN 的区别（别混）

| 对比 | UNION | JOIN |
|---|---|---|
| 拼接方向 | **上下**拼（行变多） | **左右**拼（列变多） |
| 要求 | 列数相同 | 有连接条件 ON |
| 典型场景 | 合并同类报表 | 拼接相关表的数据 |

```
UNION:        JOIN:
A的列 |       A的列 | B的列
A的行         行1(拼上B的对应行)
B的行         行2(拼上B的对应行)
```

## 5. 排序与限制

想对 UNION 的整体结果排序，要在**最后一条 SELECT 后面**写 ORDER BY / LIMIT：

```sql
SELECT name AS 姓名 FROM students WHERE gender = '男'
UNION ALL
SELECT course_name FROM courses
ORDER BY 姓名 DESC
LIMIT 5;
```

预期结果：按字符串降序排，取前 5 条（中文字串按 utf8mb4_unicode_ci 排序规则比较，大致按拼音/编码顺序，姓名和课程名混在一起）。

> 单个 SELECT 里写 ORDER BY 意义不大，MySQL 会优化掉；要么包一层子查询，要么放在最后统一排序。

## 6. 常见坑

1. **列数不一致**：报 `ERROR 1222 (21000): The used SELECT statements have a different number of columns`。
2. **列类型不兼容**：把数字列和字符串列 UNION，结果会被转成字符串，可能不是你想要的顺序。
3. **以为 UNION 很慢就用 UNION ALL**：`UNION` 要去重、要排序，确实慢一点；但如果你需要去重就别为了快而用 ALL。
4. **列名取错**：别名只认第一个 SELECT，写 `ORDER BY 第二个查询的别名` 会报错。

## 7. 小练习

1. 用 UNION 查询“陈老师教的课程名”和“计科1班的学生名”，列名叫“名称”。
2. `UNION` 和 `UNION ALL` 哪个会去掉重复行？

<details>
<summary>答案</summary>

1. `SELECT course_name AS 名称 FROM courses WHERE teacher='陈老师' UNION SELECT name FROM students WHERE class='计科1班';`
2. `UNION` 会去重；`UNION ALL` 保留所有行，性能更好。

</details>

## 8. 一句话总结

**UNION 上下拼行、要去重；UNION ALL 不去掉重更快；列数必须一样，排序写在最后。**
