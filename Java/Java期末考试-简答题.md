# Java 期末考试 · 简答题专项（6 题）

> 📝 从《Java期末考试自测版.md》（86 题）中单独提取的全部 **6 道简答题**，题号与来源标注保持与原卷一致。

> 🙈 答案与解析仍以 Obsidian 原生 callout 折叠隐藏：先独立作答，答完点击「👁 点击查看答案与解析」展开核对。

> 🏷 每题标注来源（试卷编号 + 原题号），⚠️ 表示该题在原卷中曾做错或失分较多，是重点复习对象。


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
