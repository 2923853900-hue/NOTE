# Java 基本类型与引用类型

> Java 类型系统核心知识点整理 · 面向初学者

## 目录

- [一、总体分类](#一总体分类)
- [二、基本数据类型（8 种）](#二基本数据类型8-种)
- [三、引用数据类型](#三引用数据类型)
- [四、核心区别对比](#四核心区别对比)
- [五、内存中的存储差异](#五内存中的存储差异)
- [六、赋值与参数传递](#六赋值与参数传递)
- [七、`==` 与 `equals`](#七--与-equals)
- [八、装箱与拆箱](#八装箱与拆箱)
- [九、类型转换](#九类型转换)
- [十、完整可运行示例](#十完整可运行示例)
- [十一、常见易错点与高频考点](#十一常见易错点与高频考点)

---

## 一、总体分类

Java 的数据类型分为两大类：

```
数据类型
├── 基本类型（primitive）
│   ├── 数值型
│   │   ├── 整数：byte、short、int、long
│   │   └── 浮点：float、double
│   ├── 字符型：char
│   └── 布尔型：boolean
└── 引用类型（reference）
    ├── 类（class）        —— 如 String、Student
    ├── 接口（interface）  —— 如 List、Runnable
    ├── 数组（array）      —— 如 int[]、String[]
    ├── 枚举（enum）
    └── 注解（annotation）
```

> 一句话区分：**基本类型直接存值，引用类型存的是对象的地址（引用）**。

---

## 二、基本数据类型（8 种）

| 类型 | 占用空间 | 取值范围 | 默认值 | 包装类 |
|---|---|---|---|---|
| `byte` | 1 字节 | -128 ~ 127 | 0 | `Byte` |
| `short` | 2 字节 | -32768 ~ 32767 | 0 | `Short` |
| `int` | 4 字节 | 约 -21 亿 ~ 21 亿 | 0 | `Integer` |
| `long` | 8 字节 | 约 ±9.22×10¹⁸ | 0L | `Long` |
| `float` | 4 字节 | 约 ±3.4×10³⁸ | 0.0f | `Float` |
| `double` | 8 字节 | 约 ±1.7×10³⁰⁸ | 0.0 | `Double` |
| `char` | 2 字节 | 0 ~ 65535（Unicode 字符） | '\u0000' | `Character` |
| `boolean` | 1 位（实际常按 1 字节处理） | true / false | false | `Boolean` |

### 特点

1. **直接存值**，变量里就是数据本身，不是地址。
2. 不是对象，**没有方法**，不能调用 `.equals()` 之类的方法。
3. 声明后即有默认值（作为成员变量时；局部变量必须手动初始化才能用）。
4. 都有对应的**包装类**，用于泛型、集合等需要对象的场景。
5. `char` 用单引号表示单个字符：`char c = 'A';`；`String` 是引用类型，用双引号。

```java
int age = 20;              // 基本类型：直接存 20
double price = 9.99;
char grade = 'A';
boolean flag = true;

// 注意：局部变量不赋值就使用会编译报错
int x;                     // 未初始化
// System.out.println(x);  // 编译错误：变量 x 可能尚未初始化
```

---

## 三、引用数据类型

### 定义

引用类型变量保存的是**对象在堆内存中的地址**，通过地址间接访问对象。

```java
Student s = new Student("张三", 20);
// s 是引用（存在栈中），指向堆里 new 出来的 Student 对象
```

### 特点

1. 变量中存放的是**引用（地址）**，不是对象本身。
2. 默认值为 `null`（表示不指向任何对象）。
3. 可以是 `null`，调用其方法时可能抛 `NullPointerException`。
4. 赋值、传参时复制的是**引用地址**，多个变量可能指向同一个对象。
5. 包括：类、接口、数组、枚举、注解，以及包装类。

```java
String str = "hello";           // String 是引用类型
int[] arr = new int[5];         // 数组是引用类型
List<String> list = new ArrayList<>();  // 接口/类是引用类型
Student stu = null;             // 默认可赋 null
```

---

## 四、核心区别对比

| 对比项 | 基本类型 | 引用类型 |
|---|---|---|
| 存储内容 | 直接存值 | 存对象地址（引用） |
| 种类 | 8 种固定类型 | 类、接口、数组、枚举等，可自定义 |
| 默认值 | 各类型对应 0/false/'\u0000' | `null` |
| 是否为对象 | 否，无方法 | 是，可调用方法 |
| 内存位置 | 变量在栈，值直接在栈帧中 | 引用在栈，对象在堆 |
| 赋值/传参 | 复制值本身 | 复制引用地址 |
| `==` 比较 | 比较值是否相等 | 比较地址是否相同 |
| 能否为 null | 不能 | 能 |
| 包装类 | 有（用于对象化场景） | 本身就是对象 |

---

## 五、内存中的存储差异

```java
int a = 10;
Student s = new Student("张三", 20);
```

内存示意：

```
┌──────────── 栈（Stack）────────────┐      ┌──────────── 堆（Heap）────────────┐
│  a  = 10                          │      │                                   │
│  s  = 0x0012  ────────────────────┼─────►│  0x0012: Student 对象              │
│         (地址)                     │      │      name = "张三"                │
└───────────────────────────────────┘      │      age  = 20                    │
                                           └───────────────────────────────────┘
```

- 基本类型 `a`：变量里直接放着 `10`。
- 引用类型 `s`：变量里放的是地址 `0x0012`，对象实体在堆里。

### 赋值的区别

```java
int a = 10;
int b = a;        // 复制值：b 是独立的 10
b = 20;
System.out.println(a);   // 10，a 不受影响

Student s1 = new Student("张三");
Student s2 = s1;          // 复制引用：s1 和 s2 指向同一个对象
s2.setName("李四");
System.out.println(s1.getName());   // 李四！s1 看到的是同一个对象被改后的状态
```

---

## 六、赋值与参数传递

> Java 中**只有值传递**：传进去的是"值的副本"。区别在于这个"值"是数据本身还是引用地址。

### 基本类型传参：传值副本，方法内改动不影响外部

```java
public class Test {
    static void change(int x) {
        x = 100;                  // 只改了副本
    }

    public static void main(String[] args) {
        int num = 10;
        change(num);
        System.out.println(num);  // 10，没变
    }
}
```

### 引用类型传参：传地址副本，方法内可通过地址改对象内容

```java
class Student {
    String name;
    Student(String name) { this.name = name; }
}

public class Test {
    static void change(Student s) {
        s.name = "李四";          // 通过地址改对象内容，外部可见
        s = new Student("王五");  // 只改了引用的副本，不影响外部引用
    }

    public static void main(String[] args) {
        Student stu = new Student("张三");
        change(stu);
        System.out.println(stu.name);  // 李四（不是王五）
    }
}
```

要点：

- 改**对象内容** → 外部可见（因为指向同一对象）。
- 改**引用本身**（让它指向新对象） → 外部不可见（因为传的是地址副本）。

---

## 七、`==` 与 `equals`

### `==`

- 基本类型：比较**值**是否相等。
- 引用类型：比较**地址**是否相同（是不是同一个对象）。

### `equals`

- 是 `Object` 类的方法，默认比较地址（等同于 `==`）。
- `String`、`Integer` 等类**重写**了 `equals`，改为比较**内容**。

```java
int a = 10, b = 10;
System.out.println(a == b);          // true，基本类型比值

String s1 = new String("abc");
String s2 = new String("abc");
System.out.println(s1 == s2);        // false，两个不同对象，地址不同
System.out.println(s1.equals(s2));   // true，String 重写了 equals，比较内容

String s3 = "abc";
String s4 = "abc";
System.out.println(s3 == s4);        // true，字符串常量池，指向同一个对象
```

> 字符串常量池：直接写 `"abc"` 会复用常量池中的同一对象；`new String("abc")` 总会在堆里新建对象。

---

## 八、装箱与拆箱

- **装箱**：基本类型 → 包装类（`int` → `Integer`）
- **拆箱**：包装类 → 基本类型（`Integer` → `int`）

```java
int a = 10;
Integer boxed = a;        // 自动装箱
int b = boxed;            // 自动拆箱

// 底层等价于
Integer boxed2 = Integer.valueOf(a);
int b2 = boxed2.intValue();
```

### 为什么需要包装类

1. 泛型不支持基本类型：`List<int>` 错误，必须写 `List<Integer>`。
2. 集合框架只能存对象。
3. 需要表达 `null` 的场景（如数据库字段可空）。

### 缓存陷阱

```java
Integer i1 = 127;
Integer i2 = 127;
System.out.println(i1 == i2);   // true，命中缓存（-128~127）

Integer i3 = 128;
Integer i4 = 128;
System.out.println(i3 == i4);   // false，超出缓存范围，新建对象
System.out.println(i3.equals(i4)); // true，equals 比较值
```

> `Integer.valueOf()` 对 -128~127 做了缓存，范围外每次 new 新对象。**比较包装类内容必须用 `equals`**。

---

## 九、类型转换

### 自动类型转换（隐式，小 → 大）

```
byte → short → int → long → float → double
              char → int
```

```java
int a = 10;
long b = a;        // 自动转换
double c = b;      // 自动转换
```

### 强制类型转换（显式，大 → 小，可能丢失精度）

```java
double d = 9.99;
int n = (int) d;   // 9，小数部分被截断
```

### 注意事项

1. `boolean` 不能与其他类型转换。
2. `byte`、`short`、`char` 参与运算时会自动提升为 `int`。
3. 溢出现象：`int max = Integer.MAX_VALUE; max + 1;` 会变成 `Integer.MIN_VALUE`（不会报错）。

---

## 十、完整可运行示例

```java
class Student {
    String name;
    Student(String name) { this.name = name; }
}

public class TestType {
    public static void main(String[] args) {
        // ===== 基本类型：存值 =====
        int a = 10;
        int b = a;
        b = 20;
        System.out.println("基本类型赋值：a=" + a + ", b=" + b);   // a=10, b=20

        // ===== 引用类型：存地址 =====
        Student s1 = new Student("张三");
        Student s2 = s1;
        s2.name = "李四";
        System.out.println("引用类型赋值：s1.name=" + s1.name);     // 李四

        // ===== == 与 equals =====
        String x = new String("abc");
        String y = new String("abc");
        System.out.println("== : " + (x == y));             // false
        System.out.println("equals: " + x.equals(y));       // true

        // ===== 装箱拆箱 =====
        int num = 100;
        Integer boxed = num;             // 装箱
        int unboxed = boxed;             // 拆箱
        System.out.println("装箱拆箱：" + boxed + ", " + unboxed);

        // ===== 包装类缓存 =====
        Integer i1 = 127, i2 = 127;
        Integer i3 = 128, i4 = 128;
        System.out.println("127 ==: " + (i1 == i2));        // true
        System.out.println("128 ==: " + (i3 == i4));        // false

        // ===== 类型提升 =====
        byte m = 10, n = 20;
        // byte sum = m + n;   // 编译错误：自动提升为 int
        int sum = m + n;
        System.out.println("byte 运算提升为 int：" + sum);
    }
}
```

运行结果：

```
基本类型赋值：a=10, b=20
引用类型赋值：s1.name=李四
== : false
equals: true
装箱拆箱：100, 100
127 ==: true
128 ==: false
byte 运算提升为 int：30
```

---

## 十一、常见易错点与高频考点

1. **`String` 是引用类型，不是基本类型**
   8 种基本类型里没有 `String`。`String` 用双引号，`char` 用单引号且只能一个字符。

2. **没有"引用传递"，只有值传递**
   引用类型传参传的是**地址的副本**。改对象内容外部可见，改引用指向外部不可见。这是面试高频辨析题。

3. **`==` 对引用类型比的是地址**
   比较字符串/包装类内容必须用 `equals`。`new String("abc") == new String("abc")` 为 `false`。

4. **`equals` 重写要配合 `hashCode`**
   重写 `equals` 就必须重写 `hashCode`，否则放入 HashMap/HashSet 会出现逻辑错误（相等的对象哈希不同）。

5. **包装类比较不要用 `==`**
   `Integer` 缓存范围是 -128~127，超出范围 `==` 会失效。一律用 `equals`。

6. **局部变量必须初始化**
   成员变量有默认值，局部变量没有。未赋值就使用会编译报错。

7. **自动装箱可能引发 NPE**
   `Integer i = null; int n = i;` 拆箱时会抛 `NullPointerException`。

8. **`switch` 支持的类型**
   `byte/short/int/char`、`String`、枚举（以及对应的包装类），**不支持 `long`、`float`、`double`、`boolean`**。

9. **整数运算溢出不报错**
   `int` 溢出会静默回绕，需要主动用 `Math.addExact()` 或转 `long` 避免。

10. **`final` 修饰引用类型**
    `final Student s = ...;` 表示 `s` 这个引用不能再指向别的对象，但**对象内容仍可修改**（`s.name = "x"` 合法）。

11. **基本类型数组 vs 引用类型数组**
    `int[]` 存的是值本身，`String[]` 存的是字符串引用。数组本身都是引用类型，默认值分别是 0 和 null。
