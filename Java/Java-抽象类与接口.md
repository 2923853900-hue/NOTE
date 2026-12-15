# Java 抽象类与接口

> 面向对象核心知识点整理 · 面向初学者

## 目录

- [一、抽象类（Abstract Class）](#一抽象类abstract-class)
- [二、接口（Interface）](#二接口interface)
- [三、抽象类 vs 接口（核心对比）](#三抽象类-vs-接口核心对比)
- [四、该怎么选](#四该怎么选)
- [五、完整可运行示例](#五完整可运行示例)
- [六、常见易错点与高频考点](#六常见易错点与高频考点)

---

## 一、抽象类（Abstract Class）

### 定义

用 `abstract` 修饰的类叫**抽象类**。它介于普通类和接口之间：既能包含具体方法（有实现），也能包含抽象方法（无实现），**不能被直接实例化**，主要用于被子类继承。

```java
public abstract class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    // 抽象方法：没有方法体，交给子类实现
    public abstract void makeSound();

    // 具体方法：有实现，子类可直接复用
    public void eat() {
        System.out.println(name + " 正在吃东西");
    }
}
```

### 特点

1. **不能实例化**：`new Animal()` 会编译报错，只能实例化其非抽象子类。
2. 用 `abstract` 修饰的方法叫**抽象方法**，只有声明、没有方法体（`public abstract void makeSound();`）。
3. **有抽象方法就一定得是抽象类**；但抽象类里**不一定**有抽象方法（可以全是具体方法，只是不允许 new）。
4. 子类继承抽象类后，**必须重写所有抽象方法**，否则子类也必须声明为 `abstract`。
5. 抽象类中可以有：成员变量（普通字段）、构造方法、具体方法、抽象方法、静态成员。
6. `abstract` 不能和 `final`、`private`、`static` 一起修饰方法（冲突）。
7. 抽象类的构造方法用于子类通过 `super(...)` 调用，完成公共部分初始化。

> 抽象类的意义：抽取子类的**共性**（共同属性 + 共同方法），同时把**不确定的行为**延迟到子类实现。

---

## 二、接口（Interface）

### 定义

接口用 `interface` 定义，是一组**方法规范（契约）**，规定"能做什么"，由类通过 `implements` 来实现具体行为。

```java
public interface Flyable {
    void fly();                 // 默认 public abstract
}

class Bird implements Flyable {
    @Override
    public void fly() {
        System.out.println("鸟在飞");
    }
}
```

### 特点

1. 接口中的方法默认是 `public abstract`（可省略不写）。
2. 接口中的变量默认是 `public static final`（常量），必须初始化。
3. **一个类可以实现多个接口**：`class C implements A, B`，弥补单继承限制。
4. 接口**不能有构造方法**，不能被实例化。
5. 实现类必须实现接口中**所有**抽象方法，否则需声明为抽象类。
6. 接口之间可以多继承：`interface C extends A, B`。

### 各版本演进（Java 8 / 9 起）

| 版本 | 新增能力 | 说明 |
|---|---|---|
| Java 7 及以前 | 抽象方法 + 常量 | 只能声明，不能有实现 |
| Java 8 | `default` 默认方法、`static` 静态方法 | 接口方法可以有方法体，不强制实现类重写 |
| Java 9 | 私有方法 `private` | 供接口内部 default 方法复用，对外不可见 |

```java
public interface Flyable {
    void fly();                              // 抽象方法

    default void takeOff() {                 // Java 8 默认方法
        System.out.println("起飞");
    }

    static void info() {                     // Java 8 静态方法
        System.out.println("飞行接口");
    }
}
```

> `default` 方法的意义：在不破坏已有实现类的前提下，给接口新增方法（向后兼容）。

---

## 三、抽象类 vs 接口（核心对比）

| 对比项 | 抽象类 | 接口 |
|---|---|---|
| 关键字 | `abstract class` | `interface` |
| 实现方式 | 子类 `extends` | 实现类 `implements` |
| 数量限制 | 单继承（只能 extends 一个） | 多实现（可 implements 多个） |
| 方法 | 可含抽象方法和具体方法 | 默认抽象方法；Java 8+ 可有 default/static |
| 成员变量 | 普通成员变量 | 默认 `public static final` 常量 |
| 构造方法 | 有 | 无 |
| 访问修饰符 | 方法可 public/protected 等 | 方法默认 public |
| 设计语义 | **is-a**（是什么，强调归属） | **can-do**（能做什么，强调能力/契约） |
| 耦合度 | 较高 | 较低 |
| 使用场景 | 抽取共性、代码复用 | 定义规范、解耦、多能力组合 |

---

## 四、该怎么选

- **强调"是一种"（is-a）且需要复用公共代码** → 用抽象类。
  例如 `Dog extends Animal`，狗是一种动物，共享 `eat()` 的实现。
- **强调"能做某事"（can-do）或需要多能力组合** → 用接口。
  例如 `Bird implements Flyable, Serializable`，鸟能飞、能序列化。
- **既要共性又要有规范** → 组合使用：抽象类实现接口。

```java
// 典型设计：抽象类 implements 接口
public abstract class Bird implements Flyable {
    protected String name;

    public Bird(String name) {
        this.name = name;
    }

    // fly() 留抽象方法，交给具体鸟类实现
    @Override
    public abstract void fly();
}
```

> 经验法则：**能用接口就别用抽象类**——接口耦合更低、更灵活；只有确实需要共享状态/公共实现时才用抽象类。

---

## 五、完整可运行示例

```java
// ==================== 接口 ====================
interface Flyable {
    void fly();
}

interface Swimmable {
    void swim();
}

// ==================== 抽象类 ====================
abstract class Animal {
    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    public abstract void makeSound();        // 抽象方法

    public void eat() {                      // 具体方法，复用
        System.out.println(name + " 正在吃东西");
    }
}

// ==================== 具体类：继承抽象类 + 实现多个接口 ====================
class Duck extends Animal implements Flyable, Swimmable {

    public Duck(String name) {
        super(name);
    }

    @Override
    public void makeSound() {
        System.out.println(name + " 嘎嘎叫");
    }

    @Override
    public void fly() {
        System.out.println(name + " 在飞");
    }

    @Override
    public void swim() {
        System.out.println(name + " 在游泳");
    }
}

// ==================== 测试 ====================
public class TestAbstractInterface {
    public static void main(String[] args) {
        Duck duck = new Duck("唐老鸭");

        duck.eat();         // 继承来的具体方法
        duck.makeSound();   // 重写的抽象方法
        duck.fly();         // 接口方法
        duck.swim();        // 接口方法

        // 多态：接口引用指向实现类
        Flyable f = new Duck("飞鸭");
        f.fly();

        Animal a = new Duck("动物鸭");
        a.makeSound();
        // a.fly();         // 编译错误：Animal 引用看不到 Flyable 的方法
    }
}
```

运行结果：

```
唐老鸭 正在吃东西
唐老鸭 嘎嘎叫
唐老鸭 在飞
唐老鸭 在游泳
飞鸭 在飞
动物鸭 嘎嘎叫
```

---

## 六、常见易错点与高频考点

1. **抽象类不能被实例化**
   `new Animal()` 编译报错；但抽象类可以有构造方法，供子类 `super(...)` 调用。

2. **有抽象方法必须是抽象类，但抽象类可以没有抽象方法**
   没有抽象方法的抽象类同样不能实例化，只是"防止直接 new"的设计手段。

3. **子类必须重写所有抽象方法**
   漏掉任何一个，子类必须也声明为 `abstract`，否则编译报错。

4. **接口变量默认是常量**
   `public static final`，必须初始化，不能再被赋值。

5. **接口的 default 方法冲突**
   一个类实现多个接口，若两个接口有同名 default 方法，实现类必须重写该方法解决冲突。

6. **类与接口的关系数量**
   类：**单继承、多实现**（`extends` 一个，`implements` 多个）。
   接口：**多继承**（`interface C extends A, B`）。

7. **abstract 的修饰限制**
   `abstract` 不能与 `final`、`private`、`static` 同时修饰方法（语义冲突：都阻止重写）。

8. **接口不能有构造方法、不能被实例化**
   接口没有实例字段（只有常量），没有构造逻辑。

9. **接口 vs 抽象类的设计取向**
   接口定义**能力/规范**（can-do），耦合低、可多实现；抽象类定义**本质/归属**（is-a），可复用公共状态与实现。优先用接口，需要共享代码时再考虑抽象类。

10. **Java 8 后接口也能有方法体**
    `default` / `static` 方法可以写实现，目的是向后兼容，不改变"接口主要定义规范"的定位。
