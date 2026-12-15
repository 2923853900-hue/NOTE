# Java 期末考试复习资料

> 来源：阶段性测试试卷-1D（超星学习通）
> 题量：43 题 ｜ 满分：100 分 ｜ 考试时间：2026-12-02 19:00–20:40
> 题型：单选题 20 题（40 分）+ 填空题 10 题（20 分）+ 判断题 10 题（10 分）+ 简答题 3 题（30 分）
> 说明：以下答案均为<mark>正确答案</mark>，标注「⚠️ 易错」的为本次作答中做错的题目，需重点复习。每道题后附「知识点解析」，<mark>荧光高亮部分为核心考点</mark>。

---

## 一、单选题（共 20 题，每题 2 分）

**1. 关于多态，下列说法正确的是（　）**
- A. 父类引用不能指向子类对象
- B. 父类引用指向子类对象时，调用重写方法体现多态
- C. 多态要求方法名不同
- D. 静态方法可以实现运行时多态

✅ **答案：**<mark>B</mark>

📖 **知识点解析：** 考查<mark>多态（Polymorphism）</mark>。多态成立的三个必要条件：① 有继承（或实现）关系；② 子类重写父类方法；③ <mark>父类引用指向子类对象（向上转型，如 `Animal a = new Dog();`）</mark>。此时调用被重写的方法，运行时会动态绑定到子类的实现，这就是<mark>运行时多态（动态绑定）</mark>。
- A 错：父类引用<mark>可以</mark>指向子类对象；
- C 错：多态（重写）要求方法名、参数列表<mark>相同</mark>；
- D 错：<mark>静态方法是编译期绑定，不参与运行时多态</mark>。

---

**2. 关于 static 成员，下列说法正确的是（　）**
- A. 静态方法中可以直接访问本类的非静态成员变量
- B. 静态成员属于对象，不属于类
- C. 静态方法中不能直接访问实例成员
- D. 静态方法必须通过对象调用

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查 <mark>static 关键字</mark>。被 `static` 修饰的成员<mark>属于类、不属于某个对象</mark>，在类加载时创建，被所有对象共享，可用 `类名.成员` 直接访问。由于静态方法执行时可能还没有任何对象，因此<mark>静态方法中不能直接访问非静态（实例）成员，也不能使用 this / super</mark>（它们依附于具体对象）。
- A 错：静态方法<mark>不能</mark>直接访问实例成员；
- B 错：说反了，静态成员<mark>属于类</mark>；
- D 错：静态方法用<mark>类名调用即可，不需要对象</mark>。

---

**3. 一个类的方法参数中使用了另一个类的对象，这种关系通常称为（　）**
- A. 继承　　B. 实现　　C. 依赖　　D. 组合

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查<mark>类与类之间的关系</mark>。按耦合度由弱到强：
- <mark>依赖（Dependency）：最弱，方法"用到"另一个类</mark>（作参数、局部变量），"use-a"；
- <mark>关联（Association）</mark>：长期持有对方引用，"has-a"；
- <mark>聚合（Aggregation）</mark>：整体-部分，部分<mark>可</mark>独立存在；
- <mark>组合（Composition）</mark>：整体-部分，部分<mark>不可</mark>独立存在；
- <mark>继承/实现</mark>："is-a"。

题干只是"方法参数中使用"，属于最弱的<mark>依赖</mark>。

---

**4. 关于 break 和 continue，下列说法正确的是（　）**
- A. break 只能用于循环中
- B. continue 会结束整个循环
- C. continue 结束本次循环，进入下一次循环
- D. break 和 continue 作用完全相同

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查<mark>循环控制语句</mark>。<mark>`break` 跳出当前整个循环或 switch；`continue` 跳过本次循环剩余语句，直接进入下一次迭代</mark>。
- A 错：break <mark>还能用于 switch</mark>；
- B 错：<mark>结束整个循环的是 break</mark>；
- D 错：二者作用<mark>不同</mark>。

---

