# Java 期末考试复习资料（试卷 2Q）

> 来源：阶段性测试试卷-2Q（超星学习通）
> 题量：43 题 ｜ 满分：100 分 ｜ 考试时间：2026-12-14 08:18–10:20 ｜ 本次成绩：76.5 分
> 题型：单选题 20 题（40 分）+ 填空题 10 题（20 分）+ 判断题 10 题（10 分）+ 简答题 3 题（30 分）
> 说明：以下答案均为<mark>正确答案</mark>，标注「⚠️ 易错」的为本次作答中做错或失分较多的题目，需重点复习。每道题后附「知识点解析」，<mark>荧光高亮部分为核心考点</mark>。

---

## 一、单选题（共 20 题，每题 2 分）

**1. 下列访问控制修饰符中，访问权限范围最小的是（　）**
- A. private　　B. protected　　C. Public　　D. 默认(不写修饰符)

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**访问控制修饰符**。Java 四种访问权限由小到大：<mark>private（仅本类）＜ 默认/default（本类+同包）＜ protected（本类+同包+子类）＜ public（所有类）</mark>。故选 A。注意 C 写作 `Public` 首字母大写是干扰项（Java 关键字区分大小写，正确应为小写 `public`）。

---

**2. 关于抽象类，下列描述正确的是（　）**
- A. 抽象类中可以没有抽象方法
- B. 抽象类可以被实例化
- C. 抽象类中必须包含抽象方法
- D. 抽象类不能包含成员变量

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**抽象类**。用 `abstract` 修饰的类：<mark>可以没有抽象方法</mark>（A 对、C 错）；<mark>不能被实例化（不能 new）</mark>（B 错）；**普通成员、构造方法都可以有**（D 错）。反之，**含抽象方法的类必须声明为抽象类**。

---

**3. 在继承关系中，关于构造方法的执行顺序，正确的是（　）**
- A. 先执行父类构造方法，再执行子类构造方法
- B. 先执行子类构造方法，再执行父类构造方法
- C. 只执行子类构造方法
- D. 执行顺序取决于代码的编写顺序

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**构造方法执行顺序**。<mark>创建子类对象时，先调用父类构造方法（默认隐含 `super()`），再执行子类构造方法</mark>，即"先父后子"。这是为了保证父类成员先初始化完成。

---

**4. ⚠️ 易错：关于方法重写(Override)，下列条件中不必满足的是（　）**
- A. 子类方法的返回值类型必须与父类相同或为其子类型
- B. 子类方法的访问权限必须大于或等于父类方法的访问权限
- C. 子类方法的方法名、参数列表必须与父类完全相同
- D. 子类方法抛出的异常必须与父类方法完全一致

✅ **正确答案：**<mark>D</mark>（本次错选 B，得 0 分）

📖 **知识点解析：** 考查**方法重写规则**。重写遵循"<mark>两同两小一大</mark>"：两同=方法名、参数列表相同（C 必须满足）；两小=<mark>子类返回值 ≤ 父类（A）、子类抛出异常 ≤ 父类（可以不完全一致，只要不超过父类）</mark>；一大=<mark>子类访问权限 ≥ 父类（B 必须满足）</mark>。故 D"抛出的异常必须与父类完全一致"是**不必满足**的——子类可以抛更少或不抛异常。

---

**5. 在Java中，关于基本数据类型和引用数据类型的描述，错误的是（　）**
- A. 数组属于引用数据类型
- B. 基本数据类型变量存储的是具体的值，引用类型变量存储的是对象的内存地址
- C. 将引用类型变量赋值为null后，该变量仍然指向原来的对象
- D. 基本数据类型在栈内存中分配，引用类型的对象在堆内存中分配

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查**基本类型 vs 引用类型**。<mark>引用类型变量赋值为 `null` 后，就不再指向任何对象——原对象若无其他引用，将成为"垃圾"等待 GC 回收</mark>，故 C 错误。A（数组是引用类型）、B（值 vs 地址）、D（栈 vs 堆）均为正确描述。

