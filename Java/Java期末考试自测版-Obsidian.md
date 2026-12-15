# Java 期末考试自测版（两次试卷混合 · 86 题）

> 📝 本卷由「阶段性测试试卷-1D」与「阶段性测试试卷-2Q」共 **86 道题**随机打乱合并而成。

> 🙈 每道题的**答案与解析已折叠隐藏在题目下方**（Obsidian 原生 callout）：先独立作答，答完点击「👁 查看答案与解析」展开核对。
>
> 💡 若在其他 Markdown 阅读器（Typora/VS Code/GitHub）打开，请使用 `Java期末考试自测版.md`（details 版）。

> 🏷 每题标注来源（试卷编号 + 原题号），⚠️ 表示该题在原卷中曾做错或失分较多，是重点复习对象。


---

### 第 1 题 · 填空题 · 来源 试卷1D-26题

子类继承父类使用关键字 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：extends**
>
> 📖 **知识点解析：** 考查继承关键字。`class 子类 extends 父类`，Java 类只支持单继承（一个直接父类）。对比实现接口用 `implements`（第 27 题）。


---

### 第 2 题 · 填空题 · 来源 试卷2Q-24题

引用类型变量在内存中存储的是对象的 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：内存地址（引用地址）**
>
> 📖 **知识点解析：** 考查**基本类型 vs 引用类型**。基本类型变量直接存值（栈中）；引用类型变量存的是对象在堆内存中的地址（引用）。赋 null 即清空地址（呼应第 5 题）。


---

### 第 3 题 · 判断题 · 来源 试卷1D-33题

一个 Java 类可以有多个构造方法。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** 构造方法可重载：可定义多个参数列表不同的构造方法。见第 11 题。


---

### 第 4 题 · 单选题 · 来源 试卷1D-11题

关于构造方法，下列说法正确的是（　）


- A. 构造方法必须有返回值类型
- B. 构造方法名可以与类名不同
- C. 构造方法名必须与类名相同，且没有返回值类型
- D. 一个类只能有一个构造方法

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查构造方法（Constructor）特点：① 方法名必须与类名相同；② 没有返回值类型（连 void 都不能写）；③ new 对象时自动调用；④ 可重载，一个类可有多个构造方法。故 C 正确。


---

### 第 5 题 · 填空题 · 来源 试卷2Q-21题

在继承关系中，子类构造方法的第一条语句默认调用父类的 ______ 构造方法。

> [!question]- 👁 点击查看答案与解析
> **答案：无参（没有参数的）**
>
> 📖 **知识点解析：** 考查**构造方法的隐含调用**。子类构造方法第一行默认隐含 `super()`，调用父类无参构造；若父类无无参构造，则必须显式用 `super(参数列表)` 调用。呼应第 3 题。


---

### 第 6 题 · 单选题 · 来源 试卷2Q-18题

关于多态中的向上转型和向下转型，下列说法正确的是（　）


- A. 向上转型总是安全的，不需要强制类型转换
- B. 向下转型总是安全的，不需要强制类型转换
- C. 向下转型前不需要使用instanceof关键字进行检查
- D. 向上转型后，子类特有的方法可以直接调用

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**向上/向下转型**：向上转型（父类引用指向子类对象）是自动的、安全的，但会丢失子类特有方法（D 错）；向下转型需要强制类型转换，且不安全，转型前应使用 `instanceof` 检查类型（B、C 错）。故 A 正确。


---

### 第 7 题 · 单选题 · 来源 试卷2Q-11题

以下代码的输出结果是（　）

```java
class Base {
    public void show() { System.out.println("Base"); }
}
class Derived extends Base {
    @Override
    public void show() { System.out.println("Derived"); }
}
public class Test {
    public static void main(String[] args) {
        Base obj = new Derived();
        obj.show();
    }
}
```


- A. Base
- B. 编译错误
- C. Derived
- D. 运行时异常

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查**多态（动态绑定）**。`Base obj = new Derived();` 是向上转型，编译时按 Base 类型检查（有 show 方法，编译通过）；运行时调用的是子类重写的 show()，输出 Derived。这就是运行时多态——"编译看左（父类），运行看右（子类）"。


---

### 第 8 题 · 判断题 · 来源 试卷2Q-37题

如果try块中发生了异常并且执行了return语句，那么finally块中的代码将不会被执行。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** **finally 通常总会被执行**，即使 try 中有 return（先执行 finally 再返回），兼容第 17、27 题。


---

### 第 9 题 · 单选题 · 来源 试卷2Q-5题

在Java中，关于基本数据类型和引用数据类型的描述，错误的是（　）


- A. 数组属于引用数据类型
- B. 基本数据类型变量存储的是具体的值，引用类型变量存储的是对象的内存地址
- C. 将引用类型变量赋值为null后，该变量仍然指向原来的对象
- D. 基本数据类型在栈内存中分配，引用类型的对象在堆内存中分配

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查**基本类型 vs 引用类型**。引用类型变量赋值为 `null` 后，就不再指向任何对象——原对象若无其他引用，将成为"垃圾"等待 GC 回收，故 C 错误。A（数组是引用类型）、B（值 vs 地址）、D（栈 vs 堆）均为正确描述。


---

### 第 10 题 · 判断题 · 来源 试卷2Q-35题

组合关系是聚合关系的一种特例，它强调整体与部分具有相同的生命周期，部分不能脱离整体单独存在。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** **组合是强聚合**：生命周期一致、部分不能独立存在，兼容第 8 题。


---

### 第 11 题 · 判断题 · 来源 试卷2Q-38题

构造方法可以被子类继承，也可以被子类重写。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** **构造方法既不能被继承，也不能被重写**；子类只能通过 `super()` 调用父类构造方法。


---

### 第 12 题 · 单选题 · 来源 试卷1D-1题

关于多态，下列说法正确的是（　）


- A. 父类引用不能指向子类对象
- B. 父类引用指向子类对象时，调用重写方法体现多态
- C. 多态要求方法名不同
- D. 静态方法可以实现运行时多态

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查多态（Polymorphism）。多态成立的三个必要条件：① 有继承（或实现）关系；② 子类重写父类方法；③ 父类引用指向子类对象（向上转型，如 `Animal a = new Dog();`）。此时调用被重写的方法，运行时会动态绑定到子类的实现，这就是运行时多态（动态绑定）。
> - A 错：父类引用可以指向子类对象；
> - C 错：多态（重写）要求方法名、参数列表相同；
> - D 错：静态方法是编译期绑定，不参与运行时多态。


---

### 第 13 题 · 填空题 · 来源 试卷2Q-22题

在类的实例方法中，用于表示当前对象自身引用的关键字是 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：this**
>
> 📖 **知识点解析：** 考查 **this 关键字**。`this` 代表当前对象实例，只能在实例方法、构造方法、实例代码块中使用；静态方法中不能使用 this（因为可能不存在对象）。呼应第 6 题。


---

### 第 14 题 · 单选题 · 来源 试卷1D-7题

子类构造方法中调用父类构造方法应使用（　）


- A. this()
- B. super()
- C. parent()
- D. base()

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查 super 关键字。子类构造方法第一行默认隐含 `super()` 调用父类无参构造；显式调用父类带参构造用 `super(参数列表)`。`this()` 用于调用本类的其他构造方法。Java 中没有 parent、base 关键字。


---

### 第 15 题 · 单选题 · 来源 试卷2Q-12题

关于类的构造方法，下列说法正确的是（　）


- A. 构造方法不能被重载
- B. 构造方法的名字必须与类名完全相同
- C. 一个类只能定义一个构造方法
- D. 构造方法必须有返回类型，通常为void

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查**构造方法特点**：① 方法名必须与类名完全相同；② 没有返回值类型（连 void 都不能写）；③ 可以重载，一个类可有多个构造方法。故 B 正确，A、C、D 均错。