**5. 类初始化时，下列顺序正确的是（　）**
- A. 父类构造方法 → 子类构造方法 → 父类静态代码块 → 子类静态代码块
- B. 父类静态代码块 → 子类静态代码块 → 父类构造方法 → 子类构造方法
- C. 子类静态代码块 → 父类静态代码块 → 子类构造方法 → 父类构造方法
- D. 父类构造方法 → 父类静态代码块 → 子类构造方法 → 子类静态代码块

✅ **答案：**<mark>B</mark>

📖 **知识点解析：** 考查<mark>类初始化顺序</mark>。核心原则：<mark>静态优先于实例，父类优先于子类</mark>。完整顺序：① 父类静态块（只一次）→ ② 子类静态块 → ③ 父类实例成员/实例块 → ④ 父类构造方法 → ⑤ 子类实例成员/实例块 → ⑥ 子类构造方法。故 B 正确。

---

**6. 接口中的抽象方法默认修饰符是（　）**
- A. private abstract　B. protected abstract　C. public abstract　D. public static

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查<mark>接口的默认修饰符</mark>。接口中的方法默认是 <mark>`public abstract`</mark>（公共抽象方法），实现类必须显式用 `public` 重写；接口中的变量默认是 <mark>`public static final`（常量）</mark>。
- A/B 错：接口抽象方法<mark>不能是 private/protected</mark>；
- D 错：<mark>static 方法必须有方法体，不是抽象方法</mark>。

---

**7. 子类构造方法中调用父类构造方法应使用（　）**
- A. this()　　B. super()　　C. parent()　　D. base()

✅ **答案：**<mark>B</mark>

📖 **知识点解析：** 考查 <mark>super 关键字</mark>。子类构造方法<mark>第一行默认隐含 `super()`</mark> 调用父类无参构造；显式调用父类带参构造用 <mark>`super(参数列表)`</mark>。`this()` 用于调用<mark>本类</mark>的其他构造方法。Java 中<mark>没有 parent、base 关键字</mark>。

---

**8. 下列赋值语句中，编译会出错的是（　）**
- A. `int a = 10;`　　B. `double d = 10;`　　C. `float f = 10.0;`　　D. `long l = 10;`

✅ **答案：**<mark>C</mark>（10.0 是 double 字面量，赋给 float 需加 f 或强制转换）

📖 **知识点解析：** 考查<mark>数据类型与字面量、自动类型转换</mark>。带小数的字面量（如 `10.0`）<mark>默认是 double 类型</mark>，赋给 float 属于窄化转换，<mark>编译报错</mark>。改正：<mark>`float f = 10.0f;` 或 `float f = (float)10.0;`</mark>。整型字面量 `10` 可自动宽化赋给 double/long，均合法。

---

**9. ⚠️ 易错：Java 中 switch 语句不支持下列哪种类型？（　）**
- A. int　　B. char　　C. String　　D. Double

✅ **正确答案：**<mark>D</mark>（本次错选 C。switch 支持 int/char/String/枚举，不支持 Double）

📖 **知识点解析：** 考查 <mark>switch 支持的数据类型</mark>。switch 支持 <mark>byte、short、char、int 及其包装类、String（JDK 1.7 起）、枚举 enum</mark>；<mark>不支持 long、float、double</mark>。故选 D（Double 是 double 的包装类）。<mark>易错点：String 是支持的，别误选 C</mark>。

---

**10. ⚠️ 易错：下列 for 循环共执行多少次？`for(int i = 0; i < 5; i += 2)`（　）**
- A. 2 次　　B. 3 次　　C. 4 次　　D. 5 次

✅ **正确答案：**<mark>B</mark>（本次错选 C。i=0,2,4 共 3 次）

📖 **知识点解析：** 考查<mark>for 循环执行次数</mark>。推演：i=0（第 1 次）→ i=2（第 2 次）→ i=4（第 3 次）→ i=6 退出，<mark>共 3 次</mark>。<mark>易错点：步长是 `i += 2`（每次 +2），不是 +1</mark>。

---

**11. 关于构造方法，下列说法正确的是（　）**
- A. 构造方法必须有返回值类型
- B. 构造方法名可以与类名不同
- C. 构造方法名必须与类名相同，且没有返回值类型
- D. 一个类只能有一个构造方法

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查<mark>构造方法（Constructor）</mark>特点：① <mark>方法名必须与类名相同</mark>；② <mark>没有返回值类型（连 void 都不能写）</mark>；③ new 对象时自动调用；④ <mark>可重载，一个类可有多个构造方法</mark>。故 C 正确。

