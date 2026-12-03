# 22 继承与 super

> **一句话理解**：子类天生带着父类的家底（除 private），还能自己添置新东西、改掉父类某些做法；`super` 就是"我爸那儿"。

## 核心要点

| 规则 | 说明 |
|---|---|
| 单继承 | 一个类只能 `extends` 一个父类 |
| 不能继承 | private 成员、构造方法 |
| 默认父类 | 不写 extends 也继承 `Object` |
| super 三用法 | `super.属性`、`super.方法()`、`super(参数)` |
| 构造链 | 子类构造第一行必是 `super(...)` 或 `this(...)` |

### 继承能带来什么

- 代码复用（父类写好，子类不用重写）
- 扩展能力（子类加新方法）
- 多态的基础

## 示例 1：基本继承

```java
class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public void eat() {
        System.out.println(name + " 在吃东西");
    }
}

class Dog extends Animal {
    public Dog(String name) {
        super(name);                 // 调父类构造
    }

    public void bark() {             // 子类新增能力
        System.out.println(name + " 汪汪叫");
    }
}

public class Test1 {
    public static void main(String[] args) {
        Dog d = new Dog("旺财");
        d.eat();                     // 继承来的方法
        d.bark();                    // 自己的方法
    }
}
```

## 示例 2：super 调父类方法（在父类逻辑上补一点）

```java
class BaseService {
    public void save(String data) {
        System.out.println("1. 校验数据：" + data);
        System.out.println("2. 写入数据库");
    }
}

class LogService extends BaseService {
    @Override
    public void save(String data) {
        System.out.println("0. 记录日志");
        super.save(data);            // 复用父类整套逻辑
        System.out.println("3. 发送通知");
    }
}

public class Test2 {
    public static void main(String[] args) {
        new LogService().save("订单A");
        // 0. 记录日志
        // 1. 校验数据：订单A
        // 2. 写入数据库
        // 3. 发送通知
    }
}
```

## 示例 3：构造方法调用链

```java
class A {
    A() { System.out.println("A()"); }
    A(int x) { System.out.println("A(int) " + x); }
}

class B extends A {
    B() {
        // 这里隐藏了 super(); → 调 A()
        System.out.println("B()");
    }

    B(int x) {
        super(x);                    // 显式调 A(int)
        System.out.println("B(int)");
    }
}

public class Test3 {
    public static void main(String[] args) {
        new B();        // A() 然后 B()
        new B(5);       // A(int) 5 然后 B(int)
    }
}
```

**注意**：如果父类只写了有参构造（没有无参），子类不显式 `super(...)` 就编译错误。

## 示例 4：变量看声明类型，方法看实际对象

```java
class P {
    int x = 1;
    void f() { System.out.println("P.f"); }
}

class C extends P {
    int x = 2;
    void f() { System.out.println("C.f"); }
}

public class Test4 {
    public static void main(String[] args) {
        P p = new C();
        System.out.println(p.x);   // 1 ← 变量看"声明类型"
        p.f();                     // C.f ← 方法看"实际对象"
    }
}
```

## 容易踩的坑

- 父类有 private 成员，子类"看起来"有但访问不了。
- 父类没有无参构造，子类不写 `super(...)` → 编译错误。
- 子类写了同名字段，只是"隐藏"不是"覆盖"，取值看声明类型。
- 构造方法不能被继承，也不能被重写。

## 对应考点

- 程序阅读：构造链输出、变量与方法的取值差异
- 简答：继承的好处、单继承的意义
- 填空：super 的三种用法
