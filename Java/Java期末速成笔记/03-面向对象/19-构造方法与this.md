# 19 构造方法与 this

> **一句话理解**：构造方法是对象的"出厂设置"，`new` 时自动执行；`this` 是"我自己"——用来区分同名变量、调用本类方法、返回自身。

## 核心要点

| 规则 | 说明 |
|---|---|
| 名字 | 与类名完全相同 |
| 返回值 | **没有**，连 void 都不写 |
| 默认构造 | 一个都没写时，编译器送一个无参构造 |
| 一旦写了有参 | 送的那个就没了，想用必须自己补 |
| `this(...)` | 调本类其他构造，**必须在第一行** |
| `super(...)` | 调父类构造，**必须在第一行**，与 this 不能同时出现 |

## 示例 1：无参 + 全参 + 部分参

```java
public class Student {
    String name;
    int age;

    public Student() {                     // 无参
        this("无名", 0);                   // 调下面的全参构造
    }

    public Student(String name) {          // 只传名字
        this(name, 0);
    }

    public Student(String name, int age) { // 全参
        this.name = name;
        this.age = age;
    }

    public void print() {
        System.out.println(name + " " + age);
    }

    public static void main(String[] args) {
        new Student().print();               // 无名 0
        new Student("小明").print();         // 小明 0
        new Student("小红", 19).print();     // 小红 19
    }
}
```

## 示例 2：this 区分成员变量与参数

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;      // this.name 是成员，右边 name 是参数
        this.age = age;
    }

    public void setName(String name) {
        this.name = name;
    }

    public void print() {
        this.show();           // 调本类方法，this 可省略
    }

    public void show() {
        System.out.println(name + " " + age);
    }

    public static void main(String[] args) {
        Person p = new Person("小明", 19);
        p.setName("小红");
        p.print();
    }
}
```

**如果写成 `name = name;`**：两边都是参数，成员变量没被赋值，输出 null。

## 示例 3：this 返回自身，实现链式调用

```java
public class User {
    private String name;
    private int age;
    private String city;

    public User name(String n) { this.name = n; return this; }
    public User age(int a)    { this.age = a; return this; }
    public User city(String c){ this.city = c; return this; }

    @Override
    public String toString() {
        return name + "/" + age + "/" + city;
    }

    public static void main(String[] args) {
        User u = new User().name("小明").age(19).city("重庆");
        System.out.println(u);      // 小明/19/重庆
    }
}
```

## 示例 4：构造方法里做校验

```java
public class Account {
    private String owner;
    private double balance;

    public Account(String owner, double balance) {
        if (owner == null || owner.trim().isEmpty()) {
            throw new IllegalArgumentException("户名不能为空");
        }
        if (balance < 0) {
            throw new IllegalArgumentException("初始余额不能为负");
        }
        this.owner = owner;
        this.balance = balance;
    }

    public static void main(String[] args) {
        Account a = new Account("小明", 100);
        try {
            new Account("", -1);       // 抛异常
        } catch (IllegalArgumentException e) {
            System.out.println("创建失败：" + e.getMessage());
        }
    }
}
```

## 容易踩的坑

- 给构造方法写 `void` → 它变成普通方法，`new` 时不会执行。
- 写了有参构造后还用 `new X()` → 编译错误（无参构造没了）。
- `this(...)` 写在第二行 → 编译错误。
- `this()` 和 `super()` 同时出现 → 编译错误。
- 在 static 方法里用 `this` → 编译错误。

## 对应考点

- 填空：构造方法的特点（无返回值、名字同类型）
- 程序阅读：多个构造方法互相调用的执行顺序
- 编程题：给类加全参构造与校验