---

**12. ⚠️ 易错：关于 Java 中的继承和接口，下列说法正确的是（　）**
- A. 一个类可以继承多个类
- B. 一个类可以实现多个接口
- C. 接口可以继承多个类
- D. 接口不能继承接口

✅ **正确答案：**<mark>B</mark>（本次错选 C。类单继承、多实现；接口可多继承接口，但不能继承类）

📖 **知识点解析：** 考查<mark>继承与接口的规则</mark>：
- 类：<mark>单继承</mark>（只能 extends 一个父类）、<mark>多实现</mark>（可 implements 多个接口）→ B 正确、A 错；
- 接口：<mark>只能继承接口且可多继承</mark>（`interface C extends A, B`），<mark>不能继承类</mark> → C 错、D 错。

---

**13. 如果两个类之间是"整体-部分"关系，且部分不能脱离整体独立存在，这种关系称为（　）**
- A. 依赖　　B. 关联　　C. 聚合　　D. 组合

✅ **答案：**<mark>D</mark>（组合：部分不能脱离整体；聚合：部分可独立存在）

📖 **知识点解析：** 考查<mark>组合 vs 聚合</mark>（都是 has-a，区别在生命周期）：
- <mark>组合（Composition）：强拥有，部分与整体同生共死，不能脱离整体独立存在</mark>。如"人"与"心脏"；
- <mark>聚合（Aggregation）：弱拥有，部分可以脱离整体独立存在</mark>。如"班级"与"学生"。

题干"部分不能脱离整体"→ <mark>组合</mark>（第 22 题"部分可独立存在"→ 聚合，对比记忆）。

---

**14. 表达式 `5 / 2` 的结果是（　）**
- A. 2.5　　B. 2　　C. 3　　D. 2.0

✅ **答案：**<mark>B</mark>（整数相除取整）

📖 **知识点解析：** 考查<mark>整数除法</mark>。`/` 两边都是整数时执行<mark>整数除法，直接截断小数取整</mark>，5 / 2 = 2。要得到 2.5 需写成 <mark>`5.0 / 2` 或 `5 / 2.0`</mark>。

---

**15. this 关键字不能出现在下列哪种方法中？（　）**
- A. 实例方法　B. 构造方法　C. 静态方法　D. 普通成员方法

✅ **答案：**<mark>C</mark>（静态方法中没有 this）

📖 **知识点解析：** 考查 <mark>this 关键字</mark>。`this` 代表<mark>当前对象实例</mark>，只能在实例方法、构造方法、实例代码块中使用。<mark>静态方法属于类，执行时可能不存在任何对象，因此不能使用 this 和 super</mark>。故选 C。

---

**16. 关于抽象类，下列说法正确的是（　）**
- A. 抽象类必须包含抽象方法
- B. 抽象类可以直接实例化
- C. 抽象类可以没有抽象方法
- D. 抽象类不能有构造方法

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查<mark>抽象类（abstract class）</mark>：
- 用 `abstract` 修饰，<mark>不能被实例化（不能 new）</mark>；
- <mark>可以没有抽象方法</mark>（此时主要作用是限制被继承）→ C 正确、A 错；
- <mark>可以有构造方法，供子类调用（super）</mark> → D 错；
- 反之，<mark>含抽象方法的类必须声明为抽象类</mark>。

---

**17. 判断方法重载的依据是（　）**
- A. 方法名相同，返回值类型不同
- B. 方法名相同，参数列表不同
- C. 方法名不同，参数列表相同
- D. 方法名相同，方法体不同

✅ **答案：**<mark>B</mark>（重载看方法名 + 参数列表，与返回值无关）

📖 **知识点解析：** 考查<mark>方法重载（Overload）</mark>。同一类中，多个方法<mark>方法名相同、参数列表不同</mark>（个数、类型或顺序不同）。<mark>与返回值类型、访问修饰符、方法体无关</mark>——仅返回值不同不能构成重载，编译报错。故选 B。