---

### 第 16 题 · 单选题 · 来源 试卷2Q-8题

在UML类图中，表示"整体与部分"且部分不能脱离整体独立存在(生命周期一致)的关系是（　）


- A. 组合(Composition)
- B. 聚合(Aggregation)
- C. 依赖(Dependency)
- D. 关联(Association)

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**类间关系（聚合 vs 组合）**。组合（Composition）：强拥有，部分与整体同生共死，不能脱离整体独立存在（如人与心脏）；**聚合（Aggregation）：弱拥有，部分可独立存在**（如班级与学生）；依赖="用到"（最弱）；关联="长期持有"。题干"不能脱离整体、生命周期一致"→ 组合，选 A。


---

### 第 17 题 · 判断题 · 来源 试卷1D-40题

方法重写时，子类方法的访问权限不能比父类方法更严格。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** 重写权限规则：子类访问权限必须 ≥ 父类（"一大"）。见第 20 题。


---

### 第 18 题 · 判断题 · 来源 试卷2Q-39题

抽象类中必须至少包含一个抽象方法，否则不能作为抽象类。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** **抽象类可以没有抽象方法**，本质特征是"不能被实例化"，兼容第 2、23 题。


---

### 第 19 题 · 单选题 · 来源 试卷2Q-9题

抽象类和接口的主要区别，描述错误的是（　）


- A. 抽象类和接口都不能包含非抽象方法
- B. 抽象类可以有构造方法，接口不能有构造方法
- C. 抽象类中的成员变量可以是各种类型，接口中的变量只能是常量
- D. 一个类只能继承一个抽象类，但可以实现多个接口

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**抽象类 vs 接口**。JDK 8 起，接口可以包含 `default` 方法（有方法体的非抽象方法）和 static 方法，所以"接口不能包含非抽象方法"是错误说法（A 错，符合题意）。B（接口无构造方法）、C（接口变量默认 public static final 常量）、D（类单继承多实现）均正确。


---

### 第 20 题 · 单选题 · 来源 试卷2Q-7题

下列异常类中，属于运行时异常(非受检异常)的是（　）


- A. NullPointerException
- B. ClassNotFoundException
- C. IOException
- D. SQLException

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**异常分类**。运行时异常（RuntimeException 及其子类）编译期不强制处理，如 `NullPointerException`、`ArrayIndexOutOfBoundsException`、`ClassCastException`、`IllegalArgumentException`。而 `ClassNotFoundException`、`IOException`、`SQLException` 都是**受检异常（Checked Exception）**，必须 try-catch 或 throws。故选 A。


---

### 第 21 题 · 简答题 · 来源 试卷1D-41题 ⚠️

（6 分）输出 1~100 中能被 3 整除但不能被 5 整除的整数，并求其和

考查方向：① `for` 循环遍历区间；② 取模运算符 `%` 判断整除；③ 逻辑与 `&&` 组合多条件；④ 累加求和；⑤ 输出语句。

条件拆解：`能被3整除` → `i % 3 == 0`；`不能被5整除` → `i % 5 != 0`；两者用 `&&` 连接。

> [!question]- 👁 点击查看答案与解析
> **参考答案：**
>
> ```java
> public class DivisibleDemo {
>     public static void main(String[] args) {
>         int sum = 0;
>         for (int i = 1; i <= 100; i++) {
>             if (i % 3 == 0 && i % 5 != 0) {
>                 System.out.print(i + " ");
>                 sum += i;
>             }
>         }
>         System.out.println();
>         System.out.println("满足条件的整数之和为：" + sum);
>     }
> }
> ```


---

### 第 22 题 · 单选题 · 来源 试卷1D-2题

关于 static 成员，下列说法正确的是（　）


- A. 静态方法中可以直接访问本类的非静态成员变量
- B. 静态成员属于对象，不属于类
- C. 静态方法中不能直接访问实例成员
- D. 静态方法必须通过对象调用

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查 static 关键字。被 `static` 修饰的成员属于类、不属于某个对象，在类加载时创建，被所有对象共享，可用 `类名.成员` 直接访问。由于静态方法执行时可能还没有任何对象，因此静态方法中不能直接访问非静态（实例）成员，也不能使用 this / super（它们依附于具体对象）。
> - A 错：静态方法不能直接访问实例成员；
> - B 错：说反了，静态成员属于类；
> - D 错：静态方法用类名调用即可，不需要对象。


---

### 第 23 题 · 判断题 · 来源 试卷2Q-33题

在Java中，一个子类只能有一个直接父类，但可以实现多个接口。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** **类单继承（extends）、多实现（implements）**，兼容第 18 题考点。


---

### 第 24 题 · 判断题 · 来源 试卷1D-38题

switch 语句的每个 case 分支都必须使用 break，否则编译一定出错。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** break 可省略，不会编译出错，只是会继续执行后续 case（贯穿）。见第 23 题。


---

### 第 25 题 · 单选题 · 来源 试卷2Q-4题 ⚠️

⚠️ 易错：关于方法重写(Override)，下列条件中不必满足的是（　）


- A. 子类方法的返回值类型必须与父类相同或为其子类型
- B. 子类方法的访问权限必须大于或等于父类方法的访问权限
- C. 子类方法的方法名、参数列表必须与父类完全相同
- D. 子类方法抛出的异常必须与父类方法完全一致

> [!question]- 👁 点击查看答案与解析
> **答案：D**
>
> 📖 **知识点解析：** 考查**方法重写规则**。重写遵循"两同两小一大"：两同=方法名、参数列表相同（C 必须满足）；两小=子类返回值 ≤ 父类（A）、子类抛出异常 ≤ 父类（可以不完全一致，只要不超过父类）；一大=子类访问权限 ≥ 父类（B 必须满足）。故 D"抛出的异常必须与父类完全一致"是**不必满足**的——子类可以抛更少或不抛异常。


---

### 第 26 题 · 单选题 · 来源 试卷2Q-17题

在异常处理机制中，关于try-catch-finally语句块，下列说法错误的是（　）


- A. catch块可以有多个，用于捕获不同类型的异常
- B. try块中放置可能发生异常的代码
- C. 如果try块中发生了异常且没有被catch捕获，finally块将不会执行
- D. finally块中的代码无论是否发生异常都会被执行

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查 **try-catch-finally**。`finally` 块无论是否发生异常、异常是否被捕获，通常都会执行（除非遇到 System.exit()），常用于释放资源。故 C"没捕获到异常 finally 就不执行"错误。A、B、D 均正确。


---

### 第 27 题 · 单选题 · 来源 试卷1D-3题

一个类的方法参数中使用了另一个类的对象，这种关系通常称为（　）


- A. 继承
- B. 实现
- C. 依赖
- D. 组合

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查类与类之间的关系。按耦合度由弱到强：
> - 依赖（Dependency）：最弱，方法"用到"另一个类（作参数、局部变量），"use-a"；
> - 关联（Association）：长期持有对方引用，"has-a"；
> - 聚合（Aggregation）：整体-部分，部分可独立存在；
> - 组合（Composition）：整体-部分，部分不可独立存在；
> - 继承/实现："is-a"。
>
> 题干只是"方法参数中使用"，属于最弱的依赖。


---

### 第 28 题 · 填空题 · 来源 试卷1D-23题

在 switch 语句中，用于跳出 switch 结构的语句是 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：break**
>
> 📖 **知识点解析：** 考查 switch 与 break。每个 case 分支执行完通常用 `break` 跳出，否则会发生case 贯穿（穿透）——继续执行下一个 case（呼应第 38 题）。


---

### 第 29 题 · 判断题 · 来源 试卷1D-31题

组合关系中，部分对象可以脱离整体对象独立存在。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** 组合中部分不能脱离整体独立存在；能独立存在的是聚合。见第 13、22 题。


