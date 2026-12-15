# Java 构造方法与实例方法

> 面向对象基础知识点整理 · 面向初学者

## 目录

- [一、构造方法（Constructor）](#一构造方法constructor)
- [二、实例方法（Instance Method）](#二实例方法instance-method)
- [三、核心区别对比](#三核心区别对比)
- [四、完整可运行示例](#四完整可运行示例)
- [五、常见易错点与高频考点](#五常见易错点与高频考点)

---

## 一、构造方法（Constructor）

### 定义

构造方法是一种特殊的方法，在**创建对象时**被自动调用，用于初始化对象的成员变量。

### 语法

```java
public class Student {
    private String name;
    private int age;

    // 构造方法：没有返回值类型，名称必须与类名相同
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }
}
```

创建对象时调用：

```java
Student s = new Student("张三", 20);  // 这里调用构造方法
```

### 特点

1. **名称必须与类名完全相同**，且不能写返回类型，连 `void` 也不能写。
2. 通过 `new` 调用，在对象创建时**自动执行一次**，用来初始化成员变量。
3. **可以重载**：可以有多个参数列表不同的构造方法。
4. **不能被继承**，子类通过 `super(...)` 调用父类的构造方法。
5. 如果类中没有写任何构造方法，编译器会**自动提供一个无参默认构造方法**；一旦自己写了带参构造方法，默认构造方法就不再自动生成，需要时得手动补上。

```java
public Student() { }  // 需要无参构造时手动补上
```

### 构造方法的重载

```java
public class Student {
    private String name;
    private int age;

    // 无参构造
    public Student() {
        this("未知", 0);   // 用 this(...) 复用带参构造，必须写在第一行
    }

    // 带参构造
    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // 只有一个参数的构造
    public Student(String name) {
        this(name, 18);
    }
}
```

> 补充：`this(...)` 用于在一个构造方法中调用另一个构造方法，**必须放在方法体的第一行**。

---

## 二、实例方法（Instance Method）

### 定义

实例方法是描述**对象行为**的方法，属于对象，必须通过对象来调用。

### 语法

```java
public class Student {
    private String name;
    private int age;

    public Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // 实例方法：必须有返回值类型（可以是 void）
    public void introduce() {
        System.out.println("我是" + name + "，今年" + age + "岁");
    }

    public int getAge() {
        return age;
    }
}
```

调用时必须通过对象：

```java
Student s = new Student("张三", 20);
s.introduce();          // 调用实例方法
int age = s.getAge();
```

### 特点

1. **必须有返回值类型**，可以是 `void`、基本类型或引用类型。
2. 通过 `对象名.方法名(...)` 调用，可以调用**任意多次**。
3. 可以**重载**，也可以被**继承和重写**，这是多态的基础。
4. 通常访问的是该对象自己的实例变量，并且可以用 `this` 指代当前对象。

---

## 三、核心区别对比

| 对比项 | 构造方法 | 实例方法 |
|---|---|---|
| 返回值 | **没有**，连 `void` 都不能写 | **必须有**，`void` 也要写 |
| 名称 | 必须和类名完全相同 | 自定义，符合标识符规范即可 |
| 调用方式 | `new` 时自动调用，只执行一次 | `对象.方法()` 调用，可多次执行 |
| 主要作用 | 初始化对象状态 | 描述对象的行为 |
| 重载 | 可以 | 可以 |
| 继承与重写 | 不能被继承，用 `super(...)` 调用父类构造 | 可被继承、重写（多态的基础） |
| 默认情况 | 不写则编译器提供无参默认构造 | 不存在"默认方法" |

---

## 四、完整可运行示例

```java
public class Student {
    private String name;
    private int age;

    // ===== 构造方法 =====
    public Student() {                    // 无参构造（手动补上）
        this("未知", 0);                  // 复用带参构造
    }

    public Student(String name, int age) {// 带参构造
        this.name = name;
        this.age = age;
        System.out.println("【构造方法执行】对象被创建：" + name);
    }

    // ===== 实例方法 =====
    public void introduce() {
        System.out.println("我是" + name + "，今年" + age + "岁");
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public static void main(String[] args) {
        // new 时自动调用构造方法，只执行一次
        Student s1 = new Student("张三", 20);

        // 实例方法通过对象调用，可以多次执行
        s1.introduce();                   // 我是张三，今年20岁
        s1.setAge(21);
        s1.introduce();                   // 我是张三，今年21岁

        // 无参构造也走一遍
        Student s2 = new Student();
        s2.introduce();                   // 我是未知，今年0岁
    }
}
```

运行结果：

```
【构造方法执行】对象被创建：张三
我是张三，今年20岁
我是张三，今年21岁
【构造方法执行】对象被创建：未知
我是未知，今年0岁
```

---

## 五、常见易错点与高频考点

1. **写了带参构造后无参构造消失**
   一旦自定义了带参构造，编译器不再自动提供无参构造；若仍需 `new Student()`，必须手动补上无参构造。

2. **构造方法不能写 `void`**
   `public void Student() { }` 不是构造方法，而是一个普通实例方法（只是名字恰好和类名相同），会导致对象初始化失效。

3. **构造方法是"创建时执行一次"，实例方法是"调用时执行多次"**
   这是两者最本质的区别，面试常考。

4. **`this(...)` 与 `super(...)` 都必须在第一行**
   - `this(...)`：调用本类其他构造方法；
   - `super(...)`：调用父类构造方法；
   - 二者不能同时出现在一个构造方法中。

5. **构造方法不能被继承、不能被重写**
   子类只能用 `super(...)` 调用父类构造；如果父类没有无参构造，子类构造必须显式调用 `super(参数)`，否则编译报错。

6. **实例方法可以被继承与重写**
   这是 Java 多态（运行时绑定）的基础，构造方法则不具备这一特性。

7. **构造方法中也可以调用实例方法，但需谨慎**
   在构造阶段调用可被重写的方法，可能导致子类重写方法在子类字段初始化前执行，引发隐蔽 bug（面试进阶考点）。