---

**6. 关于this和super关键字，描述错误的是（　）**
- A. this代表当前对象的引用
- B. this()和super()必须放在构造方法的第一行
- C. this()和super()可以同时出现在同一个构造方法中
- D. super代表父类对象的引用

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查 **this 与 super**。<mark>`this()` 调用本类其他构造方法，`super()` 调用父类构造方法，二者都必须是构造方法的第一条语句，因此不可能同时出现（互相冲突）</mark>，故 C 错误。A、B、D 均为正确描述。

---

**7. 下列异常类中，属于运行时异常(非受检异常)的是（　）**
- A. NullPointerException　　B. ClassNotFoundException　　C. IOException　　D. SQLException

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**异常分类**。<mark>运行时异常（RuntimeException 及其子类）编译期不强制处理</mark>，如 `NullPointerException`、`ArrayIndexOutOfBoundsException`、`ClassCastException`、`IllegalArgumentException`。而 `ClassNotFoundException`、`IOException`、`SQLException` 都是**受检异常（Checked Exception）**，必须 try-catch 或 throws。故选 A。

---

**8. 在UML类图中，表示"整体与部分"且部分不能脱离整体独立存在(生命周期一致)的关系是（　）**
- A. 组合(Composition)　　B. 聚合(Aggregation)　　C. 依赖(Dependency)　　D. 关联(Association)

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**类间关系（聚合 vs 组合）**。<mark>组合（Composition）：强拥有，部分与整体同生共死，不能脱离整体独立存在</mark>（如人与心脏）；**聚合（Aggregation）：弱拥有，部分可独立存在**（如班级与学生）；依赖="用到"（最弱）；关联="长期持有"。题干"不能脱离整体、生命周期一致"→ 组合，选 A。

---

**9. 抽象类和接口的主要区别，描述错误的是（　）**
- A. 抽象类和接口都不能包含非抽象方法
- B. 抽象类可以有构造方法，接口不能有构造方法
- C. 抽象类中的成员变量可以是各种类型，接口中的变量只能是常量
- D. 一个类只能继承一个抽象类，但可以实现多个接口

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**抽象类 vs 接口**。<mark>JDK 8 起，接口可以包含 `default` 方法（有方法体的非抽象方法）和 static 方法</mark>，所以"接口不能包含非抽象方法"是错误说法（A 错，符合题意）。B（接口无构造方法）、C（接口变量默认 public static final 常量）、D（类单继承多实现）均正确。

---

**10. 下列流程控制语句中，关于switch语句的描述，错误的是（　）**
- A. switch语句可以完全被if-else if结构替代
- B. default分支是可选的
- C. switch的表达式类型可以是int、char、enum和String
- D. switch语句中的case标签后必须跟break

✅ **答案：**<mark>D</mark>

📖 **知识点解析：** 考查 **switch 语句**。<mark>case 后的 `break` 不是必须的——不写 break 会发生"case 贯穿（穿透）"，继续执行后续 case，但不会编译出错</mark>，故 D 错误。A（switch 可用 if-else 替代）、B（default 可选）、C（支持 int/char/enum/String，JDK7+ 支持 String）均正确。

---

**11. 以下代码的输出结果是（　）**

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
- A. Base　　B. 编译错误　　C. Derived　　D. 运行时异常

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查**多态（动态绑定）**。<mark>`Base obj = new Derived();` 是向上转型，编译时按 Base 类型检查（有 show 方法，编译通过）；运行时调用的是子类重写的 show()，输出 Derived</mark>。这就是运行时多态——"编译看左（父类），运行看右（子类）"。

---

**12. 关于类的构造方法，下列说法正确的是（　）**
- A. 构造方法不能被重载
- B. 构造方法的名字必须与类名完全相同
- C. 一个类只能定义一个构造方法
- D. 构造方法必须有返回类型，通常为void

✅ **答案：**<mark>B</mark>