---

**18. 下列选项中，不属于 Java 基本数据类型的是（　）**
- A. boolean　　B. char　　C. String　　D. double

✅ **答案：**<mark>C</mark>（String 是引用类型）

📖 **知识点解析：** 考查<mark>基本数据类型 vs 引用类型</mark>。Java 有 <mark>8 种基本类型</mark>：byte、short、int、long、float、double、char、boolean；其余都是<mark>引用类型</mark>（类、接口、数组）。<mark>`String` 是类（引用类型），不是基本类型</mark>，故选 C。

---

**19. 下列 Java 基本数据类型中，占用 4 个字节的是（　）**
- A. byte　　B. short　　C. int　　D. Long

✅ **答案：**<mark>C</mark>

📖 **知识点解析：** 考查<mark>基本类型占用字节数</mark>：byte 1、short 2、<mark>int 4</mark>、long 8、float 4、double 8、char 2、boolean 1 位（按 1 字节处理）。故选 C。（另：D 写作 Long 是包装类，不是基本类型。）

---

**20. 关于方法重写，下列说法正确的是（　）**
- A. 子类重写方法的访问权限可以比父类更严格
- B. 私有方法可以被重写
- C. 静态方法可以重写为实例方法
- D. 子类重写方法的访问权限不能比父类更严格

✅ **答案：**<mark>D</mark>

📖 **知识点解析：** 考查<mark>方法重写（Override）——"两同两小一大"规则</mark>：
- <mark>两同：方法名、参数列表相同</mark>；
- <mark>两小：子类返回值类型 ≤ 父类、抛出异常 ≤ 父类</mark>；
- <mark>一大：子类访问权限 ≥ 父类（不能更严格）</mark> → D 正确、A 错；
- <mark>private 方法不可被重写</mark>（对子类不可见）→ B 错；
- <mark>static 方法不能被重写（只能被隐藏）</mark> → C 错。

---

## 二、填空题（共 10 题，每题 2 分）

**21.** 如果一个类包含抽象方法，则该类必须声明为 <mark>抽象（abstract）</mark> 类。

📖 **知识点解析：** 考查<mark>抽象类与抽象方法的关系</mark>。<mark>含抽象方法的类必须声明为 `abstract`</mark>；但反过来<mark>抽象类不一定有抽象方法</mark>（呼应第 16、37 题）。抽象方法只有声明没有实现，由子类重写。

---

**22.** 类与类之间"整体-部分"关系，且部分可以独立于整体存在，这种关系称为 <mark>聚合（聚集）</mark> 关系。

📖 **知识点解析：** 考查<mark>聚合 vs 组合</mark>。部分<mark>可独立存在 → 聚合（弱）</mark>；部分<mark>不可独立存在 → 组合（强，见第 13 题）</mark>。二者代码上都体现为"整体类持有部分类的引用"，区别在<mark>生命周期耦合度</mark>。

---

**23.** 在 switch 语句中，用于跳出 switch 结构的语句是 <mark>break</mark>。

📖 **知识点解析：** 考查 <mark>switch 与 break</mark>。每个 case 分支执行完通常用 `break` 跳出，否则会发生<mark>case 贯穿（穿透）——继续执行下一个 case</mark>（呼应第 38 题）。

---

**24.** Java 的基本数据类型共有 <mark>8</mark> 种。

📖 **知识点解析：** 考查<mark>基本类型分类</mark>。8 种 = <mark>数值型 6 种</mark>（byte/short/int/long + float/double）+ <mark>字符型 char</mark> + <mark>布尔型 boolean</mark>。口诀："byte short int long，float double char boolean"。

---

**25.** 面向对象的三大基本特征是封装、继承和 <mark>多态</mark>。

📖 **知识点解析：** 考查<mark>面向对象三大特征</mark>：
- <mark>封装</mark>：隐藏内部细节，通过 public 方法访问（private 属性 + getter/setter，见第 43 题）；
- <mark>继承</mark>：代码复用，父类→子类（extends）；
- <mark>多态</mark>：同一操作作用于不同对象有不同表现（见第 1 题）。

---

**26.** 子类继承父类使用关键字 <mark>extends</mark>。

