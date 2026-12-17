# Java 异常处理

> 面向对象核心知识点整理 · 面向初学者

## 目录

- [一、什么是异常](#一什么是异常)
- [二、异常体系（Throwable 继承树）](#二异常体系throwable-继承树)
- [三、Error 与 Exception](#三error-与-exception)
- [四、受检异常与非受检异常](#四受检异常与非受检异常)
- [五、异常处理机制：try-catch-finally](#五异常处理机制try-catch-finally)
- [六、throws 与 throw](#六throws-与-throw)
- [七、自定义异常](#七自定义异常)
- [八、try-with-resources](#八try-with-resources)
- [九、常见异常示例](#九常见异常示例)
- [十、完整可运行示例](#十完整可运行示例)
- [十一、常见易错点与高频考点](#十一常见易错点与高频考点)

---

## 一、什么是异常

**异常（Exception）** 是程序在运行过程中出现的、打断正常执行流程的**不正常情况**，比如除数为 0、数组越界、文件不存在等。

异常处理的作用是：**捕获这些错误，优雅地处理，而不是让程序直接崩溃退出**。

```java
// 没有异常处理：程序崩溃
int result = 10 / 0;   // 抛出 ArithmeticException，程序终止

// 有异常处理：优雅应对
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("除数不能为 0");   // 程序继续运行
}
```

---

## 二、异常体系（Throwable 继承树）

Java 中所有异常都继承自 `Throwable` 类：

```
Throwable
├── Error（错误）—— 严重问题，程序通常无法处理，不应捕获
│   ├── OutOfMemoryError（内存溢出）
│   ├── StackOverflowError（栈溢出）
│   └── ...
└── Exception（异常）—— 程序可以处理的问题
    ├── RuntimeException（运行时异常/非受检异常）
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   ├── ClassCastException
    │   ├── IllegalArgumentException
    │   └── ...
    └── 非 RuntimeException（受检异常/编译时异常）
        ├── IOException
        ├── SQLException
        ├── ClassNotFoundException
        └── ...
```

> 记忆：**Throwable 分两派——Error 是"病入膏肓"，Exception 是"可治之症"；Exception 又分受检和非受检。**

---

## 三、Error 与 Exception

| 对比项 | Error | Exception |
|---|---|---|
| 含义 | 系统级严重错误，通常为 JVM 问题 | 程序可处理的异常 |
| 是否应捕获 | ❌ 不应捕获，通常无力回天 | ✅ 应该捕获并妥善处理 |
| 典型例子 | `OutOfMemoryError`、`StackOverflowError` | `NullPointerException`、`IOException` |
| 编译检查 | 不检查 | 受检异常会检查 |

```java
// 不要这样做：捕获 Error（一般情况下没有意义）
try {
    // ...
} catch (OutOfMemoryError e) {
    // 内存都溢出了，通常无法有效恢复
}
```

> 原则：只捕获你能"处理"的异常，捕获后要么恢复，要么给出明确提示，不要空catch。

---

## 四、受检异常与非受检异常

### 受检异常（Checked Exception）

- 继承自 `Exception` 但**不是** `RuntimeException` 的异常。
- 编译器**强制检查**：方法内可能抛出受检异常时，必须用 `try-catch` 捕获或用 `throws` 声明，否则编译报错。
- 表示**外在环境可能导致的问题**，程序应该预防和处理。
- 例如：`IOException`、`SQLException`、`FileNotFoundException`。

```java
// 受检异常：编译期就要求处理
public void readFile(String path) throws IOException {   // 声明抛出
    FileInputStream fis = new FileInputStream(path);      // 可能抛 FileNotFoundException
}
```

### 非受检异常（Unchecked / Runtime Exception）

- 继承自 `RuntimeException` 的异常。
- 编译器**不强制检查**，可以不处理，运行时才可能抛出。
- 通常是**程序逻辑错误**，应该通过改进代码避免，而不是靠捕获。
- 例如：`NullPointerException`、`ArrayIndexOutOfBoundsException`、`ArithmeticException`。

```java
// 非受检异常：编译不报错，运行时才抛
int[] arr = new int[3];
System.out.println(arr[5]);   // ArrayIndexOutOfBoundsException
```

| 对比项 | 受检异常 | 非受检异常（运行时异常） |
|---|---|---|
| 父类 | Exception（非 RuntimeException） | RuntimeException |
| 编译检查 | 强制处理 | 不强制 |
| 性质 | 外部环境问题 | 程序逻辑错误 |
| 处理策略 | 必须捕获或声明 | 优先改代码避免 |
| 例子 | IOException、SQLException | NPE、越界、除零 |

---

## 五、异常处理机制：try-catch-finally

### 基本语法

```java
try {
    // 可能抛异常的代码
} catch (异常类型 e) {
    // 捕获并处理异常
} finally {
    // 无论是否异常，都会执行（通常用于释放资源）
}
```

### 执行流程

1. 先执行 `try` 块。
2. 若抛异常，匹配对应的 `catch` 并执行；无异常则跳过所有 `catch`。
3. `finally` 块**总是执行**（即使 try/catch 中有 `return`）。

### 多 catch 块

```java
try {
    int[] arr = {1, 2, 3};
    System.out.println(arr[5]);       // 数组越界
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("数组越界");
} catch (Exception e) {
    System.out.println("其他异常：" + e.getMessage());
}
```

> **子类异常要写在父类异常前面**，`catch (Exception e)` 必须放最后，否则后面的 catch 永远到不了（编译报错）。

### finally 的特殊性

```java
public static int test() {
    try {
        return 1;
    } finally {
        System.out.println("finally 执行");   // 依然会执行
    }
}
// 输出 finally 执行，返回 1
```

> 例外：如果 `finally` 里有 `return`，会**覆盖** try/catch 里的 return 值——这是很危险的用法，应避免。

### catch 中的异常处理方式

1. **打印/记录日志**：`e.printStackTrace()` 或使用日志框架。
2. **恢复执行**：给出默认值、重试等。
3. **包装后重新抛出**：转成更高级别的异常抛给上层。

```java
catch (IOException e) {
    log.error("读取文件失败", e);
    throw new RuntimeException("文件处理失败", e);   // 包装后抛出，保留原始异常 e
}
```

---

## 六、throws 与 throw

| 关键字      | 位置    | 作用                        | 后面跟什么    |
| -------- | ----- | ------------------------- | -------- |
| `throws` | 方法声明处 | 声明该方法**可能抛出**哪些异常，交给调用者处理 | 异常**类**  |
| `throw`  | 方法体内  | **手动抛出**一个具体的异常对象         | 异常**对象** |

### throws：声明异常

```java
public void readFile(String path) throws IOException, ClassNotFoundException {
    // 方法体内可能抛出这些异常
}
```

- 受检异常必须声明或用 try-catch 处理。
- 非受检异常可不声明。
- 子类重写方法时，抛出的异常不能比父类更宽泛。

### throw：抛出异常对象

```java
public void setAge(int age) {
    if (age < 0) {
        throw new IllegalArgumentException("年龄不能为负数");   // 手动抛出
    }
    this.age = age;
}
```

- `throw` 后面是**异常对象**（用 `new` 创建）。
- 一旦执行 `throw`，后面的代码不再执行，异常交给调用者处理。

### 两者的配合

```java
public void check(int age) throws IllegalArgumentException {
    if (age < 0) {
        throw new IllegalArgumentException("年龄非法");   // throw 抛出
    }
}
```

> 一句话：**throw 是"扔出去"，throws 是"提前说可能扔"**。

---

## 七、自定义异常

当 Java 内置异常不能准确表达业务错误时，可以自定义异常。

### 步骤

1. 继承 `Exception`（受检）或 `RuntimeException`（非受检）。
2. 提供构造方法（通常两个：无参 + 带 message）。

```java
// 自定义受检异常
public class AgeOutOfRangeException extends Exception {
    public AgeOutOfRangeException() {
        super();
    }

    public AgeOutOfRangeException(String message) {
        super(message);
    }
}
```

### 使用

```java
public class Person {
    private int age;

    public void setAge(int age) throws AgeOutOfRangeException {
        if (age < 0 || age > 150) {
            throw new AgeOutOfRangeException("年龄不合法：" + age);
        }
        this.age = age;
    }
}
```

> 选择继承 `Exception` 还是 `RuntimeException`：
> - 希望调用者**必须处理** → 继承 `Exception`（受检）；
> - 属于程序逻辑错误、不想强制处理 → 继承 `RuntimeException`。

---

## 八、try-with-resources

### 传统写法（繁琐）

```java
FileInputStream fis = null;
try {
    fis = new FileInputStream("test.txt");
    // 使用 fis
} catch (IOException e) {
    e.printStackTrace();
} finally {
    if (fis != null) {
        try {
            fis.close();       // 必须手动关闭资源
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### try-with-resources（Java 7+，简洁）

```java
try (FileInputStream fis = new FileInputStream("test.txt")) {
    // 使用 fis，离开 try 块时自动关闭
} catch (IOException e) {
    e.printStackTrace();
}
```

### 要求

- 资源类必须实现 `AutoCloseable`（或 `Closeable`）接口。
- 多个资源用分号分隔：`try (Resource a = ...; Resource b = ...) { }`。
- 资源按**声明的相反顺序**自动关闭。
- `try` 块异常和 `close()` 异常同时发生时，close 异常会被**抑制**（可通过 `getSuppressed()` 查看）。

> 强烈推荐：凡是涉及流、连接、Statement 等资源，一律用 try-with-resources，避免忘记关闭导致资源泄漏。

---

## 九、常见异常示例

| 异常 | 触发场景 |
|---|---|
| `NullPointerException` | 调用 null 对象的方法/字段 |
| `ArrayIndexOutOfBoundsException` | 数组下标越界 |
| `ArithmeticException` | 整数除以 0 |
| `ClassCastException` | 错误的强制类型转换 |
| `IllegalArgumentException` | 传入非法参数 |
| `NumberFormatException` | 字符串转数字格式错误（如 `Integer.parseInt("abc")`） |
| `ConcurrentModificationException` | 遍历集合时修改集合结构 |
| `IndexOutOfBoundsException` | List/String 下标越界 |
| `FileNotFoundException` | 文件不存在（受检） |
| `IOException` | I/O 操作失败（受检） |

```java
String s = null;
// s.length();                  // NullPointerException

int[] arr = new int[2];
// arr[2] = 1;                  // ArrayIndexOutOfBoundsException

// Integer.parseInt("abc");    // NumberFormatException

Object o = "字符串";
// Integer n = (Integer) o;    // ClassCastException
```

---

## 十、完整可运行示例

```java
// ============ 自定义异常 ============
class AgeException extends RuntimeException {
    public AgeException(String message) {
        super(message);
    }
}

// ============ 业务类 ============
class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        setName(name);
        setAge(age);
    }

    public void setName(String name) {
        if (name == null || name.isEmpty()) {
            throw new IllegalArgumentException("姓名不能为空");
        }
        this.name = name;
    }

    public void setAge(int age) {
        if (age < 0 || age > 150) {
            throw new AgeException("年龄不合法：" + age);
        }
        this.age = age;
    }

    public String getInfo() {
        return name + "，" + age + "岁";
    }
}

// ============ 受检异常演示 ============
class FileReaderDemo {
    // throws 声明受检异常，交给调用者处理
    public void read(String path) throws java.io.IOException {
        java.io.FileInputStream fis = new java.io.FileInputStream(path);
        fis.close();
    }
}

// ============ 测试 ============
public class TestException {
    public static void main(String[] args) {
        // 1. 捕获非受检异常
        try {
            Person p = new Person("张三", -5);   // 抛 AgeException
            System.out.println(p.getInfo());
        } catch (AgeException e) {
            System.out.println("捕获自定义异常：" + e.getMessage());
        } finally {
            System.out.println("finally：清理工作");
        }

        // 2. 多 catch（子类在前）
        try {
            int[] arr = {1, 2};
            System.out.println(arr[5]);           // 越界
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("数组越界异常");
        } catch (Exception e) {
            System.out.println("通用异常");
        }



        // 3. 处理受检异常
        FileReaderDemo demo = new FileReaderDemo();
        try {
            demo.read("不存在的文件.txt");
        } catch (java.io.IOException e) {
            System.out.println("文件读取失败：" + e.getClass().getSimpleName());
        }
    }
}
```

运行结果：

```
捕获自定义异常：年龄不合法：-5
finally：清理工作
数组越界异常
文件读取失败：FileNotFoundException
```

---

## 十一、常见易错点与高频考点

1. **Error 与 Exception 的区别**
   Error 是 JVM 级严重错误，不应捕获；Exception 是程序异常，应处理。

2. **受检异常编译期强制处理**
   可能抛受检异常的代码，必须 `try-catch` 或 `throws`，否则编译不通过。运行时异常无此要求。

3. **`throw` vs `throws`**
   `throw` 抛异常**对象**（方法体内），`throws` 声明异常**类**（方法签名上）。面试高频。

4. **多 catch 顺序：子类在前，父类在后**
   `catch (Exception e)` 必须放最后，否则后面的 catch 不可达，编译报错。

5. **finally 总会执行，但要小心 return**
   `finally` 里的 `return` 会覆盖 try/catch 的返回值，应避免。finally 中不要抛异常。

6. **空 catch 是坏习惯**
   `catch (Exception e) { }` 吞掉异常不处理，问题被隐藏，极难排查。至少记录日志。

7. **捕获异常要具体**
   优先捕获具体异常类型，而不是笼统的 `Exception`，便于针对性处理。

8. **子类重写方法抛异常不能更宽泛**
   子类重写方法抛出的受检异常必须是父类异常的子类或不抛，不能新增更宽泛的受检异常。

9. **try-with-resources 自动关闭资源**
   资源需实现 `AutoCloseable`；多个资源按声明相反顺序关闭；这是关闭流/连接的最佳实践。

10. **异常的性能开销**
    异常机制开销较大，不要用异常做正常流程控制（如用异常判断循环结束）。

11. **finally 不执行的特殊情况**
    程序在 try/finally 中调用 `System.exit()`、JVM 崩溃、线程被强制中断时，finally 可能不执行。

12. **自定义异常继承谁**
    想让调用者必须处理 → 继承 `Exception`；属于逻辑错误、不强制处理 → 继承 `RuntimeException`。通常业务异常用 RuntimeException 更灵活。

13. **异常链（包装异常）**
    `new RuntimeException("消息", cause)` 保存原始异常，便于追溯根因；配合 `getCause()` 使用。