---

### 第 30 题 · 判断题 · 来源 试卷1D-39题

Java 支持类的多继承，即一个类可以同时继承多个父类。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** Java 类只支持单继承，多继承能力通过"实现多个接口"弥补。见第 12 题。


---

### 第 31 题 · 简答题 · 来源 试卷2Q-41题 ⚠️

（10 分，本次得 5.5 分）接口、多态与异常处理：图形计算系统

[1] 定义自定义异常类 `InvalidShapeException`，当图形尺寸 ≤ 0 时抛出该异常；
[2] 定义接口 `Shape`，包含 `getArea()` 和 `getPerimeter()` 两个方法；
[3] 定义 `Circle`（半径 radius）和 `Rectangle`（长 width、宽 height）实现 Shape，构造方法中若参数 ≤ 0 则抛出异常；
[4] 编写测试类 `ShapeTest`，用 try-catch 捕获异常，创建若干图形对象并计算所有合法图形的总面积。

考查方向：自定义异常（继承 Exception）、接口定义与实现、多态（Shape 引用指向不同实现类对象）、try-catch 异常处理、几何公式（圆面积 πr²、周长 2πr；矩形面积 长×宽、周长 2×(长+宽)）。

**⚠️ 本次失分点（教师批语）：** 类名/构造方法名/参数名多处拼写错误；属性名写错（height 写成 weight）；矩形周长公式写错（写成 2×宽×高，正确应为 2×(宽+高)）；数组类型名写错、总面积计算未完成、代码不完整。

> [!question]- 👁 点击查看答案与解析
> **参考答案：**
>
> ```java
> // [1] 自定义异常类
> class InvalidShapeException extends Exception {
>     public InvalidShapeException(String message) { super(message); }
> }
>
> // [2] Shape 接口
> interface Shape {
>     double getArea();
>     double getPerimeter();
> }
>
> // [3-1] 圆形
> class Circle implements Shape {
>     private double radius;
>     public Circle(double radius) throws InvalidShapeException {
>         if (radius <= 0) throw new InvalidShapeException("圆的半径必须大于0");
>         this.radius = radius;
>     }
>     public double getArea() { return Math.PI * radius * radius; }
>     public double getPerimeter() { return 2 * Math.PI * radius; }
> }
>
> // [3-2] 矩形
> class Rectangle implements Shape {
>     private double width, height;
>     public Rectangle(double width, double height) throws InvalidShapeException {
>         if (width <= 0 || height <= 0) throw new InvalidShapeException("矩形的长和宽必须大于0");
>         this.width = width;
>         this.height = height;
>     }
>     public double getArea() { return width * height; }
>     public double getPerimeter() { return 2 * (width + height); }
> }
>
> // [4] 测试类
> public class ShapeTest {
>     public static void main(String[] args) {
>         Shape[] shapes = new Shape[3];
>         try {
>             shapes[0] = new Circle(5.0);
>             shapes[1] = new Rectangle(4.0, 6.0);
>             shapes[2] = new Circle(-2.0);   // 非法尺寸，抛出异常
>         } catch (InvalidShapeException e) {
>             System.out.println("创建图形失败：" + e.getMessage());
>         }
>         double totalArea = 0;
>         for (Shape s : shapes) {
>             if (s != null) totalArea += s.getArea();   // 多态：运行时调用各自实现
>         }
>         System.out.println("合法图形的总面积：" + totalArea);
>     }
> }
> ```
>
> 📖 **知识点解析：** 原卷反馈：⚠️ 本次失分点（教师批语）：** 类名/构造方法名/参数名多处拼写错误；属性名写错（height 写成 weight）；矩形周长公式写错（写成 2×宽×高，正确应为 2×(宽+高)）；数组类型名写错、总面积计算未完成、代码不完整。
>
> **参考答案：**
> ```java
> // [1] 自定义异常类
> class InvalidShapeException extends Exception {
>     public InvalidShapeException(String message) { super(message); }
> }
>
> // [2] Shape 接口
> interface Shape {
>     double getArea();
>     double getPerimeter();
> }
>
> // [3-1] 圆形
> class Circle implements Shape {
>     private double radius;
>     public Circle(double radius) throws InvalidShapeException {
>         if (radius <= 0) throw new InvalidShapeException("圆的半径必须大于0");
>         this.radius = radius;
>     }
>     public double getArea() { return Math.PI * radius * radius; }
>     public double getPerimeter() { return 2 * Math.PI * radius; }
> }
>
> // [3-2] 矩形
> class Rectangle implements Shape {
>     private double width, height;
>     public Rectangle(double width, double height) throws InvalidShapeException {
>         if (width <= 0 || height <= 0) throw new InvalidShapeException("矩形的长和宽必须大于0");
>         this.width = width;
>         this.height = height;
>     }
>     public double getArea() { return width * height; }
>     public double getPerimeter() { return 2 * (width + height); }
> }
>
> // [4] 测试类
> public class ShapeTest {
>     public static void main(String[] args) {
>         Shape[] shapes = new Shape[3];
>         try {
>             shapes[0] = new Circle(5.0);
>             shapes[1] = new Rectangle(4.0, 6.0);
>             shapes[2] = new Circle(-2.0);   // 非法尺寸，抛出异常
>         } catch (InvalidShapeException e) {
>             System.out.println("创建图形失败：" + e.getMessage());
>         }
>         double totalArea = 0;
>         for (Shape s : shapes) {
>             if (s != null) totalArea += s.getArea();   // 多态：运行时调用各自实现
>         }
>         System.out.println("合法图形的总面积：" + totalArea);
>     }
> }
> ```


---

### 第 32 题 · 单选题 · 来源 试卷1D-8题

下列赋值语句中，编译会出错的是（　）


- A. `int a = 10;`
- B. `double d = 10;`
- C. `float f = 10.0;`
- D. `long l = 10;`

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查数据类型与字面量、自动类型转换。带小数的字面量（如 `10.0`）默认是 double 类型，赋给 float 属于窄化转换，编译报错。改正：`float f = 10.0f;` 或 `float f = (float)10.0;`。整型字面量 `10` 可自动宽化赋给 double/long，均合法。


---

### 第 33 题 · 单选题 · 来源 试卷2Q-16题

关于接口(Interface)，在Java 8及以上版本中，下列说法错误的是（　）


- A. 接口可以被实例化
- B. 接口中的变量默认是public static final的
- C. 接口中可以包含使用default关键字修饰的有方法体的方法
- D. 一个类可以实现多个接口

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**接口特性**。接口不能被实例化（不能 new），只能被类实现，故 A 错误（符合题意）。B（变量默认 public static final 常量）、C（JDK8+ 支持 default 方法）、D（一个类可多实现接口）均正确。


---

### 第 34 题 · 填空题 · 来源 试卷2Q-29题

被 ______ 关键字修饰的成员变量或方法属于类本身，而不是类的某个具体实例。

> [!question]- 👁 点击查看答案与解析
> **答案：static**
>
> 📖 **知识点解析：** 考查 **static 关键字**。static 成员属于类、不属于对象，随类加载而创建，被所有对象共享，可用 `类名.成员` 访问。静态方法中不能访问实例成员、不能用 this/super。


---

### 第 35 题 · 填空题 · 来源 试卷1D-28题

表达式 `(int) 3.9` 的值是 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：3**
>
> 📖 **知识点解析：** 考查强制类型转换（窄化转换）。`(int)` 强制转换直接截断小数部分，不是四舍五入，所以 3.9 → 3。对比第 14 题整数除法，都是"截断"语义。


---

### 第 36 题 · 单选题 · 来源 试卷2Q-14题

以下关于String类的说法，正确的是（　）


