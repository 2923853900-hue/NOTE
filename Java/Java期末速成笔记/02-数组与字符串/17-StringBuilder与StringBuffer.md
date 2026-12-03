# 17 StringBuilder 与 StringBuffer

> **一句话理解**：String 是"每次重刻钢板"，StringBuilder 是"一块能涂改的白板"，改完再定型；StringBuffer 是"加了锁的白板"，安全但慢一点。

## 核心要点

| 类 | 可变 | 线程安全 | 速度 | 用在哪 |
|---|---|---|---|---|
| String | ❌ | 安全（不可变） | 慢 | 常量、少量拼接 |
| StringBuilder | ✅ | ❌ | **快** | 单线程拼接（首选） |
| StringBuffer | ✅ | ✅（synchronized） | 较慢 | 多线程共享 |

常用方法：`append`、`insert`、`delete`、`replace`、`reverse`、`toString`、`length`、`charAt`、`setCharAt`。

## 示例 1：增删改查一套

```java
public class SB基本操作 {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Hello");

        sb.append(", Java");            // 追加
        sb.insert(0, ">> ");            // 指定位置插入
        System.out.println(sb);         // >> Hello, Java

        sb.delete(0, 3);                // 删 [0,3)
        System.out.println(sb);         // Hello, Java

        sb.replace(0, 5, "Hi");         // 替换 [0,5)
        System.out.println(sb);         // Hi, Java

        sb.reverse();
        System.out.println(sb);         // avaJ ,iH

        System.out.println(sb.length());        // 9
        System.out.println(sb.charAt(0));       // a
        sb.setCharAt(0, 'A');
        System.out.println(sb);                 // AvaJ ,iH

        String s = sb.toString();               // 定型成 String
        System.out.println(s);
    }
}
```

## 示例 2：链式调用（append 返回自己）

```java
public class Chain {
    public static void main(String[] args) {
        String html = new StringBuilder()
                .append("<ul>")
                .append("<li>首页</li>")
                .append("<li>课程</li>")
                .append("</ul>")
                .toString();

        System.out.println(html);
    }
}
```

**为什么能链式**：`append()` 的返回值是 `this`，所以可以一直点下去。

## 示例 3：循环拼接 vs String 拼接

```java
public class Compare {
    public static void main(String[] args) {
        // ❌ 反例
        String s = "";
        for (int i = 1; i <= 5; i++) {
            s += i + ",";
        }
        System.out.println(s);          // 1,2,3,4,5,

        // ✅ 正例：去掉末尾多余逗号
        StringBuilder sb = new StringBuilder();
        for (int i = 1; i <= 5; i++) {
            sb.append(i).append(",");
        }
        sb.deleteCharAt(sb.length() - 1);
        System.out.println(sb);         // 1,2,3,4,5

        // 更省事：String.join
        System.out.println(String.join("-", "a", "b", "c"));   // a-b-c
    }
}
```

## 示例 4：回文判断（双指针 + StringBuilder 对照）

```java
public class Palindrome {
    // 方法1：StringBuilder 反转后比较
    static boolean isPalindrome1(String s) {
        String clean = s.toLowerCase().replaceAll("[^a-z0-9]", "");
        return clean.contentEquals(new StringBuilder(clean).reverse());
    }

    // 方法2：双指针（效率更高，不额外创建字符串）
    static boolean isPalindrome2(String s) {
        String clean = s.toLowerCase().replaceAll("[^a-z0-9]", "");
        int i = 0, j = clean.length() - 1;
        while (i < j) {
            if (clean.charAt(i) != clean.charAt(j)) return false;
            i++; j--;
        }
        return true;
    }

    public static void main(String[] args) {
        System.out.println(isPalindrome1("A man, a plan, a canal: Panama"));  // true
        System.out.println(isPalindrome2("hello"));                            // false
    }
}
```

## 容易踩的坑

- 把 StringBuilder 当 String 用 `==` 比较 → 比地址。
- `delete(start, end)` 同样是左闭右开。
- 多线程共享同一个 StringBuilder 会出问题，要换 StringBuffer 或加锁。
- `sb.length()` 是方法，不是属性。
- 每次循环都 `new StringBuilder()` 再拼，等于没优化。

## 对应考点

- 选择：三者区别（可变性、线程安全）
- 编程题：用 StringBuilder 反转字符串、拼 HTML
- 简答：为什么循环里不用 `String +=`
