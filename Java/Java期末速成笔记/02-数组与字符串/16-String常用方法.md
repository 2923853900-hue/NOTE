# 16 String 常用方法

> **一句话理解**：字符串的方法分四类——量长短、取内容、找位置、变形（大小写/替换/切割）。

## 核心要点

| 方法 | 作用 | 注意 |
|---|---|---|
| `length()` | 长度 | 方法，带括号 |
| `charAt(i)` | 取某个字符 | i 越界抛异常 |
| `substring(b, e)` | 截取 | **左闭右开** |
| `indexOf(s)` | 首次位置 | 找不到返回 -1 |
| `lastIndexOf(s)` | 最后位置 | 同上 |
| `contains(s)` | 是否包含 | 返回 boolean |
| `replace(a, b)` | 替换 | 返回新串 |
| `split(regex)` | 切割 | 参数是**正则** |
| `trim()` | 去首尾空格 | 中间的不动 |
| `equals / equalsIgnoreCase` | 比较 | 内容比较用这个 |
| `toCharArray()` | 转字符数组 | 遍历常用 |
| `String.valueOf()` | 任意类型转字符串 | 静态方法 |

## 示例 1：量长度、取字符、找位置

```java
public class StringBasic {
    public static void main(String[] args) {
        String s = "Hello, Java";

        System.out.println(s.length());          // 11
        System.out.println(s.charAt(0));         // H
        System.out.println(s.charAt(7));         // J
        System.out.println(s.indexOf("Java"));   // 7
        System.out.println(s.indexOf("a", 8));   // 9，从下标 8 开始找
        System.out.println(s.lastIndexOf("a"));  // 10
        System.out.println(s.indexOf("xyz"));    // -1
        System.out.println(s.contains("Java"));  // true
        System.out.println(s.startsWith("Hel")); // true
        System.out.println(s.endsWith("va"));    // true
    }
}
```

## 示例 2：截取、替换、大小写、去空格

```java
public class StringDeal {
    public static void main(String[] args) {
        String s = "  Hello, Java World  ";

        System.out.println("[" + s.trim() + "]");           // [Hello, Java World]
        System.out.println(s.substring(2, 7));              // Hello
        System.out.println(s.substring(9));                 // Java World
        System.out.println(s.replace("Java", "Python"));     // 全部替换
        System.out.println(s.replaceAll("\\s", ""));         // 去掉所有空白
        System.out.println(s.toUpperCase());
        System.out.println(s.toLowerCase());
        System.out.println("".isEmpty());                    // true
        System.out.println("  ".isBlank());                  // true（JDK11+）
    }
}
```

**注意**：`substring(2, 7)` 得到下标 2、3、4、5、6 共 5 个字符。

## 示例 3：split 切割的坑与技巧

```java
import java.util.Arrays;

public class SplitDemo {
    public static void main(String[] args) {
        String csv = "苹果,香蕉,橙子";
        String[] fruits = csv.split(",");
        System.out.println(Arrays.toString(fruits));      // [苹果, 香蕉, 橙子]

        // 坑：切 "." 不能直接写，因为 . 在正则里表示任意字符
        String ip = "192.168.1.1";
        System.out.println(ip.split(".").length);          // 0！全被切没了
        System.out.println(Arrays.toString(ip.split("\\.")));   // 正确

        // 按任意多个空白切
        String line = "a   b  c";
        System.out.println(Arrays.toString(line.split("\\s+")));  // [a, b, c]

        // 限制切几段
        String date = "2026-12-02";
        System.out.println(Arrays.toString(date.split("-", 2)));  // [2026, 12-02]
    }
}
```

## 示例 4：字符串 ↔ 数字 ↔ 字符数组

```java
public class Convert {
    public static void main(String[] args) {
        int n = Integer.parseInt("123");           // 字符串转整数
        double d = Double.parseDouble("3.14");
        String s1 = String.valueOf(456);           // 任意类型转字符串
        String s2 = "" + 789;                      // 也能这么转

        char[] cs = "abc".toCharArray();
        System.out.println(cs[1]);                 // b
        String back = new String(cs);              // 字符数组转字符串
        System.out.println(back);                  // abc

        // 每个字符挨个处理
        String text = "a1B2c3";
        int letters = 0, digits = 0;
        for (char c : text.toCharArray()) {
            if (Character.isLetter(c)) letters++;
            if (Character.isDigit(c)) digits++;
        }
        System.out.println(letters + " 个字母，" + digits + " 个数字");  // 3 3
    }
}
```

## 容易踩的坑

- `split(".")` 得到空数组，必须写 `split("\\.")`。
- `substring(5, 2)` 参数顺序反了 → `StringIndexOutOfBoundsException`。
- `charAt(0)` 返回 char，赋给 String 需要 `"" + c`。
- `trim()` 只去半角空格，去不掉全角空格和 `\u00A0`。
- 用 `==` 比内容，必须用 `equals`。

## 对应考点

- 编程题：统计字符、反转、判断回文
- 程序阅读：`substring`、`indexOf` 的组合输出
- 选择：`split` 的参数是正则
