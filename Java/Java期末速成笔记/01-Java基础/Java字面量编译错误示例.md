# Java 字面量与类型的 5 个经典编译错误（含示例）

> 说明：下面这些错误全部发生在**编译阶段**，`javac` 直接报错，程序根本跑不起来。也就是说，它们不是"运行时会算错"，而是"根本不让你通过编译"。这一点在考试和面试里经常被拿来考。

## 1. 大整数不加 `L`：超出 int 的范围

```java
// ❌ 错误写法
long x = 10000000000;   // 编译器报错：integer number too large
```

**原因**：Java 里所有整数字面量默认是 `int` 类型。`10000000000`（一百亿）已经超过 `int` 的最大值 `2147483647`，编译器在**解析字面量本身**的时候就失败了，还没轮到"赋值给 long"这一步。

`10000000000` 本身不是合法的 int，所以类型不匹配的自动转换也无从谈起。

```java
// ✅ 正确写法
long x = 10000000000L;  // 加 L 声明为 long 字面量
long y = 10000000000l;  // 小写 l 也行，但容易看成数字 1，不推荐
```

**要点**：
- 整数字面量默认 `int`，`L` / `l` 后缀表示 `long`。
- 判断标准是**字面量的绝对值**，不是变量的类型。`long x = 3000000000;` 一样报错。
- 反过来，`int i = 10000000000L;` 也会报错（long 转 int 要强转），方向别搞混。

**边界的写法对比**：

| 写法 | 结果 |
| --- | --- |
| `int a = 2147483647;` | ✅ 恰好是 int 上限 |
| `int a = 2147483648;` | ❌ too large |
| `long a = 2147483648;` | ❌ too large（字面量还是按 int 解析） |
| `long a = 2147483648L;` | ✅ |

## 2. 小数字面量不加 `f`：默认是 double

```java
// ❌ 错误写法
float f = 3.14;         // 编译器报错：incompatible types: possible lossy conversion from double to float
```

**原因**：带小数点的字面量默认是 `double`（64 位）。`double` → `float` 是**精度收窄**的转换，Java 不允许自动发生，必须显式说明。

```java
// ✅ 正确写法
float f1 = 3.14f;       // 加 f（或 F）后缀，声明为 float 字面量
float f2 = (float) 3.14; // 强转也可以，但多此一举
double d = 3.14;        // 本来就是要 double，什么都不用加
```

**要点**：
- 小数字面量默认 `double`，`f` / `F` 后缀表示 `float`。
- `3.14f` 和 `3.14` 在底层不是同一个数：float 只有约 7 位有效十进制数字，`3.14f` 实际存的是 `3.1400001` 左右。所以 `3.14f == 3.14` 的结果是 `false`。
- 顺带一提：`double` 也别用 `==` 比较浮点数，浮点误差是另一个坑。

## 3. 字符用双引号：`char` 和 `String` 不是一回事

```java
// ❌ 错误写法
char c = "A";           // 编译器报错：incompatible types: String cannot be converted to char
```

**原因**：双引号 `"..."` 是 `String`（字符串，引用类型，本质是对象）；单引号 `'...'` 才是 `char`（字符，基本类型，存的是 2 字节的 Unicode 编码值）。两者之间没有自动转换。

```java
// ✅ 正确写法
char c1 = 'A';          // 单引号，一个字符
String s = "A";         // 双引号，字符串
char c2 = 65;           // 也可以直接给编码值，65 就是 'A'
char c3 = "A".charAt(0); // 非要从 String 拿 char，得用方法
```

**要点**：
- `'A'` 和 `"A"` 差一个引号，类型差了一整个体系：`char` 是基本类型，`String` 是类。
- `char` 只能装**一个**字符，`char c = 'AB';` 也是编译错误。
- 空字符 `''` 不合法；但空字符串 `""` 合法。

## 4. 用 0/1 当布尔值：Java 的 boolean 是独立的类型

```java
// ❌ 错误写法
boolean flag = 1;       // 编译器报错：incompatible types: int cannot be converted to boolean
if (1) { }              // 编译器报错：条件必须是 boolean，int 不行
```

**原因**：这是 Java 和 C / C++ 最大的差异之一。C 里"非 0 即真"，Java 里**没有任何数值能自动转成 boolean**，`boolean` 只有 `true` 和 `false` 两个值，条件判断的位置必须放 boolean 表达式。