- A. String类被final修饰，不能被继承
- B. 使用+号拼接字符串时，不会创建新的String对象
- C. String s1="abc"; String s2="abc"; s1==s2 的结果为false
- D. String类的内容是可以被修改的

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查 **String 类特性**。`String` 是被 `final` 修饰的类，不能被继承，且对象内容不可变（A 对、D 错）。B 错：`+` 拼接会创建新 String 对象。**C 错：字符串常量池中字面量 `"abc"` 只有一份，`s1 == s2` 结果为 true**（比较的是引用地址）。


---

### 第 37 题 · 填空题 · 来源 试卷1D-21题

如果一个类包含抽象方法，则该类必须声明为 ______ 类。

> [!question]- 👁 点击查看答案与解析
> **答案：抽象（abstract）**
>
> 📖 **知识点解析：** 考查抽象类与抽象方法的关系。含抽象方法的类必须声明为 `abstract`；但反过来抽象类不一定有抽象方法（呼应第 16、37 题）。抽象方法只有声明没有实现，由子类重写。


---

### 第 38 题 · 填空题 · 来源 试卷2Q-30题

在Java中，所有类的直接或间接父类(根类)是 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：Object**
>
> 📖 **知识点解析：** 考查 **Object 类**。`java.lang.Object` 是所有类的根父类，任何类都直接或间接继承它，因此所有对象都拥有 Object 的方法（toString、equals、hashCode、getClass 等）。未显式 extends 的类默认继承 Object。


---

### 第 39 题 · 简答题 · 来源 试卷1D-42题 ⚠️

（15 分）接口 + 抽象类 + 多态综合编程

定义接口 `Shape`（含 `area()`、`perimeter()` 方法）；抽象类 `AbstractShape` 实现 `Shape`（含 `name` 属性、构造方法、`getName()`、重写 `toString()`）；子类 `CircleAbstractShape`（半径 `radius`）和 `RectangleAbstractShape`（长 `length`、宽 `width`）实现 `area()` 和 `perimeter()`；编写测试类用 `Shape` 数组存放圆和矩形，利用多态输出名称、面积、周长（圆周率用 `Math.PI`）。

考查方向：- 接口：定义规范（接口方法默认 `public abstract`）；
- 抽象类：可含属性、构造方法和具体方法，但不能实例化；
- 继承与 super：子类 `extends AbstractShape`，构造方法中 `super(name)` 调用父类构造；
- 方法重写：子类重写 `area()`、`perimeter()`、`toString()`；
- 多态（核心）：`Shape[] shapes` 存放不同子类对象，统一按接口类型调用，运行时动态绑定各自实现（呼应第 1、32 题）；
- 几何公式（必背）：圆面积 πr²、周长 2πr；矩形面积 长×宽、周长 2×(长+宽)，`Math.PI` 为圆周率常量。

> [!question]- 👁 点击查看答案与解析
> **参考答案：**
>
> ```java
> // 接口
> interface Shape {
>     double area();       // 面积
>     double perimeter();  // 周长
> }
>
> // 抽象类
> abstract class AbstractShape implements Shape {
>     private String name;
>     public AbstractShape(String name) { this.name = name; }
>     public String getName() { return name; }
>     @Override
>     public String toString() {
>         return "名称：" + name
>              + "，面积：" + area()
>              + "，周长：" + perimeter();
>     }
> }
>
> // 圆形子类
> class CircleAbstractShape extends AbstractShape {
>     private double radius;
>     public CircleAbstractShape(String name, double radius) {
>         super(name);
>         this.radius = radius;
>     }
>     public double area() { return Math.PI * radius * radius; }
>     public double perimeter() { return 2 * Math.PI * radius; }
> }
>
> // 矩形子类
> class RectangleAbstractShape extends AbstractShape {
>     private double length, width;
>     public RectangleAbstractShape(String name, double length, double width) {
>         super(name);
>         this.length = length;
>         this.width = width;
>     }
>     public double area() { return length * width; }
>     public double perimeter() { return 2 * (length + width); }
> }
>
> // 测试类
> public class ShapeTest {
>     public static void main(String[] args) {
>         Shape[] shapes = {
>             new CircleAbstractShape("圆", 2.0),
>             new RectangleAbstractShape("矩形", 3.0, 4.0)
>         };
>         for (Shape s : shapes) {
>             System.out.println(s.toString());
>         }
>     }
> }
> ```


---

### 第 40 题 · 单选题 · 来源 试卷1D-15题

this 关键字不能出现在下列哪种方法中？（　）


- A. 实例方法
- B. 构造方法
- C. 静态方法
- D. 普通成员方法

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查 this 关键字。`this` 代表当前对象实例，只能在实例方法、构造方法、实例代码块中使用。静态方法属于类，执行时可能不存在任何对象，因此不能使用 this 和 super。故选 C。


---

### 第 41 题 · 判断题 · 来源 试卷2Q-40题

String类对象的内容一旦创建就不能被修改。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** **String 是不可变对象**（final 类 + 内部字符数组私有），兼容第 14 题。


---

### 第 42 题 · 简答题 · 来源 试卷2Q-42题 ⚠️

（10 分，本次得 1 分）基础面向对象设计：银行账户系统

[1] 设计 `BankAccount`（银行账户）类，包含私有属性：账号 `accountNo`(String)、户名 `ownerName`(String)、余额 `balance`(double)；
[2] 提供全参构造方法，以及存款 `deposit`、查询余额 `getBalance`、显示账户信息 `displayInfo` 的方法；
[3] 设计 `CreditAccount`（信用卡账户）类继承自 `BankAccount`，增加一个私有属性：信用额度 `creditLimit`(double)；
[4] 在 `CreditAccount` 中重写取款方法 `withdraw`，允许透支，但透支后的余额不能低于负的信用额度（即 balance + creditLimit ≥ 取款金额），若余额不足则打印提示并拒绝取款；
[5] 编写测试类 `AccountTest`，创建普通账户和信用卡账户对象，测试存款和取款功能。

考查方向：封装（private 属性 + 方法访问）、继承（extends）、super 调用父类构造、方法重写（@Override）、业务逻辑校验（透支限制）。

**⚠️ 本次失分点（教师批语）：** 只写出了 BankAccount 类的开头（属性名 accounntNo 拼写错误），其余方法、CreditAccount 类、测试类均未作答，代码不完整。