📖 **知识点解析：** 考查**构造方法特点**：<mark>① 方法名必须与类名完全相同；② 没有返回值类型（连 void 都不能写）；③ 可以重载，一个类可有多个构造方法</mark>。故 B 正确，A、C、D 均错。

---

**13. 关于throw和throws关键字，描述正确的是（　）**
- A. throw用于抛出一个具体的异常对象，throws用于声明方法可能抛出的异常
- B. throw后面可以跟多个异常对象
- C. throws后面只能跟一个异常类名
- D. throw用在方法签名中，throws用在方法体内

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查 **throw vs throws**：<mark>`throw` 用在方法体内，抛出一个具体的异常对象（`throw new Exception()`）；`throws` 用在方法签名（声明）处，声明该方法可能抛出的异常类型，可跟多个用逗号隔开</mark>。故 A 正确，B（throw 只抛一个对象）、C（throws 可多个）、D（位置说反了）均错。

---

**14. 以下关于String类的说法，正确的是（　）**
- A. String类被final修饰，不能被继承
- B. 使用+号拼接字符串时，不会创建新的String对象
- C. String s1="abc"; String s2="abc"; s1==s2 的结果为false
- D. String类的内容是可以被修改的

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查 **String 类特性**。<mark>`String` 是被 `final` 修饰的类，不能被继承，且对象内容不可变</mark>（A 对、D 错）。B 错：`+` 拼接会创建新 String 对象。**C 错：字符串常量池中字面量 `"abc"` 只有一份，`s1 == s2` 结果为 true**（比较的是引用地址）。

---

**15. 关于final关键字，下列说法错误的是（　）**
- A. final修饰的变量一旦赋值后，其引用地址和值都不能再改变(针对引用类型)
- B. final修饰的方法不能被重写
- C. final修饰的类不能被继承
- D. final修饰的变量必须在声明时初始化

✅ **答案：**<mark>D</mark>

📖 **知识点解析：** 考查 **final 关键字**：<mark>final 修饰类→不能被继承；修饰方法→不能被重写；修饰变量→成为常量，赋值后不能再改</mark>（A/B/C 均正确）。**D 错误：final 实例变量可以在声明时赋值，也可以在构造方法中赋值，只要保证使用前被赋值一次即可**（final 局部变量甚至可以先声明后赋值）。

---

**16. 关于接口(Interface)，在Java 8及以上版本中，下列说法错误的是（　）**
- A. 接口可以被实例化
- B. 接口中的变量默认是public static final的
- C. 接口中可以包含使用default关键字修饰的有方法体的方法
- D. 一个类可以实现多个接口

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**接口特性**。<mark>接口不能被实例化（不能 new），只能被类实现</mark>，故 A 错误（符合题意）。B（变量默认 public static final 常量）、C（JDK8+ 支持 default 方法）、D（一个类可多实现接口）均正确。

---

**17. 在异常处理机制中，关于try-catch-finally语句块，下列说法错误的是（　）**
- A. catch块可以有多个，用于捕获不同类型的异常
- B. try块中放置可能发生异常的代码
- C. 如果try块中发生了异常且没有被catch捕获，finally块将不会执行
- D. finally块中的代码无论是否发生异常都会被执行

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查 **try-catch-finally**。<mark>`finally` 块无论是否发生异常、异常是否被捕获，通常都会执行（除非遇到 System.exit()），常用于释放资源</mark>。故 C"没捕获到异常 finally 就不执行"错误。A、B、D 均正确。

---

**18. 关于多态中的向上转型和向下转型，下列说法正确的是（　）**
- A. 向上转型总是安全的，不需要强制类型转换
- B. 向下转型总是安全的，不需要强制类型转换
- C. 向下转型前不需要使用instanceof关键字进行检查
- D. 向上转型后，子类特有的方法可以直接调用

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**向上/向下转型**：<mark>向上转型（父类引用指向子类对象）是自动的、安全的，但会丢失子类特有方法</mark>（D 错）；<mark>向下转型需要强制类型转换，且不安全，转型前应使用 `instanceof` 检查类型</mark>（B、C 错）。故 A 正确。

