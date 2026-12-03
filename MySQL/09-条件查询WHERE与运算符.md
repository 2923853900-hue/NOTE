# 09 条件查询 WHERE 与运算符

> 一句话理解：WHERE 就是筛选条件，只留下“满足条件”的行。

## 1. 运算符速查

| 类型 | 运算符 | 例子 |
|---|---|---|
| 比较 | `=`、`!=` 或 `<>`、`>`、`<`、`>=`、`<=` | `age >= 21` |
| 范围 | `BETWEEN a AND b`（含两端） | `age BETWEEN 19 AND 21` |
| 集合 | `IN (...)`、`NOT IN (...)` | `city IN ('北京','上海')` |
| 模糊 | `LIKE`、`NOT LIKE` | `name LIKE '张%'` |
| 空值 | `IS NULL`、`IS NOT NULL` | `score IS NULL` |
| 逻辑 | `AND`、`OR`、`NOT` | `age > 20 AND gender = '男'` |

## 2. 示例 1：比较与范围

```sql
USE school_db;

-- 年龄大于 20 的学生
SELECT name, age FROM students WHERE age > 20;

-- 年龄在 19～21 之间（包含 19 和 21）
SELECT name, age FROM students WHERE age BETWEEN 19 AND 21;

-- 不在计科1班和软件1班的学生
SELECT name, class FROM students
WHERE class NOT IN ('计科1班', '软件1班');
```

预期结果（第一句）：

| name | age |
|---|---|
| 王五 | 21 |
| 钱七 | 22 |

预期结果（第二句）：

| name | age |
|---|---|
| 李四 | 19 |
| 张三 | 20 |
| 赵六 | 20 |
| 孙八 | 20 |
| 王五 | 21 |

预期结果（第三句）：

| name | class |
|---|---|
| 王五 | 计科2班 |
| 钱七 | 计科2班 |

## 3. 示例 2：模糊查询 LIKE（重点）

`%` 代表**任意多个字符**（包括 0 个），`_` 代表**任意一个字符**。

```sql
-- 姓张的学生
SELECT name FROM students WHERE name LIKE '张%';

-- 名字里带“三”的
SELECT name FROM students WHERE name LIKE '%三%';

-- 两个字的名字
SELECT name FROM students WHERE name LIKE '__';

-- 姓王且名字只有一个字
SELECT name FROM students WHERE name LIKE '王_';
```

预期结果：

| 查询 | 结果 |
|---|---|
| `LIKE '张%'` | 张三 |
| `LIKE '%三%'` | 张三 |
| `LIKE '__'` | 李四、王五、赵六、钱七、孙八、张三（都是两个字） |
| `LIKE '王_'` | 王五 |

> 想查 `%` 或 `_` 本身，要转义：`LIKE '%\%%'`（查含 % 的），或 `LIKE '%\_%' ESCAPE '\'`。

## 4. 示例 3：NULL 的正确查法（高频考点）

```sql
-- 缺考记录（分数为 NULL）
SELECT student_id, course_id, score FROM scores WHERE score IS NULL;

-- 有城市信息的学生
SELECT name, city FROM students WHERE city IS NOT NULL;

-- 错误写法（查不到任何结果！）
-- SELECT * FROM scores WHERE score = NULL;
```

预期结果（第一句）：

| student_id | course_id | score |
|---|---|---|
| 1 | 4 | NULL |

预期结果（第二句）：5 个学生（张三、李四、王五、赵六、孙八），钱七的 city 是 NULL 被排除。

> **记死：NULL 只能用 `IS NULL` / `IS NOT NULL` 判断。** `= NULL` 和 `!= NULL` 的结果永远是“未知”，不是真也不是假，所以一行都筛不出来。

## 5. 示例 4：AND / OR 与优先级

```sql
-- 计科1班的男生
SELECT name, class, gender FROM students
WHERE class = '计科1班' AND gender = '男';

-- 20 岁以上的男生，或者女生
SELECT name, age, gender FROM students
WHERE (age > 20 AND gender = '男') OR gender = '女';
```

预期结果（第一句）：

| name | class | gender |
|---|---|---|
| 张三 | 计科1班 | 男 |

预期结果（第二句）：

| name | age | gender |
|---|---|---|
| 李四 | 19 | 女 |
| 赵六 | 20 | 女 |
| 王五 | 21 | 男 |
| 钱七 | 22 | 男 |
| 孙八 | 20 | 女 |

> **AND 的优先级高于 OR**。`A OR B AND C` 会被当成 `A OR (B AND C)`。不确定就加括号，括号永远最优先，也最好读。

## 6. 示例 5：NOT 与取反

```sql
SELECT name, age FROM students WHERE NOT (age >= 21);
-- 等价于 WHERE age < 21
```

预期结果：

| name | age |
|---|---|
| 张三 | 20 |
| 李四 | 19 |
| 赵六 | 20 |
| 孙八 | 20 |

## 7. 常见坑

1. **`BETWEEN` 包含边界**：`BETWEEN 1 AND 10` 等价于 `>= 1 AND <= 10`，不是 `< 10`。
2. **字符串必须加引号**：`WHERE name = 张三` 报 `Unknown column '张三'`。
3. **`NULL` 的坑**：`WHERE score != 60` **查不出** NULL 分数的行；NULL 既不等于 60，也不“不等于”60。
4. **`NOT IN` 遇到 NULL**：`WHERE city NOT IN ('北京', NULL)` 会返回空结果，因为 NULL 让整个判断变成未知。用 NOT IN 时先确认列表里没有 NULL。
5. **`LIKE` 不用索引的情况**：`LIKE '%张'`（前面带 %）通常用不上普通索引，数据量大时慢，见 [17 索引](./17-索引.md)。

## 8. 小练习

写出 SQL：

1. 查询分数在 80 到 90 之间（含）的成绩记录；
2. 查询城市为空的学生姓名；
3. 查询姓“王”或姓“李”的学生。

<details>
<summary>答案</summary>

1. `SELECT * FROM scores WHERE score BETWEEN 80 AND 90;`
2. `SELECT name FROM students WHERE city IS NULL;`（钱七）
3. `SELECT name FROM students WHERE name LIKE '王%' OR name LIKE '李%';`

</details>

## 9. 一句话总结

**WHERE 用比较、BETWEEN、IN、LIKE 筛行；NULL 只能 IS NULL；AND 比 OR 优先，拿不准就加括号。**
