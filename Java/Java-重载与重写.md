# Java 重载与重写（Overload vs Override）

> 面向对象核心知识点整理 · 面向初学者

## 目录

- [一、基本概念](#一基本概念)
- [二、重载（Overload）](#二重载overload)
- [三、重写（Override）](#三重写override)
- [四、核心区别对比](#四核心区别对比)
- [五、重载的匹配规则](#五重载的匹配规则)
- [六、重写的规则约束](#六重写的规则约束)
- [七、完整可运行示例](#七完整可运行示例)
- [八、常见易错点与高频考点](#八常见易错点与高频考点)

---

## 一、基本概念

**重载**和**重写**都是 Java 多态性的体现，但层次和含义完全不同：

- **重载（Overload）**：**同一个类**中，方法名相同、参数列表不同——编译期多态（静态绑定）。
- **重写（Override）**：**父子类**之间，子类重新定义父类的方法——运行期多态（动态绑定）。

> 一句话区分：**重载是"同名不同参"，重写是"子类改父类"**。

---

## 二、重载（Overload）

### 定义

在同一个类中，允许多个方法**方法名相同但参数列表不同**（参数个数、类型或顺序不同），编译器根据调用时传入的参数决定调用哪个方法。

### 示例

```java
class Calculator {
    // 两个 int
    public int add(int a, int b) {
        return a + b;
    }

    // 三个 int（参数个数不同）
    public int add(int a, int b, int c) {
        return a + b + c;
    }

    // 两个 double（参数类型不同）
    public double add(double a, double b) {
        return a + b;
    }

    // int + double（参数顺序/类型组合不同）
    public double add(int a, double b) {
        return a + b;
    }
}
```

调用：

```java
Calculator c = new Calculator();
c.add(1, 2);           // 调用 add(int, int)
c.add(1, 2, 3);        // 调用 add(int, int, int)
c.add(1.0, 2.0);       // 调用 add(double, double)
c.add(1, 2.0);         // 调用 add(int, double)
```

### 特点

1. 发生在**同一个类**中（也可以发生在子类继承来的方法上）。
2. **方法名必须相同**，**参数列表必须不同**（个数、类型、顺序至少一个不同）。
3. 与返回值类型、访问修饰符**无关**——不能仅靠返回值不同来重载。
4. 是**编译期（静态）多态**：编译时就根据参数确定了调用哪个方法。
5. 构造方法也可以重载（前面知识点里的无参/带参构造）。

### 构成重载的条件

| 项 | 是否可区分重载 |
|---|---|
| 参数个数不同 | ✅ 可以 |
| 参数类型不同 | ✅ 可以 |
| 参数顺序不同（类型不同时） | ✅ 可以 |
| 仅返回值不同 | ❌ 不可以 |
| 仅访问修饰符不同 | ❌ 不可以 |
| 仅参数名不同 | ❌ 不可以 |

```java
// 以下两个方法不构成重载，编译报错：
// int add(int a, int b) { ... }
// double add(int a, int b) { ... }   // 仅返回值不同 → 冲突
```

---

## 三、重写（Override）

### 定义

子类重新定义父类中**方法名、参数列表、返回值类型相同**的方法，用来改变或扩展父类方法的行为。也称"覆盖"。

### 示例

```java
class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public void makeSound() {
        System.out.println(name + " 发出声音");
    }
}

class Dog extends Animal {
    public Dog(String name) {
        super(name);
    }

    @Override
    public void makeSound() {
        System.out.println(name + " 汪汪叫");
    }
}
```

多态调用：

```java
Animal a = new Dog("旺财");   // 父类引用指向子类对象（向上转型）
a.makeSound();                 // 输出：旺财 汪汪叫（运行时调用子类重写的方法）
```

### 特点

1. 发生在**父子类**之间（或实现类与接口之间）。
2. **方法名、参数列表必须相同**。
3. 是**运行期（动态）多态**：编译时看引用类型，运行时看实际对象类型。
4. 建议加 `@Override` 注解，编译器会帮忙校验是否正确重写。
5. 是面向对象多态特性的核心体现。

---

## 四、核心区别对比

| 对比项 | 重载（Overload） | 重写（Override） |
|---|---|---|
| 英文 | Overload | Override |
| 发生范围 | 同一个类 | 父子类之间 |
| 方法名 | 相同 | 相同 |
| 参数列表 | **必须不同** | **必须相同** |
| 返回值类型 | 可相同可不同（不能仅靠返回值区分） | 相同或是父类返回值的子类型 |
| 访问修饰符 | 无要求 | 子类不能比父类更严格 |
| 抛出异常 | 无要求 | 子类不能比父类更宽泛 |
| 多态类型 | 编译期多态（静态绑定） | 运行期多态（动态绑定） |
| 调用确定时机 | 编译时就确定 | 运行时根据实际对象确定 |
| static 方法 | 可以重载 static 方法 | static 方法不能被重写 |
| private/final 方法 | 可以重载 | 不能被重写 |
| 构造方法 | 可以重载 | 不能重写（构造不继承） |

---

## 五、重载的匹配规则

当存在多个重载方法时，编译器按以下优先级选择最匹配的一个：

```
精确匹配 > 自动类型转换（小→大） > 装箱/拆箱 > 可变参数
```

### 示例

```java
void test(int x) { ... }        // ①
void test(long x) { ... }       // ②
void test(Integer x) { ... }    // ③
void test(int... x) { ... }     // ④

test(10);   // 优先调用 ①（精确匹配）
```

### 注意事项

1. **避免"模棱两可"的重载**：若两个重载都能匹配且没有更优选择，编译报错。

```java
void f(int a, long b) { }
void f(long a, int b) { }
f(1, 1);   // 编译错误：两个方法同样匹配，无法确定调用哪个
```

2. **可变参数要放最后**：`void f(int a, String... args)` 合法，`void f(String... args, int a)` 不合法。
3. 重载方法过多会降低可读性，命名清晰比重载更重要。

---

## 六、重写的规则约束

### 两同两小一大

- **两同**：
  - 方法名相同；
  - 参数列表相同。
- **两小**：
  - 子类返回值类型 ≤ 父类返回值类型（基本类型必须相同；引用类型可返回子类类型，即协变返回）；
  - 子类方法抛出的异常 ≤ 父类方法抛出的异常（不能更宽泛）。
- **一大**：
  - 子类方法的访问权限 ≥ 父类方法的访问权限（不能缩小）。

### 访问权限示例

```java
class Parent {
    protected void show() { }
}

class Child extends Parent {
    // public void show() { }     // ✅ 扩大权限，合法
    // void show() { }            // ❌ 缩小权限（protected→默认），编译报错
    // private void show() { }    // ❌ 缩小权限，编译报错
}
```

### 哪些方法不能被重写

| 方法类型 | 原因 |
|---|---|
| `private` 方法 | 对子类不可见，不算重写（子类写同名方法是新方法） |
| `static` 方法 | 属于类，不属于对象；子类同名 static 方法是"隐藏"不是重写 |
| `final` 方法 | `final` 禁止被重写 |
| 构造方法 | 构造方法不被继承，无法重写 |

### `@Override` 注解

```java
class Dog extends Animal {
    @Override                    // 编译器校验：若不是正确重写就报错
    public void makeSound() {
        System.out.println("汪");
    }
}
```

> 强烈建议所有重写方法都加 `@Override`：写错方法名/参数时编译器立刻报错，避免"以为重写了其实没有"。

---

## 七、完整可运行示例

```java
// ==================== 父类 ====================
class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    // 父类方法，将被重写
    public void makeSound() {
        System.out.println(name + " 发出声音");
    }

    // 父类独有方法
    public void sleep() {
        System.out.println(name + " 正在睡觉");
    }
}

// ==================== 子类：重写 ====================
class Dog extends Animal {
    public Dog(String name) {
        super(name);
    }

    @Override
    public void makeSound() {
        System.out.println(name + " 汪汪叫");
    }

    // 子类独有方法
    public void fetch() {
        System.out.println(name + " 在接飞盘");
    }
}

// ==================== 重载演示类 ====================
class Printer {
    // 重载：参数类型不同
    public void print(int x) {
        System.out.println("整数：" + x);
    }

    public void print(String s) {
        System.out.println("字符串：" + s);
    }

    public void print(int a, int b) {
        System.out.println("两个整数：" + a + ", " + b);
    }
}

// ==================== 测试 ====================
public class TestOverloadOverride {
    public static void main(String[] args) {
        // ----- 重载 -----
        Printer p = new Printer();
        p.print(10);             // 整数：10
        p.print("你好");         // 字符串：你好
        p.print(1, 2);           // 两个整数：1, 2

        System.out.println("----");

        // ----- 重写 + 多态 -----
        Dog dog = new Dog("旺财");
        dog.makeSound();         // 旺财 汪汪叫（子类重写）
        dog.sleep();             // 旺财 正在睡觉（继承父类）
        dog.fetch();             // 旺财 在接飞盘（子类独有）

        // 父类引用指向子类对象
        Animal a = new Dog("小黑");
        a.makeSound();           // 小黑 汪汪叫（运行时调用子类重写方法）
        // a.fetch();            // 编译错误：Animal 引用看不到子类独有方法
    }
}
```

运行结果：

```
整数：10
字符串：你好
两个整数：1, 2
----
旺财 汪汪叫
旺财 正在睡觉
旺财 在接飞盘
小黑 汪汪叫
```

---

## 八、常见易错点与高频考点

1. **重载看参数，不看返回值**
   仅返回值不同不能构成重载，编译会报"方法已定义"错误。

2. **重写必须参数列表完全相同**
   参数不同就变成了子类里的**新方法**（重载），而不是重写。加 `@Override` 能立刻发现这种错误。

3. **重载 vs 重写的多态类型**
   重载是**编译期（静态）多态**，重写是**运行期（动态）多态**。这是面试高频问法。

4. **`@Override` 建议必加**
   否则方法名拼错、参数写错时，编译器不报错，但实际没重写，多态调用会走父类版本，产生隐蔽 bug。

5. **子类重写不能缩小访问权限**
   `protected` 父类方法，子类重写时不能改成默认或 `private`；可以扩大为 `public`。

6. **抛出的异常不能更宽泛**
   子类重写方法抛出的 checked 异常必须是父类异常的子类或不抛，不能抛出父类没有的新异常。

7. **private / static / final 方法不能被重写**
   子类中写同名方法分别是"新方法""隐藏""编译报错"，都不是重写。

8. **构造方法只能重载，不能重写**
   构造方法是对象创建时调用的，不被继承，自然无法重写。前面知识点里的无参/带参构造就是重载。

9. **静态方法"隐藏"陷阱**
   ```java
   class Parent { static void f() { System.out.println("parent"); } }
   class Child extends Parent { static void f() { System.out.println("child"); } }
   Parent p = new Child();
   p.f();   // 输出 parent！静态方法看引用类型，不参与多态
   ```

10. **协变返回类型**
    重写时子类返回值可以是父类返回类型的子类（如父类返回 `Animal`，子类返回 `Dog`），这是 Java 5+ 支持的。

11. **重载方法的歧义匹配**
    当多个重载都能匹配实参且无更优选择时编译报错（如 `f(int,long)` 与 `f(long,int)` 同时匹配 `f(1,1)`），设计时应避免。