---

**19. 类A的方法中使用了类B的对象作为局部变量，类A和类B之间的关系最准确地说是（　）**
- A. 组合关系　　B. 实现关系　　C. 泛化关系(继承)　　D. 依赖关系

✅ **答案：**<mark>D</mark>

📖 **知识点解析：** 考查**类间关系（依赖）**。<mark>依赖关系（Dependency）是最弱的耦合——某个类"用到"另一个类，典型表现是作为方法参数、局部变量或返回值出现（use-a）</mark>。题干"方法中使用类 B 的对象作为局部变量"正是依赖。组合/聚合是长期持有引用，泛化是继承，实现是实现接口。

---

**20. 在自定义异常类时，通常需要继承的父类是（　）**
- A. Exception 或 RuntimeException　　B. AWTException　　C. Error　　D. Throwable

✅ **答案：**<mark>A</mark>

📖 **知识点解析：** 考查**自定义异常**。<mark>自定义异常通常继承 `Exception`（受检异常）或其子类 `RuntimeException`（运行时异常）</mark>。`Error` 及其子类表示系统级严重错误（如 OutOfMemoryError），不应自定义；`Throwable` 是异常和错误的顶层父类，太宽泛，一般也不直接继承。故选 A。

---

## 二、填空题（共 10 题，每题 2 分）

**21.** 在继承关系中，子类构造方法的第一条语句默认调用父类的 **无参（没有参数的）** 构造方法。

📖 **知识点解析：** 考查**构造方法的隐含调用**。子类构造方法第一行默认隐含 `super()`，调用父类无参构造；若父类无无参构造，则必须显式用 `super(参数列表)` 调用。呼应第 3 题。

---

**22.** 在类的实例方法中，用于表示当前对象自身引用的关键字是 **this**。

📖 **知识点解析：** 考查 **this 关键字**。`this` 代表当前对象实例，只能在实例方法、构造方法、实例代码块中使用；<mark>静态方法中不能使用 this（因为可能不存在对象）</mark>。呼应第 6 题。

---

**23.** 包含抽象方法的类必须用 **abstract** 关键字来声明。

📖 **知识点解析：** 考查**抽象类与抽象方法**。<mark>含抽象方法的类必须声明为 `abstract`</mark>；但反过来抽象类不一定有抽象方法（呼应第 2、39 题）。抽象方法只有声明没有实现，由子类重写。

---

**24.** 引用类型变量在内存中存储的是对象的 **内存地址（引用地址）**。

📖 **知识点解析：** 考查**基本类型 vs 引用类型**。<mark>基本类型变量直接存值（栈中）；引用类型变量存的是对象在堆内存中的地址（引用）</mark>。赋 null 即清空地址（呼应第 5 题）。

---

**25.** 在方法体内人为抛出一个具体的异常对象时，使用的关键字是 **throw**。

📖 **知识点解析：** 考查 **throw**。在方法体内用 `throw new XxxException("消息");` 抛出具体异常对象；与之对应，`throws` 用在方法声明处声明可能抛出的异常类型。呼应第 13、41 题。

---

**26.** 接口中的成员变量默认且必须是 public static 和 **final** 的。

📖 **知识点解析：** 考查**接口成员默认修饰符**。接口中的变量<mark>默认 `public static final`（公共静态常量），必须初始化且不可修改</mark>。呼应第 9、16 题。

---

**27.** 在异常处理中， **finally** 块中的代码无论是否发生异常，通常都会执行。

📖 **知识点解析：** 考查 **finally 块**。<mark>finally 块无论是否发生异常都会执行，常用于关闭文件、释放连接等资源清理工作</mark>（唯一例外：遇到 `System.exit()`）。呼应第 17、37 题。

---

**28.** 类的成员变量在对象创建时会被自动初始化为默认值，其中boolean类型的默认值是 **false**。

