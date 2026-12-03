# 09 分支语句：if 与 switch

> **一句话理解**：if 是"如果……就……"，switch 是"看你是几号，对应走哪条路"。

## 核心要点

### if 的规则

- 条件必须是 **boolean**，不能写 `if (1)`
- `else` 只跟**最近一个未配对的 if**
- 建议永远加大括号

### switch 的规则（必背 5 条）

1. 支持类型：`byte/short/char/int`、`String`、`enum`，**不支持 long/float/double/boolean**
2. `case` 后必须是**常量**
3. `case` 值不能重复
4. 漏写 `break` 会**穿透**
5. `default` 可省略、可不在最后

## 示例 1：if-else 判断成绩等级

```java
public class ScoreLevel {
    public static void main(String[] args) {
        int score = 85;

        if (score < 0 || score > 100) {
            System.out.println("成绩不合法");
        } else if (score >= 90) {          // 从高到低判断
            System.out.println("优秀");
        } else if (score >= 75) {
            System.out.println("良好");
        } else if (score >= 60) {
            System.out.println("及格");
        } else {
            System.out.println("不及格");
        }
    }
}
```

**为什么要从高到低**：如果先写 `score >= 60`，95 分会被"及格"先抓走。

## 示例 2：switch 的穿透是特性不是 bug

```java
public class MonthDays {
    public static void main(String[] args) {
        int month = 4;
        int days;

        switch (month) {
            case 1: case 3: case 5: case 7:
            case 8: case 10: case 12:
                days = 31;
                break;                     // 31 天的月份共用一段
            case 4: case 6: case 9: case 11:
                days = 30;
                break;
            case 2:
                days = 28;                 // 简化处理，不考虑闰年
                break;
            default:
                days = -1;
        }

        System.out.println(month + " 月有 " + days + " 天");   // 4 月有 30 天
    }
}
```

## 示例 3：字符串 switch + 箭头写法

```java
public class StringSwitch {
    public static void main(String[] args) {
        String cmd = "start";

        // 老写法：String 可以做 switch（JDK7+）
        switch (cmd) {
            case "start":
                System.out.println("启动");
                break;
            case "stop":
                System.out.println("停止");
                break;
            default:
                System.out.println("未知指令");
        }

        // 新写法（JDK14+）：不穿透，还能直接返回值
        String result = switch (cmd) {
            case "start" -> "启动";
            case "stop" -> "停止";
            default -> "未知指令";
        };
        System.out.println(result);
    }
}
```

## 示例 4：悬垂 else 陷阱

```java
public class DanglingElse {
    public static void main(String[] args) {
        int a = -1, b = 5;

        if (a > 0)
            if (b > 0)
                System.out.println("都大于 0");
        else
            System.out.println("a <= 0");   // 实际配的是内层 if！不会执行

        // 想清楚就加括号
        if (a > 0) {
            if (b > 0) System.out.println("都大于 0");
        } else {
            System.out.println("a <= 0");   // 这样才是外层
        }
    }
}
```

## 容易踩的坑

- `if (x = 3)` 赋值不是判断，编译报错（Java 要求 boolean）。
- switch 忘写 `break`，结果把后面的分支也执行了。
- `case` 后面写变量（`case a:`）不行，必须是常量。
- `switch (long 变量)` 直接编译错误。

## 对应考点

- 选择：switch 支持哪些类型
- 程序阅读：故意穿透的 switch 输出
- 填空：`default` 的作用
- 判断：`else` 与哪个 if 配对
