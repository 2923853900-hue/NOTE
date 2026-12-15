# Java 父类与子类（继承）

> 面向对象核心知识点整理 · 面向初学者

## 目录

- [一、基本概念](#一基本概念)
- [二、继承的语法](#二继承的语法)
- [三、父类（Parent / Super Class）](#三父类parent--super-class)
- [四、子类（Child / Sub Class）](#四子类child--sub-class)
- [五、super 关键字](#五super-关键字)
- [六、方法的重写（Override）](#六方法的重写override)
- [七、父子类的构造方法](#七父子类的构造方法)
- [八、完整可运行示例](#八完整可运行示例)
- [九、常见易错点与高频考点](#九常见易错点与高频考点)

---

## 一、基本概念

**继承**是面向对象的三大特性之一（封装、继承、多态）。它允许一个类（子类）基于另一个类（父类）来构建，从而复用父类的成员，并在此基础上扩展新的功能。

- **父类**：也叫超类、基类，是被继承的类。
- **子类**：也叫派生类，是执行继承的类。
- 关键字：**`extends`**

> 一句话理解：子类 "is-a" 父类。例如 `Dog extends Animal`，狗是一种动物。

---

## 二、继承的语法

```java
// 父类
public class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public void eat() {
        System.out.println(name + " 正在吃东西");
    }
}

// 子类
public class Dog extends Animal {
    public Dog(String name) {
        super(name);          // 调用父类构造方法，必须写在第一行
    }
}
```

使用：

```java
Dog dog = new Dog("旺财");
dog.eat();                    // 继承自父类的方法
```

---

## 三、父类（Parent / Super Class）

### 定义

被其他类继承的类，用于抽取多个子类的**共性**（属性和行为）。

### 特点

1. 父类中 `public`、`protected` 修饰的成员可以被子类继承；`private` 成员**不能被子类直接访问**（但可通过父类提供的 public/protected 方法间接访问）。
2. 父类构造方法和私有成员**不被继承**，但可以调用。
3. 一个父类可以有**多个子类**。
4. Java 中只支持**单继承**：一个类只能有一个直接父类。
5. 所有类都直接或间接继承自 `java.lang.Object`。

### 示例

```java
public class Animal {
    protected String name;     // protected：子类可直接访问
    private int age;           // private：子类不能直接访问

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public void eat() {
        System.out.println(name + " 正在吃东西");
    }

    // 子类通过 public 方法间接访问 private 字段
    public int getAge() {
        return age;
    }
}
```

---

## 四、子类（Child / Sub Class）

### 定义

继承父类的类，自动获得父类可继承的成员，并可添加自己的特性。

### 特点

1. 子类继承父类的**非 private** 成员（字段与方法）。
2. 子类可以定义自己独有的属性和方法，实现功能扩展。
3. 子类**不能继承构造方法**，但必须调用父类构造（用 `super(...)`）。
4. 子类可以**重写（Override）**父类的方法，改变其行为。
5. 一个子类只能有一个直接父类（单继承），但可以多层继承（A → B → C）。

### 示例

```java
public class Dog extends Animal {

    private String breed;      // 子类独有属性

    public Dog(String name, int age, String breed) {
        super(name, age);      // 必须先调用父类构造
        this.breed = breed;
    }

    // 子类独有方法
    public void bark() {
        System.out.println(name + " 在汪汪叫");
    }

    // 重写父类方法
    @Override
    public void eat() {
        System.out.println(name + " 正在啃骨头");
    }
}
```

---

## 五、super 关键字

`super` 代表**父类对象引用**，用于在子类中访问父类的成员。

### 三种用法

| 用法 | 说明 | 位置要求 |
|---|---|---|
| `super(参数)` | 调用父类的构造方法 | 必须在子类构造方法的**第一行** |
| `super.成员变量` | 访问父类的成员变量（字段被遮蔽时） | 任意位置 |
| `super.方法名()` | 调用父类的方法（含被重写的方法） | 任意位置 |

### 示例

```java
public class Dog extends Animal {
    private String name;       // 与父类同名字段，发生遮蔽

    public Dog(String name) {
        super(name);           // 1. 调用父类构造
    }

    public void show() {
        System.out.println(super.name);   // 2. 访问父类字段
        super.eat();                      // 3. 调用父类方法
    }
}
```

> 对比 `this`：`this` 指当前对象本身，`super` 指父类对象。

---

## 六、方法的重写（Override）

### 定义

子类重新定义父类中已有的方法，方法名、参数列表、返回值类型必须与父类一致，用于改变或扩展父类方法的行为。

### 重写规则（两同两小一大）

- **两同**：方法名相同、参数列表相同。
- **两小**：
  - 子类方法返回值类型 ≤ 父类方法返回值类型（基本类型必须相同）；
  - 子类方法 throws 的异常 ≤ 父类方法抛出的异常。
- **一大**：子类方法的访问权限 ≥ 父类方法的访问权限（不能缩小）。

### 注意事项

1. 使用 `@Override` 注解：编译器会帮你检查是否正确重写，写错会报错，强烈建议加上。
2. `private` 方法不能被重写；`static` 方法不能被重写（属于类，不属于对象）。
3. `final` 方法不能被重写。
4. 构造方法不能被重写。
5. 重写是**实现运行时多态（动态绑定）**的前提。

### 示例

```java
class Animal {
    public void makeSound() {
        System.out.println("动物发出声音");
    }
}

class Cat extends Animal {
    @Override
    public void makeSound() {
        System.out.println("猫喵喵叫");
    }
}

// 多态调用
Animal a = new Cat();
a.makeSound();                 // 输出：猫喵喵叫（运行时绑定）
```

---

## 七、父子类的构造方法

### 核心规则

1. 子类构造方法**一定会调用**父类构造方法。
2. 子类构造第一行若没写 `super(...)`，编译器会**自动插入 `super()`**（调用父类无参构造）。
3. 如果父类**没有无参构造**（只定义了带参构造），子类必须**显式写 `super(参数)`**，否则编译报错。
4. `super(...)` 必须写在子类构造方法的**第一行**。
5. `super(...)` 和 `this(...)` 不能同时出现在同一个构造方法中（都要占第一行）。

### 调用顺序（对象创建时）

```
父类静态代码块 → 子类静态代码块
→ 父类实例代码块 → 父类构造方法
→ 子类实例代码块 → 子类构造方法
```

> 记忆口诀：**先父后子，静态优先**。

### 示例

```java
class Parent {
    public Parent() {
        System.out.println("父类无参构造");
    }
    public Parent(String msg) {
        System.out.println("父类带参构造：" + msg);
    }
}

class Child extends Parent {
    public Child() {
        super("来自子类");    // 不写默认 super()，父类若无无参构造则报错
        System.out.println("子类构造");
    }
}
```

---

## 八、完整可运行示例

```java
// ==================== 父类 ====================
class Animal {
    protected String name;
    private int age;

    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
        System.out.println("【父类构造】" + name);
    }

    public void eat() {
        System.out.println(name + " 正在吃东西");
    }

    public void sleep() {
        System.out.println(name + " 正在睡觉");
    }

    public int getAge() {
        return age;
    }
}

// ==================== 子类 ====================
class Dog extends Animal {
    private String breed;

    public Dog(String name, int age, String breed) {
        super(name, age);                  // 必须调用父类构造
        this.breed = breed;
        System.out.println("【子类构造】" + breed);
    }

    // 子类独有方法
    public void bark() {
        System.out.println(name + " 在汪汪叫，它是" + breed);
    }

    // 重写父类方法
    @Override
    public void eat() {
        System.out.println(name + " 正在啃骨头");
    }

    // 调用父类被重写的方法
    public void parentEat() {
        super.eat();
    }
}

// ==================== 测试 ====================
public class TestInherit {
    public static void main(String[] args) {
        Dog dog = new Dog("旺财", 3, "金毛");

        dog.eat();        // 重写后的方法：旺财 正在啃骨头
        dog.sleep();      // 继承自父类：旺财 正在睡觉
        dog.bark();       // 子类独有：旺财 在汪汪叫，它是金毛
        dog.parentEat();  // 通过 super 调用父类版本：旺财 正在吃东西

        // 多态：父类引用指向子类对象
        Animal a = new Dog("小黑", 2, "拉布拉多");
        a.eat();          // 运行时调用子类重写的方法
        // a.bark();      // 编译错误：父类引用看不到子类独有方法
    }
}
```

运行结果：

```
【父类构造】旺财
【子类构造】金毛
旺财 正在啃骨头
旺财 正在睡觉
旺财 在汪汪叫，它是金毛
旺财 正在吃东西
【父类构造】小黑
【子类构造】拉布拉多
小黑 正在啃骨头
```

---

## 九、常见易错点与高频考点

1. **父类没有无参构造时子类必须显式 `super(参数)`**
   编译器默认插入的 `super()` 会因为找不到父类无参构造而报错。这是最常见的编译错误之一。

2. **`super(...)` 必须在第一行**
   不在第一行，编译器直接报错。

3. **`super(...)` 与 `this(...)` 不能共存**
   两者都要求占第一行。

4. **private 成员不被继承**
   子类无法通过 `super.privateField` 访问，需用父类的 public/protected getter。

5. **构造方法不能被继承、不能被重写**
   子类只能调用父类构造，不能覆盖它。

6. **重写 != 重载**
   - 重写（Override）：父子之间，方法签名相同；
   - 重载（Overload）：同一个类中，方法名相同但参数列表不同。

7. **`@Override` 建议必加**
   写错方法签名时编译器会立即报错，避免"以为重写了其实没有"的隐患。

8. **static 方法不参与多态**
   `static` 方法属于类：`Animal a = new Dog(); a.staticMethod();` 调用的是 `Animal` 的版本。

9. **向上转型与向下转型**
   - 向上转型（父类引用指向子类对象）：自动、安全，但只能访问父类有的成员；
   - 向下转型（子类引用指向父类对象）：需强制转换，有风险，建议配合 `instanceof` 判断：
     ```java
     if (a instanceof Dog) {
         Dog d = (Dog) a;
         d.bark();
     }
     ```

10. **Java 只支持单继承**
    一个类只能有一个直接父类；多重继承通过接口（interface）实现。