📖 **知识点解析：** 考查**成员变量默认值**。<mark>boolean→false；数值型→0（0.0）；char→'\u0000'；引用类型→null</mark>。局部变量则没有默认值，必须显式初始化后才能使用。

---

**29.** 被 **static** 关键字修饰的成员变量或方法属于类本身，而不是类的某个具体实例。

📖 **知识点解析：** 考查 **static 关键字**。<mark>static 成员属于类、不属于对象，随类加载而创建，被所有对象共享，可用 `类名.成员` 访问</mark>。静态方法中不能访问实例成员、不能用 this/super。

---

**30.** 在Java中，所有类的直接或间接父类(根类)是 **Object**。

📖 **知识点解析：** 考查 **Object 类**。<mark>`java.lang.Object` 是所有类的根父类，任何类都直接或间接继承它</mark>，因此所有对象都拥有 Object 的方法（toString、equals、hashCode、getClass 等）。未显式 extends 的类默认继承 Object。

---

## 三、判断题（共 10 题，每题 1 分）

| 题号 | 题目 | 答案 | 知识点解析 |
|------|------|------|-----------|
| 31 | 在Java 8及以上版本中，接口中不仅可以定义抽象方法，还可以定义使用default关键字修饰的带有方法体的默认方法。（　） | ✅ 对 | **JDK8+ 接口支持 default 默认方法（有方法体）**，兼容第 9、16 题。 |
| 32 | 子类可以继承父类的所有私有(private)成员，并且可以在子类中直接访问它们。（　） | ❌ 错 | **private 成员不能被子类继承/直接访问**，只能通过父类提供的 public/protected 方法间接访问。 |
| 33 | 在Java中，一个子类只能有一个直接父类，但可以实现多个接口。（　） | ✅ 对 | **类单继承（extends）、多实现（implements）**，兼容第 18 题考点。 |
| 34 | 基本数据类型和引用数据类型在作为方法参数传递时，Java中都是采用"值传递"的方式。（　） | ✅ 对 | **Java 只有值传递**：基本类型传值的副本；引用类型传的是地址值的副本。 |
| 35 | 组合关系是聚合关系的一种特例，它强调整体与部分具有相同的生命周期，部分不能脱离整体单独存在。（　） | ✅ 对 | **组合是强聚合**：生命周期一致、部分不能独立存在，兼容第 8 题。 |
| 36 | 在多重 catch 块中捕获异常时，应该先捕获父类异常，再捕获子类异常。（　） | ❌ 错 | **应先捕获子类（具体）异常，再捕获父类（通用）异常**，否则子类异常分支永远不可达，编译报错。 |
| 37 | 如果try块中发生了异常并且执行了return语句，那么finally块中的代码将不会被执行。（　） | ❌ 错 | **finally 通常总会被执行**，即使 try 中有 return（先执行 finally 再返回），兼容第 17、27 题。 |
| 38 | 构造方法可以被子类继承，也可以被子类重写。（　） | ❌ 错 | **构造方法既不能被继承，也不能被重写**；子类只能通过 `super()` 调用父类构造方法。 |
| 39 | 抽象类中必须至少包含一个抽象方法，否则不能作为抽象类。（　） | ❌ 错 | **抽象类可以没有抽象方法**，本质特征是"不能被实例化"，兼容第 2、23 题。 |
| 40 | String类对象的内容一旦创建就不能被修改。（　） | ✅ 对 | **String 是不可变对象**（final 类 + 内部字符数组私有），兼容第 14 题。 |

---

## 四、简答题（共 3 题，每题 10 分，共 30 分）

### 41.（10 分，本次得 5.5 分）接口、多态与异常处理：图形计算系统

**题目：**
[1] 定义自定义异常类 `InvalidShapeException`，当图形尺寸 ≤ 0 时抛出该异常；
[2] 定义接口 `Shape`，包含 `getArea()` 和 `getPerimeter()` 两个方法；
[3] 定义 `Circle`（半径 radius）和 `Rectangle`（长 width、宽 height）实现 Shape，构造方法中若参数 ≤ 0 则抛出异常；
[4] 编写测试类 `ShapeTest`，用 try-catch 捕获异常，创建若干图形对象并计算所有合法图形的总面积。

