# 39 try-with-resources 与常见异常

> **一句话理解**：凡是实现了 `AutoCloseable` 的资源（流、连接、Scanner），写进 try 的括号里，出了 try 自动关，不用在 finally 里判空。

## 核心要点

```java
try (资源1; 资源2) { ... } catch (...) { ... }
```

- 资源必须实现 `AutoCloseable`
- 多个资源用分号隔开，关闭顺序与声明**相反**
- 出了 try 自动 `close()`，异常也会先关再抛

### 九大常见异常

| 异常 | 触发 |
|---|---|
| `NullPointerException` | 对 null 调方法/取属性 |
| `ArrayIndexOutOfBoundsException` | 数组下标越界 |
| `StringIndexOutOfBoundsException` | 字符串下标越界 |
| `ArithmeticException` | 整数除零 |
| `ClassCastException` | 强转到不兼容类型 |
| `NumberFormatException` | 字符串转数字失败 |
| `IllegalArgumentException` | 传了非法参数 |
| `ConcurrentModificationException` | 遍历时修改集合 |
| `StackOverflowError` | 递归太深（Error） |

## 示例 1：老写法 vs 新写法

```java
import java.io.*;

public class OldWay {
    public static void main(String[] args) {
        BufferedReader br = null;
        try {
            br = new BufferedReader(new FileReader("a.txt"));
            System.out.println(br.readLine());
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if (br != null) {
                try { br.close(); } catch (IOException ignored) { }
            }
        }
    }
}
```

```java
import java.io.*;

public class NewWay {
    public static void main(String[] args) {
        try (BufferedReader br = new BufferedReader(new FileReader("a.txt"))) {
            System.out.println(br.readLine());
        } catch (IOException e) {
            System.out.println("读取失败：" + e.getMessage());
        }
    }
}
```

## 示例 2：多个资源的关闭顺序

```java
class Res implements AutoCloseable {
    private String name;

    Res(String name) { this.name = name; System.out.println("打开 " + name); }

    @Override
    public void close() {
        System.out.println("关闭 " + name);
    }
}

public class MultiRes {
    public static void main(String[] args) {
        try (Res a = new Res("A"); Res b = new Res("B")) {
            System.out.println("使用中");
        }
        // 打开 A → 打开 B → 使用中 → 关闭 B → 关闭 A
    }
}
```

## 示例 3：九大异常现场演示

```java
import java.util.*;

public class CommonExceptions {
    public static void main(String[] args) {
        // 1. 空指针
        try { String s = null; s.length(); }
        catch (NullPointerException e) { System.out.println("NPE"); }

        // 2. 数组越界
        try { int[] a = new int[2]; System.out.println(a[2]); }
        catch (ArrayIndexOutOfBoundsException e) { System.out.println("数组越界"); }

        // 3. 除零
        try { System.out.println(10 / 0); }
        catch (ArithmeticException e) { System.out.println("除零"); }

        // 4. 数字格式
        try { Integer.parseInt("abc"); }
        catch (NumberFormatException e) { System.out.println("格式错"); }

        // 5. 类型转换
        try {
            Object o = "str";
            Integer i = (Integer) o;
        } catch (ClassCastException e) { System.out.println("强转失败"); }

        // 6. 遍历时修改
        try {
            List<String> list = new ArrayList<>(List.of("a", "b"));
            for (String s : list) list.remove(s);
        } catch (ConcurrentModificationException e) { System.out.println("遍历删除"); }
    }
}
```

## 示例 4：NumberFormatException 的正确处理

```java
import java.util.Scanner;

public class ParseSafe {
    static int toInt(String s, int def) {
        try {
            return Integer.parseInt(s.trim());
        } catch (NumberFormatException e) {
            return def;                 // 解析失败给默认值
        }
    }

    public static void main(String[] args) {
        System.out.println(toInt("123", -1));   // 123
        System.out.println(toInt(" 12 ", -1)); // 12
        System.out.println(toInt("abc", -1));   // -1
        System.out.println(toInt("", -1));      // -1
        System.out.println(toInt(null, -1));    // -1（注意 null 也会抛）
    }
}
```

**坑**：`Integer.parseInt(null)` 抛的是 `NumberFormatException`（不是 NPE），但 `s.trim()` 在 null 时会先抛 NPE。写法要注意顺序。

## 容易踩的坑

- try-with-resources 括号里放的不是 `AutoCloseable` → 编译错误。
- 多个资源的关闭顺序是**反的**，写日志时别搞错。
- `Integer.parseInt(null)` 抛 `NumberFormatException`（面试常问）。
- 除零用 double 不抛异常（`10.0 / 0` 得到 Infinity）。
- `ClassCastException` 是运行时异常，编译期不检查。

## 对应考点

- 选择：以下代码抛什么异常
- 填空：try-with-resources 的语法、关闭顺序
- 编程题：安全地把字符串转成数字