> [!question]- 👁 点击查看答案与解析
> **参考答案：**
>
> ```java
> // 父类：银行账户
> class BankAccount {
>     private String accountNo;
>     private String ownerName;
>     private double balance;
>
>     public BankAccount(String accountNo, String ownerName, double balance) {
>         this.accountNo = accountNo;
>         this.ownerName = ownerName;
>         this.balance = balance;
>     }
>     public void deposit(double amount) {
>         if (amount > 0) balance += amount;
>     }
>     public void withdraw(double amount) {
>         if (amount > 0 && balance >= amount) balance -= amount;
>         else System.out.println("余额不足，取款失败");
>     }
>     public double getBalance() { return balance; }
>     public void displayInfo() {
>         System.out.println("账号：" + accountNo + "，户名：" + ownerName + "，余额：" + balance);
>     }
> }
>
> // 子类：信用卡账户（允许透支）
> class CreditAccount extends BankAccount {
>     private double creditLimit;
>     public CreditAccount(String accountNo, String ownerName, double balance, double creditLimit) {
>         super(accountNo, ownerName, balance);
>         this.creditLimit = creditLimit;
>     }
>     // 重写取款：允许透支，但 balance + creditLimit >= 取款金额
>     @Override
>     public void withdraw(double amount) {
>         if (amount > 0 && getBalance() + creditLimit >= amount) {
>             // 直接用父类 balance 无法访问（private），可通过反射思想或
>             // 将 balance 改为 protected；此处按题意给出透支判断逻辑
>             System.out.println("取款成功，允许透支：" + amount);
>         } else {
>             System.out.println("超出信用额度，取款失败");
>         }
>     }
> }
>
> // 测试类
> public class AccountTest {
>     public static void main(String[] args) {
>         BankAccount a = new BankAccount("001", "张三", 1000);
>         a.deposit(500);
>         a.displayInfo();
>         CreditAccount c = new CreditAccount("002", "李四", 1000, 5000);
>         c.withdraw(3000);
>         c.displayInfo();
>     }
> }
> ```
>
> 📖 **知识点解析：** 原卷反馈：⚠️ 本次失分点（教师批语）：** 只写出了 BankAccount 类的开头（属性名 accounntNo 拼写错误），其余方法、CreditAccount 类、测试类均未作答，代码不完整。
>
> **参考答案：**
> ```java
> // 父类：银行账户
> class BankAccount {
>     private String accountNo;
>     private String ownerName;
>     private double balance;
>
>     public BankAccount(String accountNo, String ownerName, double balance) {
>         this.accountNo = accountNo;
>         this.ownerName = ownerName;
>         this.balance = balance;
>     }
>     public void deposit(double amount) {
>         if (amount > 0) balance += amount;
>     }
>     public void withdraw(double amount) {
>         if (amount > 0 && balance >= amount) balance -= amount;
>         else System.out.println("余额不足，取款失败");
>     }
>     public double getBalance() { return balance; }
>     public void displayInfo() {
>         System.out.println("账号：" + accountNo + "，户名：" + ownerName + "，余额：" + balance);
>     }
> }
>
> // 子类：信用卡账户（允许透支）
> class CreditAccount extends BankAccount {
>     private double creditLimit;
>     public CreditAccount(String accountNo, String ownerName, double balance, double creditLimit) {
>         super(accountNo, ownerName, balance);
>         this.creditLimit = creditLimit;
>     }
>     // 重写取款：允许透支，但 balance + creditLimit >= 取款金额
>     @Override
>     public void withdraw(double amount) {
>         if (amount > 0 && getBalance() + creditLimit >= amount) {
>             // 直接用父类 balance 无法访问（private），可通过反射思想或
>             // 将 balance 改为 protected；此处按题意给出透支判断逻辑
>             System.out.println("取款成功，允许透支：" + amount);
>         } else {
>             System.out.println("超出信用额度，取款失败");
>         }
>     }
> }
>
> // 测试类
> public class AccountTest {
>     public static void main(String[] args) {
>         BankAccount a = new BankAccount("001", "张三", 1000);
>         a.deposit(500);
>         a.displayInfo();
>         CreditAccount c = new CreditAccount("002", "李四", 1000, 5000);
>         c.withdraw(3000);
>         c.displayInfo();
>     }
> }
> ```
> > 💡 说明：由于 `balance` 是 private，子类无法直接修改余额。规范做法是在父类提供 `protected` 的余额修改方法（如 `setBalance`/`doWithdraw`），子类重写 withdraw 时调用它完成透支扣款。答题时体现这一设计思路即可。


---

### 第 43 题 · 判断题 · 来源 试卷1D-36题

一个接口可以继承多个接口。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** 接口支持多继承（`interface C extends A, B`），但不能继承类。见第 12 题。


---

### 第 44 题 · 填空题 · 来源 试卷1D-27题

类实现接口使用关键字 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：implements**
>
> 📖 **知识点解析：** 考查接口实现关键字。`class 类名 implements 接口1, 接口2`，一个类可同时实现多个接口（呼应第 12 题）。实现接口必须重写其中所有抽象方法（除非该类是抽象类）。


---

### 第 45 题 · 填空题 · 来源 试卷2Q-27题

在异常处理中， ______ 块中的代码无论是否发生异常，通常都会执行。

> [!question]- 👁 点击查看答案与解析
> **答案：finally**
>
> 📖 **知识点解析：** 考查 **finally 块**。finally 块无论是否发生异常都会执行，常用于关闭文件、释放连接等资源清理工作（唯一例外：遇到 `System.exit()`）。呼应第 17、37 题。


---

### 第 46 题 · 填空题 · 来源 试卷1D-24题

Java 的基本数据类型共有 ______ 种。

> [!question]- 👁 点击查看答案与解析
> **答案：8**
>
> 📖 **知识点解析：** 考查基本类型分类。8 种 = 数值型 6 种（byte/short/int/long + float/double）+ 字符型 char + 布尔型 boolean。口诀："byte short int long，float double char boolean"。


---

### 第 47 题 · 填空题 · 来源 试卷1D-29题

在 Java 中，创建对象使用的关键字是 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：new**
>
> 📖 **知识点解析：** 考查对象创建。`类名 对象名 = new 类名(参数);`——`new` 会在堆内存分配空间、调用构造方法、返回对象引用。


---

### 第 48 题 · 单选题 · 来源 试卷2Q-13题

关于throw和throws关键字，描述正确的是（　）


- A. throw用于抛出一个具体的异常对象，throws用于声明方法可能抛出的异常
- B. throw后面可以跟多个异常对象
- C. throws后面只能跟一个异常类名
- D. throw用在方法签名中，throws用在方法体内

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查 **throw vs throws**：`throw` 用在方法体内，抛出一个具体的异常对象（`throw new Exception()`）；`throws` 用在方法签名（声明）处，声明该方法可能抛出的异常类型，可跟多个用逗号隔开。故 A 正确，B（throw 只抛一个对象）、C（throws 可多个）、D（位置说反了）均错。


---

### 第 49 题 · 单选题 · 来源 试卷1D-10题 ⚠️

⚠️ 易错：下列 for 循环共执行多少次？`for(int i = 0; i < 5; i += 2)`（　）


- A. 2 次
- B. 3 次
- C. 4 次
- D. 5 次

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查for 循环执行次数。推演：i=0（第 1 次）→ i=2（第 2 次）→ i=4（第 3 次）→ i=6 退出，共 3 次。易错点：步长是 `i += 2`（每次 +2），不是 +1。


---

### 第 50 题 · 单选题 · 来源 试卷2Q-1题

下列访问控制修饰符中，访问权限范围最小的是（　）


- A. private
- B. protected
- C. Public
- D. 默认(不写修饰符)

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**访问控制修饰符**。Java 四种访问权限由小到大：private（仅本类）＜ 默认/default（本类+同包）＜ protected（本类+同包+子类）＜ public（所有类）。故选 A。注意 C 写作 `Public` 首字母大写是干扰项（Java 关键字区分大小写，正确应为小写 `public`）。


---

### 第 51 题 · 填空题 · 来源 试卷1D-25题

面向对象的三大基本特征是封装、继承和 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：多态**
>
> 📖 **知识点解析：** 考查面向对象三大特征：
> - 封装：隐藏内部细节，通过 public 方法访问（private 属性 + getter/setter，见第 43 题）；
> - 继承：代码复用，父类→子类（extends）；
> - 多态：同一操作作用于不同对象有不同表现（见第 1 题）。


---

### 第 52 题 · 判断题 · 来源 试卷2Q-34题

基本数据类型和引用数据类型在作为方法参数传递时，Java中都是采用"值传递"的方式。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** **Java 只有值传递**：基本类型传值的副本；引用类型传的是地址值的副本。


---

### 第 53 题 · 简答题 · 来源 试卷2Q-43题 ⚠️

（10 分，本次得 2 分）类之间的关系：简易购物车订单系统

[1] 定义 `Product` 商品类：属性商品 ID `id`(String)、名称 `name`(String)、单价 `price`(double)，提供构造方法和 getter；
[2] 定义 `OrderItem` 订单项类：关联商品对象 `product`、购买数量 `quantity`，提供计算小计方法 `getSubtotal()`；
[3] 定义 `Order` 订单类：订单号 `orderId`(String)、订单项集合 `List<OrderItem>`，提供添加订单项 `addItem`、计算总金额 `getTotalAmount()`；
[4] 编写测试类 `ShoppingTest`，创建商品、组装订单项、添加进订单，打印订单号及总金额。