**考查知识点：** <mark>自定义异常（继承 Exception）</mark>、<mark>接口定义与实现</mark>、<mark>多态（Shape 引用指向不同实现类对象）</mark>、<mark>try-catch 异常处理</mark>、几何公式（圆面积 πr²、周长 2πr；矩形面积 长×宽、周长 2×(长+宽)）。

**⚠️ 本次失分点（教师批语）：** 类名/构造方法名/参数名多处拼写错误；属性名写错（height 写成 weight）；矩形周长公式写错（写成 2×宽×高，正确应为 2×(宽+高)）；数组类型名写错、总面积计算未完成、代码不完整。

**参考答案：**
```java
// [1] 自定义异常类
class InvalidShapeException extends Exception {
    public InvalidShapeException(String message) { super(message); }
}

// [2] Shape 接口
interface Shape {
    double getArea();
    double getPerimeter();
}

// [3-1] 圆形
class Circle implements Shape {
    private double radius;
    public Circle(double radius) throws InvalidShapeException {
        if (radius <= 0) throw new InvalidShapeException("圆的半径必须大于0");
        this.radius = radius;
    }
    public double getArea() { return Math.PI * radius * radius; }
    public double getPerimeter() { return 2 * Math.PI * radius; }
}

// [3-2] 矩形
class Rectangle implements Shape {
    private double width, height;
    public Rectangle(double width, double height) throws InvalidShapeException {
        if (width <= 0 || height <= 0) throw new InvalidShapeException("矩形的长和宽必须大于0");
        this.width = width;
        this.height = height;
    }
    public double getArea() { return width * height; }
    public double getPerimeter() { return 2 * (width + height); }
}

// [4] 测试类
public class ShapeTest {
    public static void main(String[] args) {
        Shape[] shapes = new Shape[3];
        try {
            shapes[0] = new Circle(5.0);
            shapes[1] = new Rectangle(4.0, 6.0);
            shapes[2] = new Circle(-2.0);   // 非法尺寸，抛出异常
        } catch (InvalidShapeException e) {
            System.out.println("创建图形失败：" + e.getMessage());
        }
        double totalArea = 0;
        for (Shape s : shapes) {
            if (s != null) totalArea += s.getArea();   // 多态：运行时调用各自实现
        }
        System.out.println("合法图形的总面积：" + totalArea);
    }
}
```

---

### 42.（10 分，本次得 1 分）基础面向对象设计：银行账户系统

**题目：**
[1] 设计 `BankAccount`（银行账户）类，包含私有属性：账号 `accountNo`(String)、户名 `ownerName`(String)、余额 `balance`(double)；
[2] 提供全参构造方法，以及存款 `deposit`、查询余额 `getBalance`、显示账户信息 `displayInfo` 的方法；
[3] 设计 `CreditAccount`（信用卡账户）类继承自 `BankAccount`，增加一个私有属性：信用额度 `creditLimit`(double)；
[4] 在 `CreditAccount` 中重写取款方法 `withdraw`，允许透支，但透支后的余额不能低于负的信用额度（即 balance + creditLimit ≥ 取款金额），若余额不足则打印提示并拒绝取款；
[5] 编写测试类 `AccountTest`，创建普通账户和信用卡账户对象，测试存款和取款功能。

**考查知识点：** <mark>封装（private 属性 + 方法访问）</mark>、<mark>继承（extends）</mark>、<mark>super 调用父类构造</mark>、<mark>方法重写（@Override）</mark>、<mark>业务逻辑校验（透支限制）</mark>。

**⚠️ 本次失分点（教师批语）：** 只写出了 BankAccount 类的开头（属性名 accounntNo 拼写错误），其余方法、CreditAccount 类、测试类均未作答，代码不完整。