```java
// ✅ 正确写法
boolean flag = true;
if (flag) { }
if (flag == true) { }   // 能编译，但没必要写，直接 if (flag) 就行

// 有数值要判断，就明确写比较
int n = 1;
if (n != 0) { }         // 这才是 C 风格意图的 Java 表达
```

**要点**：
- Java 的 boolean 不参与数值运算，`boolean b = (boolean) 1;` 强转也不行，直接编译错误。
- 反过来，`int i = true;` 同样报错，两边不通。
- 常见坑：`if (x = 1)` 在 C 里是赋值+判断，在 Java 里因为类型不匹配会被拦下来（这也算是 Java 的一种保护）。

## 5. byte 赋超出范围的值：编译期就被拦下

```java
// ❌ 错误写法
byte b = 128;           // 编译器报错：incompatible types: possible lossy conversion from int to byte
```

**原因**：`byte` 的范围是 **-128 ~ 127**，128 已经溢出。整数字面量默认是 `int`，把 128 塞进 byte 属于收窄转换，编译器不允许自动发生。

注意关键点：**这是编译错误，不是运行错误**。因为 `128` 是编译期就能确定的常量，编译器直接拒绝，程序连字节码都生成不了。

```java
// ✅ 正确写法
byte b1 = 127;          // 边界值，合法
byte b2 = -128;         // 下边界，合法
byte b3 = (byte) 128;   // 强转，结果是 -128（溢出回绕），能编译但有坑
```

**要点**：
- 基本类型范围（背下来很有用）：

| 类型 | 位数 | 范围 |
| --- | --- | --- |
| byte | 8 | -128 ~ 127 |
| short | 16 | -32768 ~ 32767 |
| int | 32 | -2147483648 ~ 2147483647 |
| long | 64 | -9223372036854775808 ~ 9223372036854775807 |

- 强转 `(byte) 128` 不报错，但值会绕回 `-128`。**能编译 ≠ 结果正确**，这是强转最危险的地方。
- 对比一下：`byte b = someIntVariable;` 即使变量的值是 100，只要不是编译期常量，也一样报错——编译器只看类型，不看值。而 `final int n = 100; byte b = n;` 是允许的，因为 `n` 是编译期常量且值在范围内。

## 汇总对照表

| 错误写法 | 报错关键字 | 根本原因 | 修正 |
| --- | --- | --- | --- |
| `long x = 10000000000;` | integer number too large | 整数字面量默认 int，值超出 int 范围 | 加 `L` |
| `float f = 3.14;` | possible lossy conversion from double to float | 小数字面量默认 double | 加 `f` |
| `char c = "A";` | String cannot be converted to char | 双引号是 String，单引号才是 char | 改单引号 |
| `if (1) {}` | int cannot be converted to boolean | Java 的 boolean 与数值完全隔离 | 写比较表达式 |
| `byte b = 128;` | possible lossy conversion from int to byte | 128 超出 byte 范围 | 改值或显式强转 |

## 一句话记忆

- 整数默认 **int**，太大加 **L**
- 小数默认 **double**，要 float 加 **f**
- 单引号是 **char**，双引号是 **String**
- **boolean 就是 boolean**，0/1 不通用
- **收窄转换一律不自动**，要么改值，要么强转（但强转会溢出）

## 附加：一个把 5 个坑全踩一遍的"反面教材"

```java
public class BadExample {
    public static void main(String[] args) {
        long distance = 10000000000;  // 1️⃣ too large
        float pi = 3.14;              // 2️⃣ double → float
        char grade = "A";             // 3️⃣ String → char
        boolean pass = 1;             // 4️⃣ int → boolean
        byte score = 128;             // 5️⃣ 超出 byte 范围

        if (1) {                      // 4️⃣ 再来一次，条件不是 boolean
            System.out.println("通过");
        }
    }
}
```

把上面这份代码丢给 `javac`，它会一次性把 6 条错误全报出来。改法就是按前文每一条的"✅ 正确写法"替换：

```java
public class GoodExample {
    public static void main(String[] args) {
        long distance = 10000000000L;
        float pi = 3.14f;
        char grade = 'A';
        boolean pass = true;
        byte score = 127;

        if (pass) {
            System.out.println("通过");
        }
    }
}
```

> （注：部分内容由豆包 AI 生成）