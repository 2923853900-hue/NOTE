# 29 包装类与 Integer 缓存

> **一句话理解**：基本类型很轻便，但不能当对象、进不了集合；包装类就是给它套个壳，变成对象。

## 核心要点

| 基本类型 | 包装类 |
|---|---|
| byte | Byte |
| short | Short |
| int | **Integer** |
| long | Long |
| float | Float |
| double | Double |
| char | **Character** |
| boolean | Boolean |

装箱：int → Integer（`Integer.valueOf`）；拆箱：Integer → int（`intValue`），JDK5 后自动。

**Integer 缓存**：-128 ~ 127 的对象会被复用，超出范围每次 new。

## 示例 1：装箱拆箱与两种转换写法

```java
public class BoxingDemo {
    public static void main(String[] args) {
        Integer a = 100;              // 自动装箱
        int b = a;                    // 自动拆箱
        Integer c = Integer.valueOf(100);   // 手动装箱（走缓存）
        int d = c.intValue();               // 手动拆箱

        System.out.println(a + b + c + d);

        // 集合里只能放包装类
        java.util.List<Integer> list = new java.util.ArrayList<>();
        list.add(1);                  // 自动装箱成 Integer
        System.out.println(list.get(0) + 1);
    }
}
```

## 示例 2：Integer 缓存坑（必考）

```java
public class CacheDemo {
    public static void main(String[] args) {
        Integer a = 127, b = 127;
        System.out.println(a == b);        // true（缓存范围内，同一对象）

        Integer c = 128, d = 128;
        System.out.println(c == d);        // false（超范围，各自 new）
        System.out.println(c.equals(d));   // true（内容相同）

        Integer e = -128, f = -128;
        System.out.println(e == f);        // true

        Integer g = -129, h = -129;
        System.out.println(g == h);        // false
    }
}
```

**结论**：比较包装类的值，**永远用 equals** 或先转成 int 再比。

## 示例 3：null 拆箱的空指针

```java
public class UnboxNPE {
    static int addOne(int x) { return x + 1; }

    public static void main(String[] args) {
        Integer n = null;
        try {
            int r = n;                 // 自动拆箱，n 是 null
            System.out.println(r);
        } catch (NullPointerException e) {
            System.out.println("拆箱空指针");
        }

        try {
            addOne(n);                 // 传参时也会自动拆箱
        } catch (NullPointerException e) {
            System.out.println("传参空指针");
        }
    }
}
```

## 示例 4：常用转换与进制

```java
public class ConvertDemo {
    public static void main(String[] args) {
        int n = Integer.parseInt("123");          // 字符串 → int
        double d = Double.parseDouble("3.14");
        String s = String.valueOf(456);           // 任意 → 字符串

        System.out.println(Integer.toBinaryString(10));    // 1010
        System.out.println(Integer.toHexString(255));      // ff
        System.out.println(Integer.parseInt("ff", 16));   // 255

        System.out.println(Integer.MAX_VALUE);   // 2147483647
        System.out.println(Integer.MIN_VALUE);   // -2147483648

        // 包装类也能直接转不同进制字符串
        System.out.println(Integer.toString(10, 2));       // 1010

        try {
            Integer.parseInt("12a");
        } catch (NumberFormatException e) {
            System.out.println("不是数字：" + e.getMessage());
        }
    }
}
```

## 容易踩的坑

- `Integer a = 128; Integer b = 128; a == b` 是 false。
- `null` 的 Integer 参与运算或拆箱 → NPE。
- `Integer.parseInt(null)` → `NumberFormatException`（不是 NPE）。
- 以为 `new Integer(100) == new Integer(100)` 是 true（false，new 不走缓存）。
- `Character` 没有 `parseChar`，用 `charAt`。

## 对应考点

- 选择：`Integer a=128,b=128; a==b` 的结果
- 填空：八种包装类名字（`char → Character`）
- 判断：自动拆箱可能导致 NPE（对）