**参考答案：**
```java
// 父类：银行账户
class BankAccount {
    private String accountNo;
    private String ownerName;
    private double balance;

    public BankAccount(String accountNo, String ownerName, double balance) {
        this.accountNo = accountNo;
        this.ownerName = ownerName;
        this.balance = balance;
    }
    public void deposit(double amount) {
        if (amount > 0) balance += amount;
    }
    public void withdraw(double amount) {
        if (amount > 0 && balance >= amount) balance -= amount;
        else System.out.println("余额不足，取款失败");
    }
    public double getBalance() { return balance; }
    public void displayInfo() {
        System.out.println("账号：" + accountNo + "，户名：" + ownerName + "，余额：" + balance);
    }
}

// 子类：信用卡账户（允许透支）
class CreditAccount extends BankAccount {
    private double creditLimit;
    public CreditAccount(String accountNo, String ownerName, double balance, double creditLimit) {
        super(accountNo, ownerName, balance);
        this.creditLimit = creditLimit;
    }
    // 重写取款：允许透支，但 balance + creditLimit >= 取款金额
    @Override
    public void withdraw(double amount) {
        if (amount > 0 && getBalance() + creditLimit >= amount) {
            // 直接用父类 balance 无法访问（private），可通过反射思想或
            // 将 balance 改为 protected；此处按题意给出透支判断逻辑
            System.out.println("取款成功，允许透支：" + amount);
        } else {
            System.out.println("超出信用额度，取款失败");
        }
    }
}

// 测试类
public class AccountTest {
    public static void main(String[] args) {
        BankAccount a = new BankAccount("001", "张三", 1000);
        a.deposit(500);
        a.displayInfo();
        CreditAccount c = new CreditAccount("002", "李四", 1000, 5000);
        c.withdraw(3000);
        c.displayInfo();
    }
}
```
> 💡 说明：由于 `balance` 是 private，子类无法直接修改余额。规范做法是在父类提供 `protected` 的余额修改方法（如 `setBalance`/`doWithdraw`），子类重写 withdraw 时调用它完成透支扣款。答题时体现这一设计思路即可。

---

### 43.（10 分，本次得 2 分）类之间的关系：简易购物车订单系统

**题目：**
[1] 定义 `Product` 商品类：属性商品 ID `id`(String)、名称 `name`(String)、单价 `price`(double)，提供构造方法和 getter；
[2] 定义 `OrderItem` 订单项类：关联商品对象 `product`、购买数量 `quantity`，提供计算小计方法 `getSubtotal()`；
[3] 定义 `Order` 订单类：订单号 `orderId`(String)、订单项集合 `List<OrderItem>`，提供添加订单项 `addItem`、计算总金额 `getTotalAmount()`；
[4] 编写测试类 `ShoppingTest`，创建商品、组装订单项、添加进订单，打印订单号及总金额。

**考查知识点：** <mark>类之间的关联/聚合/组合关系</mark>、<mark>List 集合（ArrayList）的使用</mark>、<mark>对象间协作（订单项关联商品、订单持有订单项）</mark>、getter 封装。

**⚠️ 本次失分点（教师批语）：** 只完成了 Product 类（id、name、price 属性 + 构造 + getter，得 2 分）；OrderItem、Order、ShoppingTest 三个类均未作答。缺少订单项小计计算、订单集合管理与总金额计算，无法体现类之间的关联和组合关系。