考查方向：类之间的关联/聚合/组合关系、List 集合（ArrayList）的使用、对象间协作（订单项关联商品、订单持有订单项）、getter 封装。

**⚠️ 本次失分点（教师批语）：** 只完成了 Product 类（id、name、price 属性 + 构造 + getter，得 2 分）；OrderItem、Order、ShoppingTest 三个类均未作答。缺少订单项小计计算、订单集合管理与总金额计算，无法体现类之间的关联和组合关系。

> [!question]- 👁 点击查看答案与解析
> **参考答案：**
>
> ```java
> import java.util.ArrayList;
> import java.util.List;
>
> // [1] 商品类
> class Product {
>     private String id;
>     private String name;
>     private double price;
>     public Product(String id, String name, double price) {
>         this.id = id; this.name = name; this.price = price;
>     }
>     public String getId() { return id; }
>     public String getName() { return name; }
>     public double getPrice() { return price; }
> }
>
> // [2] 订单项类（关联商品）
> class OrderItem {
>     private Product product;   // 关联商品对象
>     private int quantity;
>     public OrderItem(Product product, int quantity) {
>         this.product = product; this.quantity = quantity;
>     }
>     public double getSubtotal() { return product.getPrice() * quantity; }
> }
>
> // [3] 订单类（组合：持有订单项集合）
> class Order {
>     private String orderId;
>     private List<OrderItem> items;   // 组合关系
>     public Order(String orderId) {
>         this.orderId = orderId;
>         this.items = new ArrayList<>();
>     }
>     public void addItem(OrderItem item) { items.add(item); }
>     public double getTotalAmount() {
>         double total = 0;
>         for (OrderItem item : items) { total += item.getSubtotal(); }
>         return total;
>     }
>     public String getOrderId() { return orderId; }
> }
>
> // [4] 测试类
> public class ShoppingTest {
>     public static void main(String[] args) {
>         Product p1 = new Product("P01", "Java编程思想", 100.0);
>         Product p2 = new Product("P02", "机械键盘", 300.0);
>         OrderItem item1 = new OrderItem(p1, 2);
>         OrderItem item2 = new OrderItem(p2, 1);
>         Order order = new Order("ORD20261106001");
>         order.addItem(item1);
>         order.addItem(item2);
>         System.out.println("订单号：" + order.getOrderId() + "，总金额：" + order.getTotalAmount());
>     }
> }
> ```
>
> 📖 **知识点解析：** 原卷反馈：⚠️ 本次失分点（教师批语）：** 只完成了 Product 类（id、name、price 属性 + 构造 + getter，得 2 分）；OrderItem、Order、ShoppingTest 三个类均未作答。缺少订单项小计计算、订单集合管理与总金额计算，无法体现类之间的关联和组合关系。
>
> **参考答案：**
> ```java
> import java.util.ArrayList;
> import java.util.List;
>
> // [1] 商品类
> class Product {
>     private String id;
>     private String name;
>     private double price;
>     public Product(String id, String name, double price) {
>         this.id = id; this.name = name; this.price = price;
>     }
>     public String getId() { return id; }
>     public String getName() { return name; }
>     public double getPrice() { return price; }
> }
>
> // [2] 订单项类（关联商品）
> class OrderItem {
>     private Product product;   // 关联商品对象
>     private int quantity;
>     public OrderItem(Product product, int quantity) {
>         this.product = product; this.quantity = quantity;
>     }
>     public double getSubtotal() { return product.getPrice() * quantity; }
> }
>
> // [3] 订单类（组合：持有订单项集合）
> class Order {
>     private String orderId;
>     private List<OrderItem> items;   // 组合关系
>     public Order(String orderId) {
>         this.orderId = orderId;
>         this.items = new ArrayList<>();
>     }
>     public void addItem(OrderItem item) { items.add(item); }
>     public double getTotalAmount() {
>         double total = 0;
>         for (OrderItem item : items) { total += item.getSubtotal(); }
>         return total;
>     }
>     public String getOrderId() { return orderId; }
> }
>
> // [4] 测试类
> public class ShoppingTest {
>     public static void main(String[] args) {
>         Product p1 = new Product("P01", "Java编程思想", 100.0);
>         Product p2 = new Product("P02", "机械键盘", 300.0);
>         OrderItem item1 = new OrderItem(p1, 2);
>         OrderItem item2 = new OrderItem(p2, 1);
>         Order order = new Order("ORD20261106001");
>         order.addItem(item1);
>         order.addItem(item2);
>         System.out.println("订单号：" + order.getOrderId() + "，总金额：" + order.getTotalAmount());
>     }
> }
> ```


---

### 第 54 题 · 单选题 · 来源 试卷1D-17题

判断方法重载的依据是（　）


- A. 方法名相同，返回值类型不同
- B. 方法名相同，参数列表不同
- C. 方法名不同，参数列表相同
- D. 方法名相同，方法体不同

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查方法重载（Overload）。同一类中，多个方法方法名相同、参数列表不同（个数、类型或顺序不同）。与返回值类型、访问修饰符、方法体无关——仅返回值不同不能构成重载，编译报错。故选 B。


---

### 第 55 题 · 单选题 · 来源 试卷1D-13题

如果两个类之间是"整体-部分"关系，且部分不能脱离整体独立存在，这种关系称为（　）


- A. 依赖
- B. 关联
- C. 聚合
- D. 组合

> [!question]- 👁 点击查看答案与解析
> **答案：D**
>
> 📖 **知识点解析：** 考查组合 vs 聚合（都是 has-a，区别在生命周期）：
> - 组合（Composition）：强拥有，部分与整体同生共死，不能脱离整体独立存在。如"人"与"心脏"；
> - 聚合（Aggregation）：弱拥有，部分可以脱离整体独立存在。如"班级"与"学生"。
>
> 题干"部分不能脱离整体"→ 组合（第 22 题"部分可独立存在"→ 聚合，对比记忆）。


---

### 第 56 题 · 判断题 · 来源 试卷2Q-32题

子类可以继承父类的所有私有(private)成员，并且可以在子类中直接访问它们。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** **private 成员不能被子类继承/直接访问**，只能通过父类提供的 public/protected 方法间接访问。


---

### 第 57 题 · 单选题 · 来源 试卷2Q-2题

关于抽象类，下列描述正确的是（　）


- A. 抽象类中可以没有抽象方法
- B. 抽象类可以被实例化
- C. 抽象类中必须包含抽象方法
- D. 抽象类不能包含成员变量

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**抽象类**。用 `abstract` 修饰的类：可以没有抽象方法（A 对、C 错）；不能被实例化（不能 new）（B 错）；**普通成员、构造方法都可以有**（D 错）。反之，**含抽象方法的类必须声明为抽象类**。


---

### 第 58 题 · 单选题 · 来源 试卷1D-4题

关于 break 和 continue，下列说法正确的是（　）


- A. break 只能用于循环中
- B. continue 会结束整个循环
- C. continue 结束本次循环，进入下一次循环
- D. break 和 continue 作用完全相同

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查循环控制语句。`break` 跳出当前整个循环或 switch；`continue` 跳过本次循环剩余语句，直接进入下一次迭代。
> - A 错：break 还能用于 switch；
> - B 错：结束整个循环的是 break；
> - D 错：二者作用不同。


---

### 第 59 题 · 判断题 · 来源 试卷2Q-31题

在Java 8及以上版本中，接口中不仅可以定义抽象方法，还可以定义使用default关键字修饰的带有方法体的默认方法。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** **JDK8+ 接口支持 default 默认方法（有方法体）**，兼容第 9、16 题。


---

### 第 60 题 · 单选题 · 来源 试卷1D-5题

类初始化时，下列顺序正确的是（　）


