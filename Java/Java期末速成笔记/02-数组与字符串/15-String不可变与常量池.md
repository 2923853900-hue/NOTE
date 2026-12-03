# 15 String 不可变与常量池

> **一句话理解**：String 像一块刻好的钢板，想改只能重新刻一块；"hello" 这种字面量会被存进一个公共仓库（常量池），同样的字面量大家共用一块。

## 核心要点

| 事实 | 说明 |
|---|---|
| 不可变 | 内部 `final char[]`（JDK9+ 是 byte[]），任何"修改"都产生新对象 |
| 常量池 | 字面量 `"abc"` 进池复用；`new String("abc")` 强制在堆新建 |
| `==` | 比地址（是不是同一个对象） |
| `equals` | 比内容（String 已重写过） |
| 编译期合并 | `"a" + "b"` 编译时直接合成 `"ab"` 进池 |

## 示例 1：不可变的证据

```java
public class Immutable {
    public static void main(String[] args) {
        String s = "abc";

        s.toUpperCase();               // 返回新字符串，但没接收
        System.out.println(s);         // abc，原值没变

        String up = s.toUpperCase();
        System.out.println(up);        // ABC

        s = s + "d";                   // 不是改，是新建 "abcd" 让 s 指向它
        System.out.println(s);         // abcd

        String t = "  hi  ";
        System.out.println(t.trim());  // hi
        System.out.println("[" + t + "]");   // [  hi  ] 原值不变
    }
}
```

## 示例 2：常量池与 new 的区别（必考）

```java
public class PoolDemo {
    public static void main(String[] args) {
        String a = "hello";                 // 字面量 → 常量池
        String b = "hello";                 // 复用池中同一个对象
        String c = new String("hello");     // new → 堆里新对象

        System.out.println(a == b);         // true
        System.out.println(a == c);         // false
        System.out.println(a.equals(c));    // true

        // intern()：把堆里的字符串"塞回"池，返回池中对象
        String d = c.intern();
        System.out.println(a == d);         // true

        // 编译期能算的常量会合并
        String e = "he" + "llo";
        System.out.println(a == e);         // true

        // 有变量参与就在运行期创建
        String p = "he";
        String q = p + "llo";
        System.out.println(a == q);         // false
    }
}
```

## 示例 3：字符串拼接的性能差异

```java
public class ConcatPerf {
    public static void main(String[] args) {
        long start = System.currentTimeMillis();

        String s = "";
        for (int i = 0; i < 20000; i++) {
            s += i;                     // 每次都新建对象，很慢
        }

        long mid = System.currentTimeMillis();
        System.out.println("String 拼接耗时：" + (mid - start) + " ms，长度 " + s.length());

        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 20000; i++) {
            sb.append(i);
        }
        long end = System.currentTimeMillis();
        System.out.println("StringBuilder 耗时：" + (end - mid) + " ms，长度 " + sb.length());
    }
}
```

## 示例 4：字符串作为方法参数（还是值传递）

```java
public class StringParam {
    static void change(String s) {
        s = s + "!";
        System.out.println("方法内：" + s);
    }

    public static void main(String[] args) {
        String s = "hi";
        change(s);
        System.out.println("方法外：" + s);   // hi，没变（String 不可变 + 值传递）
    }
}
```

## 容易踩的坑

- 用 `==` 比较两个字符串内容，结果时对时错。
- 以为 `s.toUpperCase()` 会改 s，忘了接收返回值。
- `new String("abc")` 会创建两个对象（池里一个、堆里一个）——选择题爱考。
- 循环里用 `+=` 拼字符串，数据量大时明显卡。

## 对应考点

- 选择：`==` 与 `equals` 的区别、`new String` 创建几个对象
- 程序阅读：常量池比较的输出
- 简答：String 为什么不可变、有什么好处（线程安全、可缓存 hash）
