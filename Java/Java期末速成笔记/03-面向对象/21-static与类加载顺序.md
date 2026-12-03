# 21 static 与类加载顺序

> **一句话理解**：static 的东西属于"类"本身，不属于任何对象——全班共用一块黑板，谁来都能看见，不用先有学生。

## 核心要点

| 用法 | 含义 |
|---|---|
| `static 变量` | 类变量，所有对象共享一份 |
| `static 方法` | 类方法，不用 new 就能调，**没有 this** |
| `static 代码块` | 类加载时执行一次 |
| `static final` | 真正的全局常量（全大写命名） |
| 静态导入 | `import static java.lang.Math.*;` |

### 三条限制

1. 静态方法不能使用 `this` / `super`
2. 静态方法不能直接访问实例变量、实例方法
3. 实例方法可以访问静态成员（反过来不行）

### 类加载顺序（必背）

`父静态 → 子静态 → 父实例块 → 父构造 → 子实例块 → 子构造`

## 示例 1：静态变量被所有对象共享

```java
public class Counter {
    static int total = 0;        // 全班共用
    int personal = 0;            // 每人一个

    public Counter() {
        total++;
        personal++;
    }

    public static void main(String[] args) {
        Counter c1 = new Counter();
        Counter c2 = new Counter();
        Counter c3 = new Counter();

        System.out.println("total = " + Counter.total);       // 3
        System.out.println("c1.personal = " + c1.personal);   // 1
        System.out.println("c3.personal = " + c3.personal);   // 1
    }
}
```

## 示例 2：静态方法不能碰实例成员

```java
public class StaticRule {
    int x = 10;                  // 实例变量
    static int y = 20;           // 静态变量

    public void instanceMethod() {
        System.out.println(x + y);   // ✅ 实例方法里两个都能用
    }

    public static void staticMethod() {
        System.out.println(y);       // ✅ 静态能用静态
        // System.out.println(x);    // ❌ 静态不能直接用实例变量
        // System.out.println(this.x); // ❌ 没有 this
    }

    public static void main(String[] args) {
        StaticRule.staticMethod();          // 类名直接调
        new StaticRule().instanceMethod();  // 实例方法要对象
    }
}
```

## 示例 3：类加载顺序实测（考试原题）

```java
class Father {
    static { System.out.println("1 父静态块"); }
    { System.out.println("3 父实例块"); }
    Father() { System.out.println("4 父构造"); }
}

class Son extends Father {
    static { System.out.println("2 子静态块"); }
    { System.out.println("5 子实例块"); }
    Son() { System.out.println("6 子构造"); }
}

public class LoadOrder {
    public static void main(String[] args) {
        System.out.println("--- 第一次 new ---");
        new Son();
        System.out.println("--- 第二次 new ---");
        new Son();
    }
}
```

输出：

```
--- 第一次 new ---
1 父静态块
2 子静态块
3 父实例块
4 父构造
5 子实例块
6 子构造
--- 第二次 new ---
3 父实例块
4 父构造
5 子实例块
6 子构造
```

**关键**：静态块只执行一次，且父类先于子类。

## 示例 4：静态代码块做初始化

```java
public class Config {
    static String version;
    static int[] table;

    static {
        version = "1.0.0";
        table = new int[10];
        for (int i = 0; i < table.length; i++) table[i] = i * i;
        System.out.println("配置已加载");
    }

    public static void main(String[] args) {
        System.out.println(version);      // 1.0.0
        System.out.println(table[3]);     // 9
    }
}
```

## 容易踩的坑

- 在静态方法里写 `this.name` → 编译错误。
- 以为静态变量"每个对象各一份" → 实际共享。
- 以为静态块每次 new 都执行 → 只执行一次。
- 静态方法里调用实例方法（不创建对象）→ 编译错误。
- 子类"重写"静态方法其实只是隐藏，不参与多态。

## 对应考点

- 程序阅读：类加载顺序的输出（超高频）
- 选择：静态方法能访问什么
- 填空：类变量与实例变量的区别
- 判断：静态方法可以被重写（错，是被隐藏）