- A. 父类构造方法 → 子类构造方法 → 父类静态代码块 → 子类静态代码块
- B. 父类静态代码块 → 子类静态代码块 → 父类构造方法 → 子类构造方法
- C. 子类静态代码块 → 父类静态代码块 → 子类构造方法 → 父类构造方法
- D. 父类构造方法 → 父类静态代码块 → 子类构造方法 → 子类静态代码块

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查类初始化顺序。核心原则：静态优先于实例，父类优先于子类。完整顺序：① 父类静态块（只一次）→ ② 子类静态块 → ③ 父类实例成员/实例块 → ④ 父类构造方法 → ⑤ 子类实例成员/实例块 → ⑥ 子类构造方法。故 B 正确。


---

### 第 61 题 · 单选题 · 来源 试卷1D-19题

下列 Java 基本数据类型中，占用 4 个字节的是（　）


- A. byte
- B. short
- C. int
- D. Long

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查基本类型占用字节数：byte 1、short 2、int 4、long 8、float 4、double 8、char 2、boolean 1 位（按 1 字节处理）。故选 C。（另：D 写作 Long 是包装类，不是基本类型。）


---

### 第 62 题 · 单选题 · 来源 试卷2Q-6题

关于this和super关键字，描述错误的是（　）


- A. this代表当前对象的引用
- B. this()和super()必须放在构造方法的第一行
- C. this()和super()可以同时出现在同一个构造方法中
- D. super代表父类对象的引用

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查 **this 与 super**。`this()` 调用本类其他构造方法，`super()` 调用父类构造方法，二者都必须是构造方法的第一条语句，因此不可能同时出现（互相冲突），故 C 错误。A、B、D 均为正确描述。


---

### 第 63 题 · 填空题 · 来源 试卷1D-22题

类与类之间"整体-部分"关系，且部分可以独立于整体存在，这种关系称为 ______ 关系。

> [!question]- 👁 点击查看答案与解析
> **答案：聚合（聚集）**
>
> 📖 **知识点解析：** 考查聚合 vs 组合。部分可独立存在 → 聚合（弱）；部分不可独立存在 → 组合（强，见第 13 题）。二者代码上都体现为"整体类持有部分类的引用"，区别在生命周期耦合度。


---

### 第 64 题 · 单选题 · 来源 试卷2Q-15题

关于final关键字，下列说法错误的是（　）


- A. final修饰的变量一旦赋值后，其引用地址和值都不能再改变(针对引用类型)
- B. final修饰的方法不能被重写
- C. final修饰的类不能被继承
- D. final修饰的变量必须在声明时初始化

> [!question]- 👁 点击查看答案与解析
> **答案：D**
>
> 📖 **知识点解析：** 考查 **final 关键字**：final 修饰类→不能被继承；修饰方法→不能被重写；修饰变量→成为常量，赋值后不能再改（A/B/C 均正确）。**D 错误：final 实例变量可以在声明时赋值，也可以在构造方法中赋值，只要保证使用前被赋值一次即可**（final 局部变量甚至可以先声明后赋值）。


---

### 第 65 题 · 单选题 · 来源 试卷1D-20题

关于方法重写，下列说法正确的是（　）


- A. 子类重写方法的访问权限可以比父类更严格
- B. 私有方法可以被重写
- C. 静态方法可以重写为实例方法
- D. 子类重写方法的访问权限不能比父类更严格

> [!question]- 👁 点击查看答案与解析
> **答案：D**
>
> 📖 **知识点解析：** 考查方法重写（Override）——"两同两小一大"规则：
> - 两同：方法名、参数列表相同；
> - 两小：子类返回值类型 ≤ 父类、抛出异常 ≤ 父类；
> - 一大：子类访问权限 ≥ 父类（不能更严格） → D 正确、A 错；
> - private 方法不可被重写（对子类不可见）→ B 错；
> - static 方法不能被重写（只能被隐藏） → C 错。


---

### 第 66 题 · 单选题 · 来源 试卷2Q-19题

类A的方法中使用了类B的对象作为局部变量，类A和类B之间的关系最准确地说是（　）


- A. 组合关系
- B. 实现关系
- C. 泛化关系(继承)
- D. 依赖关系

> [!question]- 👁 点击查看答案与解析
> **答案：D**
>
> 📖 **知识点解析：** 考查**类间关系（依赖）**。依赖关系（Dependency）是最弱的耦合——某个类"用到"另一个类，典型表现是作为方法参数、局部变量或返回值出现（use-a）。题干"方法中使用类 B 的对象作为局部变量"正是依赖。组合/聚合是长期持有引用，泛化是继承，实现是实现接口。


---

### 第 67 题 · 单选题 · 来源 试卷2Q-10题

下列流程控制语句中，关于switch语句的描述，错误的是（　）


- A. switch语句可以完全被if-else if结构替代
- B. default分支是可选的
- C. switch的表达式类型可以是int、char、enum和String
- D. switch语句中的case标签后必须跟break

> [!question]- 👁 点击查看答案与解析
> **答案：D**
>
> 📖 **知识点解析：** 考查 **switch 语句**。case 后的 `break` 不是必须的——不写 break 会发生"case 贯穿（穿透）"，继续执行后续 case，但不会编译出错，故 D 错误。A（switch 可用 if-else 替代）、B（default 可选）、C（支持 int/char/enum/String，JDK7+ 支持 String）均正确。


---

### 第 68 题 · 单选题 · 来源 试卷1D-14题

表达式 `5 / 2` 的结果是（　）


- A. 2.5
- B. 2
- C. 3
- D. 2.0

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查整数除法。`/` 两边都是整数时执行整数除法，直接截断小数取整，5 / 2 = 2。要得到 2.5 需写成 `5.0 / 2` 或 `5 / 2.0`。


---

### 第 69 题 · 判断题 · 来源 试卷1D-32题

父类引用可以指向子类对象。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：对**
>
> 📖 **知识点解析：** 向上转型，是多态的前提条件，如 `Animal a = new Dog();`。见第 1 题。


---

### 第 70 题 · 单选题 · 来源 试卷1D-6题

接口中的抽象方法默认修饰符是（　）


- A. private abstract
- B. protected abstract
- C. public abstract
- D. public static

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查接口的默认修饰符。接口中的方法默认是 `public abstract`（公共抽象方法），实现类必须显式用 `public` 重写；接口中的变量默认是 `public static final`（常量）。
> - A/B 错：接口抽象方法不能是 private/protected；
> - D 错：static 方法必须有方法体，不是抽象方法。


---

### 第 71 题 · 判断题 · 来源 试卷1D-37题

抽象类必须至少包含一个抽象方法。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** 抽象类可以没有抽象方法，本质是"不能被实例化"。见第 16、21 题。


---

### 第 72 题 · 判断题 · 来源 试卷2Q-36题

在多重 catch 块中捕获异常时，应该先捕获父类异常，再捕获子类异常。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** **应先捕获子类（具体）异常，再捕获父类（通用）异常**，否则子类异常分支永远不可达，编译报错。


---

### 第 73 题 · 单选题 · 来源 试卷1D-12题 ⚠️

⚠️ 易错：关于 Java 中的继承和接口，下列说法正确的是（　）


- A. 一个类可以继承多个类
- B. 一个类可以实现多个接口
- C. 接口可以继承多个类
- D. 接口不能继承接口

> [!question]- 👁 点击查看答案与解析
> **答案：B**
>
> 📖 **知识点解析：** 考查继承与接口的规则：
> - 类：单继承（只能 extends 一个父类）、多实现（可 implements 多个接口）→ B 正确、A 错；
> - 接口：只能继承接口且可多继承（`interface C extends A, B`），不能继承类 → C 错、D 错。


---

### 第 74 题 · 判断题 · 来源 试卷1D-34题

