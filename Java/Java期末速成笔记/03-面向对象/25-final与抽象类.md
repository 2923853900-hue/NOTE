# 25 final 与抽象类

> **一句话理解**：`final` 是"封条"（不许改、不许继承、不许重写）；抽象类是"半成品图纸"（写了一半，剩下等子类补），所以不能直接造对象。

## 核心要点

### final 三种用法

| 修饰 | 效果 |
|---|---|
| 类 | 不能被继承 |
| 方法 | 不能被重写 |
| 变量 | 只能赋值一次（常量） |

**关键细节**：`final` 修饰引用类型，锁的是**地址**，对象内容还能改。

### 抽象类规则

1. 有抽象方法的类必须是抽象类
2. 抽象类**不能实例化**，但**可以有构造方法**
3. 子类必须实现所有抽象方法，否则子类也得是 abstract
4. 抽象类可以有普通方法、成员变量、静态方法
5. `abstract` 不能与 `final`/`private`/`static` 同用

## 示例 1：final 三种用法

```java
final class CannotExtend { }             // ① 类不能被继承

class A {
    final void noOverride() { }          // ② 方法不能被重写
}

class B extends A {
    // void noOverride() { }             // ❌ 编译错误
}

public class FinalDemo {
    final int MAX = 100;                 // ③ 变量只能赋值一次

    public static void main(String[] args) {
        FinalDemo d = new FinalDemo();
        // d.MAX = 200;                  // ❌ 编译错误

        final int[] arr = {1, 2, 3};
        arr[0] = 99;                     // ✅ 内容能改
        // arr = new int[]{4};           // ❌ 地址不能换
        System.out.println(arr[0]);      // 99
    }
}
```

## 示例 2：final 变量的三种赋值时机

```java
public class FinalInit {
    final int a = 1;             // 声明时
    final int b;
    static final int C;

    public FinalInit() {
        b = 2;                   // 构造方法里（每个对象一次）
    }

    static {
        C = 3;                   // 静态块里（类加载时一次）
    }

    public static void main(String[] args) {
        FinalInit f = new FinalInit();
        System.out.println(f.a + f.b + C);    // 6
    }
}
```

## 示例 3：抽象类的基本写法

```java
abstract class Shape {
    protected String color;

    public Shape(String color) {      // 抽象类可以有构造
        this.color = color;
    }

    public abstract double area();    // 抽象方法：只声明不实现

    public void paint() {             // 普通方法：子类直接继承
        System.out.println("给" + color + "图形上色，面积 " + area());
    }
}

class Circle extends Shape {
    private double r;

    public Circle(String color, double r) {
        super(color);
        this.r = r;
    }

    @Override
    public double area() {
        return Math.PI * r * r;
    }
}

class Rect extends Shape {
    private double w, h;

    public Rect(String color, double w, double h) {
        super(color);
        this.w = w;
        this.h = h;
    }

    @Override
    public double area() {
        return w * h;
    }
}

public class AbstractDemo {
    public static void main(String[] args) {
        // Shape s = new Shape("红");   // ❌ 抽象类不能实例化
        Shape[] shapes = { new Circle("红", 2), new Rect("蓝", 3, 4) };
        for (Shape s : shapes) s.paint();
    }
}
```

## 示例 4：子类没实现全部抽象方法会怎样

```java
abstract class Base {
    public abstract void a();
    public abstract void b();
}

class Half extends Base {
    @Override
    public void a() { }              // 只实现了一个
    // 没实现 b()
}

// ❌ 编译错误：Half 必须实现 b()，或者声明为 abstract
// 正确做法：
abstract class Half2 extends Base {
    @Override
    public void a() { }
}
```

## 容易踩的坑

- 抽象类里写 `abstract` 方法带方法体 → 编译错误。
- `abstract class` 里不能有 `private abstract` 方法（矛盾）。
- `final` 类里写抽象方法 → 编译错误。
- 以为 `final` 数组内容也不能改。
- 抽象类不能 `new`，但可以 `new` 它的匿名子类（内部类章节会讲）。

## 对应考点

- 填空：final 修饰类/方法/变量的效果
- 选择：抽象类能否有构造方法（能）
- 判断：`final` 引用类型内容不可改（错）
- 编程题：用抽象类 + 多态算图形面积