📖 **知识点解析：** 考查<mark>继承关键字</mark>。`class 子类 extends 父类`，<mark>Java 类只支持单继承（一个直接父类）</mark>。对比实现接口用 `implements`（第 27 题）。

---

**27.** 类实现接口使用关键字 <mark>implements</mark>。

📖 **知识点解析：** 考查<mark>接口实现关键字</mark>。`class 类名 implements 接口1, 接口2`，<mark>一个类可同时实现多个接口</mark>（呼应第 12 题）。<mark>实现接口必须重写其中所有抽象方法（除非该类是抽象类）</mark>。

---

**28.** 表达式 `(int) 3.9` 的值是 <mark>3</mark>。

📖 **知识点解析：** 考查<mark>强制类型转换（窄化转换）</mark>。`(int)` 强制转换<mark>直接截断小数部分，不是四舍五入</mark>，所以 3.9 → 3。对比第 14 题整数除法，都是"<mark>截断</mark>"语义。

---

**29.** 在 Java 中，创建对象使用的关键字是 <mark>new</mark>。

📖 **知识点解析：** 考查<mark>对象创建</mark>。`类名 对象名 = new 类名(参数);`——`new` 会<mark>在堆内存分配空间、调用构造方法、返回对象引用</mark>。

---

**30.** 接口中的常量隐式具有 public static 和 <mark>final</mark> 修饰符。

📖 **知识点解析：** 考查<mark>接口成员默认修饰符</mark>。接口中变量<mark>默认 `public static final`（公共静态常量），必须初始化且不可修改</mark>。呼应第 6 题（接口方法默认 public abstract）。

---

## 三、判断题（共 10 题，每题 1 分）

| 题号 | 题目 | 答案 | 知识点解析 |
|------|------|------|-----------|
| 31 | 组合关系中，部分对象可以脱离整体对象独立存在。（　） | ❌ 错 | <mark>组合中部分不能脱离整体独立存在；能独立存在的是聚合</mark>。见第 13、22 题。 |
| 32 | 父类引用可以指向子类对象。（　） | ✅ 对 | <mark>向上转型，是多态的前提条件</mark>，如 `Animal a = new Dog();`。见第 1 题。 |
| 33 | 一个 Java 类可以有多个构造方法。（　） | ✅ 对 | <mark>构造方法可重载</mark>：可定义多个参数列表不同的构造方法。见第 11 题。 |
| 34 | Java 中 boolean 类型可以自动转换为 int 类型。（　） | ❌ 错 | <mark>boolean 只有 true/false，不参与任何数值转换</mark>（既不能自动也不能强制）。 |
| 35 | 静态方法中可以直接访问本类的非静态成员变量。（　） | ❌ 错 | <mark>静态方法不能直接访问实例成员</mark>，需先创建对象。见第 2、15 题。 |
| 36 | 一个接口可以继承多个接口。（　） | ✅ 对 | <mark>接口支持多继承</mark>（`interface C extends A, B`），但<mark>不能继承类</mark>。见第 12 题。 |
| 37 | 抽象类必须至少包含一个抽象方法。（　） | ❌ 错 | <mark>抽象类可以没有抽象方法，本质是"不能被实例化"</mark>。见第 16、21 题。 |
| 38 | switch 语句的每个 case 分支都必须使用 break，否则编译一定出错。（　） | ❌ 错 | <mark>break 可省略，不会编译出错</mark>，只是会<mark>继续执行后续 case（贯穿）</mark>。见第 23 题。 |
| 39 | Java 支持类的多继承，即一个类可以同时继承多个父类。（　） | ❌ 错 | <mark>Java 类只支持单继承</mark>，多继承能力通过"实现多个接口"弥补。见第 12 题。 |
| 40 | 方法重写时，子类方法的访问权限不能比父类方法更严格。（　） | ✅ 对 | <mark>重写权限规则：子类访问权限必须 ≥ 父类（"一大"）</mark>。见第 20 题。 |

---

## 四、简答题（共 3 题，共 30 分）

### 41.（6 分）输出 1~100 中能被 3 整除但不能被 5 整除的整数，并求其和