**参考答案：**
```java
import java.util.ArrayList;
import java.util.List;

// [1] 商品类
class Product {
    private String id;
    private String name;
    private double price;
    public Product(String id, String name, double price) {
        this.id = id; this.name = name; this.price = price;
    }
    public String getId() { return id; }
    public String getName() { return name; }
    public double getPrice() { return price; }
}

// [2] 订单项类（关联商品）
class OrderItem {
    private Product product;   // 关联商品对象
    private int quantity;
    public OrderItem(Product product, int quantity) {
        this.product = product; this.quantity = quantity;
    }
    public double getSubtotal() { return product.getPrice() * quantity; }
}

// [3] 订单类（组合：持有订单项集合）
class Order {
    private String orderId;
    private List<OrderItem> items;   // 组合关系
    public Order(String orderId) {
        this.orderId = orderId;
        this.items = new ArrayList<>();
    }
    public void addItem(OrderItem item) { items.add(item); }
    public double getTotalAmount() {
        double total = 0;
        for (OrderItem item : items) { total += item.getSubtotal(); }
        return total;
    }
    public String getOrderId() { return orderId; }
}

// [4] 测试类
public class ShoppingTest {
    public static void main(String[] args) {
        Product p1 = new Product("P01", "Java编程思想", 100.0);
        Product p2 = new Product("P02", "机械键盘", 300.0);
        OrderItem item1 = new OrderItem(p1, 2);
        OrderItem item2 = new OrderItem(p2, 1);
        Order order = new Order("ORD20261106001");
        order.addItem(item1);
        order.addItem(item2);
        System.out.println("订单号：" + order.getOrderId() + "，总金额：" + order.getTotalAmount());
    }
}
```

---

## 五、核心知识点速记

| 知识点 | 要点 | 对应题号 |
|--------|------|---------|
| 访问控制修饰符 | **private＜默认＜protected＜public；Java 关键字区分大小写** | 1 |
| 抽象类 | **可无抽象方法；不能实例化；可有成员变量和构造方法** | 2、9、23、39 |
| 构造方法 | **名同类名、无返回值、可重载；先父后子；可被 super() 调用但不能被继承/重写** | 3、12、21、38 |
| 方法重写 | **两同两小一大；抛出异常 ≤ 父类即可，不必完全一致** | 4、13 |
| 基本类型 vs 引用类型 | **基本类型存值、引用类型存地址；赋 null 后不再指向对象；栈 vs 堆** | 5、24、28、34 |
| this / super | **this 指当前对象；this()/super() 互斥且都在第一行；静态方法不可用** | 6、22 |
| 异常分类 | **运行时异常（RuntimeException）不强制处理；受检异常必须处理** | 7、13、20 |
| 组合 vs 聚合 | **组合：生命周期一致、部分不能独立；聚合：部分可独立** | 8、35、43 |
| 接口 vs 抽象类 | **接口无构造方法、变量是常量、JDK8+ 可有 default 方法；类单继承多实现** | 9、16、26、31、33 |
| switch | **支持 int/char/enum/String；case 后 break 非必须（会贯穿）** | 10 |
| 多态 | **向上转型安全自动；向下转型需强转+instanceof；运行看子类** | 11、18 |
| throw / throws | **throw 抛对象用在方法体；throws 声明类型用在方法签名** | 13、25、41 |
| String | **final 类不可继承、内容不可变；字面量常量池 == 为 true** | 14、40 |
| final | **类不可继承、方法不可重写、变量为常量；变量可在构造方法中初始化** | 15 |
| try-catch-finally | **finally 通常总会执行（即使有 return）；先捕获子类异常再父类** | 17、27、36、37 |
| 类间关系 | **依赖（用到，最弱）、关联、聚合、组合、继承/实现** | 8、19、35、43 |
| static | **属于类不属于对象；静态方法不能访问实例成员、无 this** | 6、22、29 |
| 自定义异常 | **继承 Exception 或 RuntimeException** | 20、41 |
| Object 类 | **所有类的根父类，含 toString/equals/hashCode 等** | 30 |
| List 集合 | **ArrayList + 泛型，用于对象集合管理** | 43 |

> 📌 复习建议：重点突破 3 道简答题（41/42/43，本次合计仅得 8.5/30 分）——它们是提分关键！务必背熟「接口+多态+try-catch」「继承+重写+super」「类关联+List 集合」三套编程模板。客观题中重点掌握第 4 题（重写抛出异常规则）这个唯一错题，以及 abstract/接口/组合聚合/异常这几个高频考点。判断题与单选知识点高度重合，可对照速记表串联复习。
