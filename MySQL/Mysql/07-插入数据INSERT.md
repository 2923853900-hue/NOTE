# 07 插入数据 INSERT

> 一句话理解：INSERT 就是往表里“填一行新记录”。

## 1. 基本语法

```sql
-- 写法一：指定列名（推荐！列名和值一一对应）
INSERT INTO 表名 (列1, 列2, ...) VALUES (值1, 值2, ...);

-- 写法二：不写列名，值必须按表结构的列顺序全部给齐
INSERT INTO 表名 VALUES (值1, 值2, ...);

-- 一次插多行
INSERT INTO 表名 (列1, 列2) VALUES
(值1a, 值2a),
(值1b, 值2b),
(值1c, 值2c);

-- 把查询结果插进表
INSERT INTO 目标表 (列1, 列2) SELECT 列1, 列2 FROM 源表 WHERE 条件;
```

## 2. 示例：往 school_db 里插入数据

```sql
USE school_db;

-- ① 指定列插入（auto_increment 的 score_id 不用给）
INSERT INTO scores (student_id, course_id, score, exam_date)
VALUES (1, 3, 82.00, '2026-01-20');

-- ② 一次插多行
INSERT INTO students (student_id, name, gender, age, class, city) VALUES
(7, '周九', '男', 21, '计科1班', '杭州'),
(8, '吴十', '女', 19, '软件1班', '南京');

-- ③ 插入 NULL：缺考
INSERT INTO scores (student_id, course_id, score, exam_date)
VALUES (2, 2, NULL, '2026-01-20');

-- ④ 验证
SELECT student_id, name, city FROM students WHERE student_id >= 7;
SELECT score_id, student_id, course_id, score FROM scores WHERE score_id >= 13;
```

预期结果（④ 第一句）：

| student_id | name | city |
|---|---|---|
| 7 | 周九 | 杭州 |
| 8 | 吴十 | 南京 |

预期结果（④ 第二句）：

| score_id | student_id | course_id | score |
|---|---|---|---|
| 13 | 1 | 3 | 82.00 |
| 14 | 2 | 2 | NULL |

因为 `score_id` 是自增列，原本最大是 12，所以新记录自动得到 13、14。

## 3. 把查询的结果插进去（INSERT ... SELECT）

```sql
-- 建一张“优秀学生表”，把平均分 >= 90 的学生存进去
CREATE TABLE top_students (
  student_id INT PRIMARY KEY,
  name       VARCHAR(50),
  avg_score  DECIMAL(5,2)
);

INSERT INTO top_students (student_id, name, avg_score)
SELECT s.student_id, s.name, AVG(sc.score)
FROM students s
JOIN scores sc ON s.student_id = sc.student_id
GROUP BY s.student_id, s.name
HAVING AVG(sc.score) >= 90;

SELECT * FROM top_students;
```

预期结果（按 00 文件的原始数据计算）：

| student_id | name | avg_score |
|---|---|---|
| 1 | 张三 | 90.25 |

算一遍每个人的平均分（忽略 NULL）：

| 学生 | 分数 | 平均分 |
|---|---|---|
| 张三 | 92.5、88、NULL | 90.25 |
| 李四 | 95、78.5 | 86.75 |
| 王五 | 67、81 | 74.00 |
| 赵六 | 90、85.5 | 87.75 |
| 钱七 | 59 | 59.00 |
| 孙八 | 99、73 | 86.00 |

只有张三 >= 90。`AVG` 自动忽略 NULL，所以张三的 NULL 那条不参与计算。

## 4. 插入冲突怎么办：ON DUPLICATE KEY UPDATE

```sql
-- 如果 student_id=1 已存在，就把名字改成“张三丰”；不存在就插入
INSERT INTO students (student_id, name, gender, age, class)
VALUES (1, '张三丰', '男', 21, '计科1班')
ON DUPLICATE KEY UPDATE name = '张三丰', age = 21;

SELECT name, age FROM students WHERE student_id = 1;
```

预期结果：

| name | age |
|---|---|
| 张三丰 | 21 |

注意：这条语句会**改动原始数据**。做完练习后，如果要恢复 00 文件的示例数据，把 `name` 和 `age` 改回去即可：

```sql
UPDATE students SET name = '张三', age = 20 WHERE student_id = 1;
```

## 5. 常见坑

1. **字符串不加引号**：`VALUES (1, 张三)` 会报 `Unknown column '张三'`。字符串必须写 `'张三'`。
2. **列和值数量对不上**：报 `ERROR 1136 (21S01): Column count doesn't match value count at row 1`。
3. **日期格式写错**：用 `'2026-01-10'`，不要写 `'2026/1/10'` 或 `'10-01-2026'`。
4. **不写列名**：一旦表结构改了（加了一列），原来的 INSERT 就全错位。**考试和项目里都写列名**。
5. **自增列给值**：给了也不会错，但可能和后续自增值冲突，一般别给。

## 6. 小练习

1. 写一条 SQL：给 `courses` 表插入一门新课“操作系统”，4 学分，任课老师“赵老师”，课程号 5。
2. `INSERT INTO students VALUES (9, '测试')` 为什么会报错？

<details>
<summary>答案</summary>

1. `INSERT INTO courses (course_id, course_name, credit, teacher) VALUES (5, '操作系统', 4, '赵老师');`
2. 列数不匹配：`students` 有 6 列，只给了 2 个值；另外不写列名时值必须按 student_id、name、gender、age、class、city 的顺序给齐。

</details>

## 7. 一句话总结

**INSERT 一定要写列名；多行插入用逗号隔开；NULL 直接写 NULL；自增列不用管。**