**考查知识点：** ① <mark>`for` 循环遍历区间</mark>；② <mark>取模运算符 `%` 判断整除</mark>；③ <mark>逻辑与 `&&` 组合多条件</mark>；④ <mark>累加求和</mark>；⑤ 输出语句。

**条件拆解：** `能被3整除` → `i % 3 == 0`；`不能被5整除` → `i % 5 != 0`；两者用 <mark>`&&`</mark> 连接。

**参考答案：**
```java
public class DivisibleDemo {
    public static void main(String[] args) {
        int sum = 0;
        for (int i = 1; i <= 100; i++) {
            if (i % 3 == 0 && i % 5 != 0) {
                System.out.print(i + " ");
                sum += i;
            }
        }
        System.out.println();
        System.out.println("满足条件的整数之和为：" + sum);
    }
}
```

---

### 42.（15 分）接口 + 抽象类 + 多态综合编程

**题目：** 定义接口 `Shape`（含 `area()`、`perimeter()` 方法）；抽象类 `AbstractShape` 实现 `Shape`（含 `name` 属性、构造方法、`getName()`、重写 `toString()`）；子类 `CircleAbstractShape`（半径 `radius`）和 `RectangleAbstractShape`（长 `length`、宽 `width`）实现 `area()` 和 `perimeter()`；编写测试类用 `Shape` 数组存放圆和矩形，利用多态输出名称、面积、周长（圆周率用 `Math.PI`）。

**考查知识点：**
- <mark>接口</mark>：定义规范（接口方法默认 `public abstract`）；
- <mark>抽象类</mark>：可含属性、构造方法和具体方法，但<mark>不能实例化</mark>；
- <mark>继承与 super</mark>：子类 `extends AbstractShape`，构造方法中 <mark>`super(name)` 调用父类构造</mark>；
- <mark>方法重写</mark>：子类重写 `area()`、`perimeter()`、`toString()`；
- <mark>多态（核心）</mark>：<mark>`Shape[] shapes` 存放不同子类对象，统一按接口类型调用，运行时动态绑定各自实现</mark>（呼应第 1、32 题）；
- <mark>几何公式（必背）</mark>：<mark>圆面积 πr²、周长 2πr；矩形面积 长×宽、周长 2×(长+宽)</mark>，`Math.PI` 为圆周率常量。

**参考答案：**
```java
// 接口
interface Shape {
    double area();       // 面积
    double perimeter();  // 周长
}

// 抽象类
abstract class AbstractShape implements Shape {
    private String name;
    public AbstractShape(String name) { this.name = name; }
    public String getName() { return name; }
    @Override
    public String toString() {
        return "名称：" + name
             + "，面积：" + area()
             + "，周长：" + perimeter();
    }
}

// 圆形子类
class CircleAbstractShape extends AbstractShape {
    private double radius;
    public CircleAbstractShape(String name, double radius) {
        super(name);
        this.radius = radius;
    }
    public double area() { return Math.PI * radius * radius; }
    public double perimeter() { return 2 * Math.PI * radius; }
}

// 矩形子类
class RectangleAbstractShape extends AbstractShape {
    private double length, width;
    public RectangleAbstractShape(String name, double length, double width) {
        super(name);
        this.length = length;
        this.width = width;
    }
    public double area() { return length * width; }
    public double perimeter() { return 2 * (length + width); }
}

// 测试类
public class ShapeTest {
    public static void main(String[] args) {
        Shape[] shapes = {
            new CircleAbstractShape("圆", 2.0),
            new RectangleAbstractShape("矩形", 3.0, 4.0)
        };
        for (Shape s : shapes) {
            System.out.println(s.toString());
        }
    }
}
```

---

### 43.（9 分）定义 Student 类

**题目：** 定义 Student 类，要求：① 私有属性 `name`(String)、`age`(int)、`score`(double)；② 无参构造和带参构造；③ getter/setter；④ `setAge` 要求年龄在 1~120 之间，否则设为 18；⑤ `setScore` 要求成绩在 0~100 之间，否则设为 0；⑥ 重写 `toString()` 返回学生信息；⑦ 编写测试类创建 Student 对象并输出信息。