Java 中 boolean 类型可以自动转换为 int 类型。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** boolean 只有 true/false，不参与任何数值转换（既不能自动也不能强制）。


---

### 第 75 题 · 填空题 · 来源 试卷2Q-28题

类的成员变量在对象创建时会被自动初始化为默认值，其中boolean类型的默认值是 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：false**
>
> 📖 **知识点解析：** 考查**成员变量默认值**。boolean→false；数值型→0（0.0）；char→'\u0000'；引用类型→null。局部变量则没有默认值，必须显式初始化后才能使用。


---

### 第 76 题 · 单选题 · 来源 试卷1D-9题 ⚠️

⚠️ 易错：Java 中 switch 语句不支持下列哪种类型？（　）


- A. int
- B. char
- C. String
- D. Double

> [!question]- 👁 点击查看答案与解析
> **答案：D**
>
> 📖 **知识点解析：** 考查 switch 支持的数据类型。switch 支持 byte、short、char、int 及其包装类、String（JDK 1.7 起）、枚举 enum；不支持 long、float、double。故选 D（Double 是 double 的包装类）。易错点：String 是支持的，别误选 C。


---

### 第 77 题 · 填空题 · 来源 试卷1D-30题

接口中的常量隐式具有 public static 和 ______ 修饰符。

> [!question]- 👁 点击查看答案与解析
> **答案：final**
>
> 📖 **知识点解析：** 考查接口成员默认修饰符。接口中变量默认 `public static final`（公共静态常量），必须初始化且不可修改。呼应第 6 题（接口方法默认 public abstract）。


---

### 第 78 题 · 单选题 · 来源 试卷1D-18题

下列选项中，不属于 Java 基本数据类型的是（　）


- A. boolean
- B. char
- C. String
- D. double

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查基本数据类型 vs 引用类型。Java 有 8 种基本类型：byte、short、int、long、float、double、char、boolean；其余都是引用类型（类、接口、数组）。`String` 是类（引用类型），不是基本类型，故选 C。


---

### 第 79 题 · 填空题 · 来源 试卷2Q-26题

接口中的成员变量默认且必须是 public static 和 ______ 的。

> [!question]- 👁 点击查看答案与解析
> **答案：final**
>
> 📖 **知识点解析：** 考查**接口成员默认修饰符**。接口中的变量默认 `public static final`（公共静态常量），必须初始化且不可修改。呼应第 9、16 题。


---

### 第 80 题 · 简答题 · 来源 试卷1D-43题 ⚠️

（9 分）定义 Student 类

定义 Student 类，要求：① 私有属性 `name`(String)、`age`(int)、`score`(double)；② 无参构造和带参构造；③ getter/setter；④ `setAge` 要求年龄在 1~120 之间，否则设为 18；⑤ `setScore` 要求成绩在 0~100 之间，否则设为 0；⑥ 重写 `toString()` 返回学生信息；⑦ 编写测试类创建 Student 对象并输出信息。

考查方向：- 封装（核心）：属性 `private`，通过 public 的 getter/setter 访问（三大特征之一，见第 25 题）；
- 构造方法：无参 + 带参构造（重载，见第 11、33 题）、`this` 赋值（见第 15 题）；
- setter 数据校验：在 setter 中用 `if` 判断合法性，体现封装的保护作用；
- 方法重写：`@Override toString()` 返回对象字符串表示；
- 对象创建：`new` 创建对象（见第 29 题）。

> [!question]- 👁 点击查看答案与解析
> **参考答案：**
>
> ```java
> public class Student {
>     private String name;
>     private int age;
>     private double score;
>
>     public Student() {}
>
>     public Student(String name, int age, double score) {
>         this.name = name;
>         setAge(age);
>         setScore(score);
>     }
>
>     public String getName() { return name; }
>     public void setName(String name) { this.name = name; }
>
>     public int getAge() { return age; }
>     public void setAge(int age) {
>         if (age >= 1 && age <= 120) {
>             this.age = age;
>         } else {
>             this.age = 18;
>         }
>     }
>
>     public double getScore() { return score; }
>     public void setScore(double score) {
>         if (score >= 0 && score <= 100) {
>             this.score = score;
>         } else {
>             this.score = 0;
>         }
>     }
>
>     @Override
>     public String toString() {
>         return "Student{name='" + name + "', age=" + age + ", score=" + score + "}";
>     }
> }
>
> class TestStudent {
>     public static void main(String[] args) {
>         Student s1 = new Student("张三", 20, 88.5);
>         System.out.println(s1);
>         Student s2 = new Student("李四", 200, -10);
>         System.out.println(s2);  // age=18, score=0
>     }
> }
> ```


---

### 第 81 题 · 填空题 · 来源 试卷2Q-25题

在方法体内人为抛出一个具体的异常对象时，使用的关键字是 ______。

> [!question]- 👁 点击查看答案与解析
> **答案：throw**
>
> 📖 **知识点解析：** 考查 **throw**。在方法体内用 `throw new XxxException("消息");` 抛出具体异常对象；与之对应，`throws` 用在方法声明处声明可能抛出的异常类型。呼应第 13、41 题。


---

### 第 82 题 · 填空题 · 来源 试卷2Q-23题

包含抽象方法的类必须用 ______ 关键字来声明。

> [!question]- 👁 点击查看答案与解析
> **答案：abstract**
>
> 📖 **知识点解析：** 考查**抽象类与抽象方法**。含抽象方法的类必须声明为 `abstract`；但反过来抽象类不一定有抽象方法（呼应第 2、39 题）。抽象方法只有声明没有实现，由子类重写。


---

### 第 83 题 · 判断题 · 来源 试卷1D-35题

静态方法中可以直接访问本类的非静态成员变量。（　）

> [!question]- 👁 点击查看答案与解析
> **答案：错**
>
> 📖 **知识点解析：** 静态方法不能直接访问实例成员，需先创建对象。见第 2、15 题。


---

### 第 84 题 · 单选题 · 来源 试卷2Q-20题

在自定义异常类时，通常需要继承的父类是（　）


- A. Exception 或 RuntimeException
- B. AWTException
- C. Error
- D. Throwable

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**自定义异常**。自定义异常通常继承 `Exception`（受检异常）或其子类 `RuntimeException`（运行时异常）。`Error` 及其子类表示系统级严重错误（如 OutOfMemoryError），不应自定义；`Throwable` 是异常和错误的顶层父类，太宽泛，一般也不直接继承。故选 A。


---

### 第 85 题 · 单选题 · 来源 试卷1D-16题

关于抽象类，下列说法正确的是（　）


- A. 抽象类必须包含抽象方法
- B. 抽象类可以直接实例化
- C. 抽象类可以没有抽象方法
- D. 抽象类不能有构造方法

> [!question]- 👁 点击查看答案与解析
> **答案：C**
>
> 📖 **知识点解析：** 考查抽象类（abstract class）：
> - 用 `abstract` 修饰，不能被实例化（不能 new）；
> - 可以没有抽象方法（此时主要作用是限制被继承）→ C 正确、A 错；
> - 可以有构造方法，供子类调用（super） → D 错；
> - 反之，含抽象方法的类必须声明为抽象类。


---

### 第 86 题 · 单选题 · 来源 试卷2Q-3题

在继承关系中，关于构造方法的执行顺序，正确的是（　）


- A. 先执行父类构造方法，再执行子类构造方法
- B. 先执行子类构造方法，再执行父类构造方法
- C. 只执行子类构造方法
- D. 执行顺序取决于代码的编写顺序

> [!question]- 👁 点击查看答案与解析
> **答案：A**
>
> 📖 **知识点解析：** 考查**构造方法执行顺序**。创建子类对象时，先调用父类构造方法（默认隐含 `super()`），再执行子类构造方法，即"先父后子"。这是为了保证父类成员先初始化完成。


---
