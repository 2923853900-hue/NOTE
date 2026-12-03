# 33 Lambda 与方法引用

> **一句话理解**：Lambda 就是"把一段代码当成值传进去"，只对函数式接口（只有一个抽象方法的接口）有效；方法引用是 Lambda 的进一步简写。

## 核心要点

### 语法三形态

```java
() -> 表达式                 // 无参
x -> x * 2                   // 单参，括号可省
(a, b) -> { return a + b; }  // 多参 + 返回值
```

### 四个内置函数式接口

| 接口 | 方法 | 含义 |
|---|---|---|
| `Supplier<T>` | `T get()` | 只产不消 |
| `Consumer<T>` | `void accept(T)` | 只消不产 |
| `Function<T,R>` | `R apply(T)` | 一进一出 |
| `Predicate<T>` | `boolean test(T)` | 判断 |

**变量捕获**：Lambda 用外部局部变量，该变量必须"事实 final"（赋值后不再改）。

## 示例 1：从匿名内部类到 Lambda

```java
public class Lambda1 {
    public static void main(String[] args) {
        // 匿名内部类
        Runnable r1 = new Runnable() {
            @Override
            public void run() {
                System.out.println("匿名内部类");
            }
        };

        // Lambda
        Runnable r2 = () -> System.out.println("Lambda");

        r1.run();
        r2.run();

        new Thread(r2).start();
    }
}
```

## 示例 2：四种常见用法

```java
import java.util.*;
import java.util.function.*;

public class Lambda2 {
    public static void main(String[] args) {
        // 1. 排序比较器
        List<String> names = new ArrayList<>(List.of("banana", "apple", "cherry"));
        names.sort((a, b) -> a.length() - b.length());
        System.out.println(names);          // [apple, banana, cherry]

        // 2. forEach
        names.forEach(n -> System.out.println(n));

        // 3. 函数式接口变量
        Function<String, Integer> len = s -> s.length();
        Predicate<String> isEmpty = s -> s.isEmpty();
        Consumer<String> print = s -> System.out.println("值：" + s);
        Supplier<String> sup = () -> "供给";

        System.out.println(len.apply("abcd"));   // 4
        System.out.println(isEmpty.test(""));   // true
        print.accept("hi");
        System.out.println(sup.get());

        // 4. 线程
        new Thread(() -> System.out.println("子线程")).start();
    }
}
```

## 示例 3：变量捕获的限制

```java
public class Capture {
    public static void main(String[] args) {
        int x = 10;                       // 之后没再改 → 事实 final
        Runnable r = () -> System.out.println(x);
        r.run();

        int y = 1;
        y = 2;                            // 改了
        // Runnable r2 = () -> System.out.println(y);   // ❌ 编译错误
    }
}
```

**为什么**：Lambda 可能在其他线程执行，编译器要求捕获的值不能变，避免看到"半新半旧"的数据。

## 示例 4：方法引用的四种形式

```java
import java.util.*;
import java.util.function.*;

class Student {
    String name;
    Student(String name) { this.name = name; }
    public String toString() { return name; }
}

public class MethodRef {
    public static void main(String[] args) {
        // ① 静态方法引用：类::静态方法
        Function<String, Integer> f1 = Integer::parseInt;
        System.out.println(f1.apply("123"));

        // ② 特定对象的方法引用：对象::方法
        Consumer<String> c1 = System.out::println;
        c1.accept("打印我");

        // ③ 某类型的方法引用：类::实例方法（第一个参数当调用者）
        Function<String, Integer> f2 = String::length;
        System.out.println(f2.apply("abcd"));

        // ④ 构造方法引用：类::new
        Supplier<Student> s1 = Student::new;         // 无参不行，这里只演示语法
        Function<String, Student> s2 = Student::new; // 一个参数的构造
        System.out.println(s2.apply("小明"));
    }
}
```

**判断口诀**：参数"正好"是方法的参数，返回值"正好"是方法的返回值 → 就能用 `::`。

## 容易踩的坑

- 对非函数式接口用 Lambda（接口有两个抽象方法）→ 编译错误。
- 捕获的局部变量后来又赋值 → 编译错误。
- `Function<T,R>` 的 `apply`、`Consumer` 的 `accept`、`Predicate` 的 `test` 记混。
- 方法引用参数个数对不上 → 编译错误，别硬套。

## 对应考点

- 填空：四个函数式接口的抽象方法名
- 选择：哪个接口能用 Lambda
- 编程题：用 Lambda 写比较器、线程任务