**考查知识点：**
- <mark>封装（核心）</mark>：<mark>属性 `private`，通过 public 的 getter/setter 访问</mark>（三大特征之一，见第 25 题）；
- <mark>构造方法</mark>：无参 + 带参构造（重载，见第 11、33 题）、<mark>`this` 赋值</mark>（见第 15 题）；
- <mark>setter 数据校验</mark>：<mark>在 setter 中用 `if` 判断合法性，体现封装的保护作用</mark>；
- <mark>方法重写</mark>：`@Override toString()` 返回对象字符串表示；
- <mark>对象创建</mark>：<mark>`new` 创建对象</mark>（见第 29 题）。

**参考答案：**
```java
public class Student {
    private String name;
    private int age;
    private double score;

    public Student() {}

    public Student(String name, int age, double score) {
        this.name = name;
        setAge(age);
        setScore(score);
    }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public int getAge() { return age; }
    public void setAge(int age) {
        if (age >= 1 && age <= 120) {
            this.age = age;
        } else {
            this.age = 18;
        }
    }

    public double getScore() { return score; }
    public void setScore(double score) {
        if (score >= 0 && score <= 100) {
            this.score = score;
        } else {
            this.score = 0;
        }
    }

    @Override
    public String toString() {
        return "Student{name='" + name + "', age=" + age + ", score=" + score + "}";
    }
}

class TestStudent {
    public static void main(String[] args) {
        Student s1 = new Student("张三", 20, 88.5);
        System.out.println(s1);
        Student s2 = new Student("李四", 200, -10);
        System.out.println(s2);  // age=18, score=0
    }
}
```

---

## 五、核心知识点速记

| 知识点 | 要点 | 对应题号 |
|--------|------|---------|
| 面向对象三大特征 | 封装、继承、多态 | 1、25、43 |
| 多态 | <mark>父类引用指向子类对象；调用重写方法体现运行时多态；静态方法不参与</mark> | 1、32、42 |
| 继承 | <mark>类单继承（extends），多实现接口（implements）；接口可多继承接口</mark> | 7、12、26、27、39 |
| 组合 vs 聚合 | <mark>组合：部分不能脱离整体；聚合：部分可独立存在</mark> | 3、13、22、31 |
| 初始化顺序 | <mark>父类静态块 → 子类静态块 → 父类构造 → 子类构造</mark> | 5 |
| static | <mark>属于类不属于对象；静态方法不能直接访问实例成员，无 this</mark> | 2、15、35 |
| 抽象类 | <mark>可无抽象方法；不能实例化；可有构造方法；含抽象方法必须声明 abstract</mark> | 16、21、37 |
| 接口 | <mark>方法默认 public abstract；常量默认 public static final</mark> | 6、30 |
| 方法重载 | <mark>同名 + 参数列表不同，与返回值无关</mark> | 17、33 |
| 方法重写 | <mark>两同两小一大：子类权限不能更严格；private/static 不能被重写</mark> | 20、40 |
| 基本数据类型 | <mark>共 8 种：byte/short/int/long、float/double、char、boolean</mark> | 18、19、24、34 |
| 类型转换 | <mark>`float f=10.0` 编译错（需 10.0f）；int 相除取整；`(int)3.9` = 3</mark> | 8、14、28 |
| switch | <mark>支持 int/char/String/枚举，不支持 Double；case 可无 break（贯穿）</mark> | 9、23、38 |
| 循环 | <mark>`for(i=0;i<5;i+=2)` 执行 3 次；break 跳出、continue 跳过本次</mark> | 4、10 |
| 构造方法 | <mark>名同类名、无返回值、可重载、第一行隐含 super()</mark> | 11、33 |
| 依赖关系 | <mark>方法参数中使用其他类 → 依赖（最弱耦合）</mark> | 3 |
| 封装 | <mark>private 属性 + public getter/setter + 数据校验</mark> | 43 |

> 📌 复习建议：重点掌握第 9、10、12 题对应的易错知识点，以及第 42 题的「接口 + 抽象类 + 多态」综合编程模板（期末大题高频考点）。判断题与单选题知识点高度重合，可对照"核心知识点速记"表的对应题号串联复习。
