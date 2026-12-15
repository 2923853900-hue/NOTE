# Java 测试类

> 面向对象/工程实践知识点整理 · 面向初学者

## 目录

- [一、什么是测试类](#一什么是测试类)
- [二、方式一：带 main 方法的手工测试类](#二方式一带-main-方法的手工测试类)
- [三、方式二：JUnit 单元测试](#三方式二junit-单元测试)
- [四、JUnit 5 常用注解](#四junit-5-常用注解)
- [五、常用断言（Assertions）](#五常用断言assertions)
- [六、两种测试方式对比](#六两种测试方式对比)
- [七、完整示例](#七完整示例)
- [八、常见易错点与高频考点](#八常见易错点与高频考点)

---

## 一、什么是测试类

**测试类**是专门用来验证其他类（业务类）功能是否正确的类，它本身不参与业务逻辑，只负责"跑起来看结果对不对"。

Java 中常见的两种方式：

| 方式 | 说明 | 适用场景 |
|---|---|---|
| 带 `main` 方法的普通类 | 手写 `main`，打印/判断运行结果 | 学习阶段、简单验证、调试 |
| JUnit 单元测试类 | 用测试框架 + 断言自动校验 | 正式项目、自动化测试 |

> 前面几份知识点文档里的 `TestInherit`、`TestAbstractInterface` 就是第一种"手工测试类"。

---

## 二、方式一：带 main 方法的手工测试类

### 定义

在一个类里写 `public static void main(String[] args)`，在 `main` 中创建对象、调用方法，通过打印输出观察结果是否符合预期。

### 示例

```java
// 被测试的类
class Calculator {
    public int add(int a, int b) {
        return a + b;
    }
}

// 测试类
public class TestCalculator {
    public static void main(String[] args) {
        Calculator c = new Calculator();

        int result = c.add(2, 3);
        System.out.println("2 + 3 = " + result);   // 期望输出 5

        // 简单判断
        if (result == 5) {
            System.out.println("测试通过");
        } else {
            System.out.println("测试失败");
        }
    }
}
```

### 特点

1. 简单直观，**零依赖**，任何 Java 环境都能跑。
2. 依赖人眼观察输出，容易遗漏，不适合大规模回归测试。
3. 测试代码和业务代码混在项目里，正式项目一般不这样用。

> 进阶小技巧：用 `assert` 关键字（需运行时开启 `-ea` 参数）或手写 `if + 抛异常` 做自动判断，但正式项目更推荐 JUnit。

---

## 三、方式二：JUnit 单元测试

### 定义

**JUnit** 是 Java 最主流的单元测试框架。测试类不用 `main`，框架会自动发现并执行标注了注解的方法，用**断言**自动判断对错。

当前主流版本是 **JUnit 5（Jupiter）**，需引入依赖（Maven 示例）：

```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.10.2</version>
    <scope>test</scope>
</dependency>
```

### 示例

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    @Test
    void testAdd() {
        Calculator c = new Calculator();
        assertEquals(5, c.add(2, 3));   // 断言：期望值在前，实际值在后
    }
}
```

### 特点

1. 测试类、测试方法用 `@Test` 标注，框架自动运行，无需 `main`。
2. 用**断言**自动校验，失败会明确报错，成功静默通过。
3. 测试代码放在 `src/test/java` 目录，与业务代码分离。
4. 支持批量运行、回归测试，是 CI/CD 的重要组成部分。

---

## 四、JUnit 5 常用注解

| 注解 | 作用 |
|---|---|
| `@Test` | 标记一个测试方法 |
| `@BeforeEach` | 每个测试方法执行前运行（初始化） |
| `@AfterEach` | 每个测试方法执行后运行（清理） |
| `@BeforeAll` | 所有测试方法执行前运行一次（须 `static`） |
| `@AfterAll` | 所有测试方法执行后运行一次（须 `static`） |
| `@Disabled` | 禁用该测试（暂时跳过） |
| `@DisplayName` | 给测试起一个可读的名称 |
| `@ParameterizedTest` | 参数化测试，配合 `@ValueSource` 多组数据 |

### 生命周期示例

```java
import org.junit.jupiter.api.*;

class LifecycleTest {

    @BeforeAll
    static void initAll() {
        System.out.println("所有测试前：只执行一次");
    }

    @BeforeEach
    void init() {
        System.out.println("每个测试前：执行");
    }

    @Test
    void test1() {
        System.out.println("测试1");
    }

    @Test
    void test2() {
        System.out.println("测试2");
    }

    @AfterEach
    void tearDown() {
        System.out.println("每个测试后：执行");
    }

    @AfterAll
    static void tearDownAll() {
        System.out.println("所有测试后：只执行一次");
    }
}
```

---

## 五、常用断言（Assertions）

需静态导入：`import static org.junit.jupiter.api.Assertions.*;`

| 断言方法 | 作用 |
|---|---|
| `assertEquals(expected, actual)` | 判断两个值相等 |
| `assertNotEquals(unexpected, actual)` | 判断不相等 |
| `assertTrue(condition)` | 判断为 true |
| `assertFalse(condition)` | 判断为 false |
| `assertNull(obj)` / `assertNotNull(obj)` | 判断为 null / 非 null |
| `assertSame(obj1, obj2)` / `assertNotSame(...)` | 判断是否为同一对象（比较引用） |
| `assertArrayEquals(arr1, arr2)` | 判断数组内容相等 |
| `assertThrows(Exception.class, () -> {...})` | 断言会抛出指定异常 |
| `assertAll(() -> {...}, () -> {...})` | 组合多个断言，全部执行完再汇总结果 |

### 异常断言示例

```java
@Test
void testDivideByZero() {
    Calculator c = new Calculator();
    assertThrows(ArithmeticException.class, () -> {
        c.divide(1, 0);
    });
}
```

---

## 六、两种测试方式对比

| 对比项 | main 手工测试 | JUnit 单元测试 |
|---|---|---|
| 入口 | 手写 `main` 方法 | 框架自动执行 `@Test` |
| 结果判断 | 靠人眼看输出 | 断言自动校验 |
| 依赖 | 无 | 需引入 JUnit 依赖 |
| 代码位置 | 任意类 | `src/test/java` |
| 批量/回归 | 不方便 | 支持，可一键跑全部 |
| 适用 | 学习、简单调试 | 正式项目、团队协作 |

---

## 七、完整示例

### 业务类

```java
public class UserService {
    public String formatName(String first, String last) {
        return first + " " + last;
    }

    public int divide(int a, int b) {
        return a / b;                 // b 为 0 会抛 ArithmeticException
    }
}
```

### JUnit 测试类

```java
import org.junit.jupiter.api.*;
import static org.junit.jupiter.api.Assertions.*;

class UserServiceTest {

    private UserService service;

    @BeforeEach
    void setUp() {
        service = new UserService();   // 每个测试前创建新对象，互不干扰
    }

    @Test
    @DisplayName("拼接姓名")
    void testFormatName() {
        assertEquals("John Smith", service.formatName("John", "Smith"));
    }

    @Test
    void testDivide() {
        assertEquals(2, service.divide(6, 3));
    }

    @Test
    void testDivideByZero() {
        assertThrows(ArithmeticException.class, () -> service.divide(1, 0));
    }
}
```

运行结果：3 个测试全部通过；若某个断言不符，JUnit 会明确指出失败的方法和期望/实际值。

---

## 八、常见易错点与高频考点

1. **`assertEquals` 参数顺序**
   第一个是**期望值（expected）**，第二个是**实际值（actual）**。写反虽然不影响相等判断，但失败信息会误导排错。

2. ** JUnit 5 测试方法不需要 public**
   JUnit 5 的测试类和方法可以是包级私有（`class` / `void` 前不加 `public`）；JUnit 4 则必须是 `public`。别把两代写法混用。

3. **`@BeforeAll` / `@AfterAll` 必须是 static**
   它们在整个测试类只执行一次，属于类级别；实例级别的 `@BeforeEach` / `@AfterEach` 不能是 static。

4. **测试之间要相互独立**
   用 `@BeforeEach` 初始化，避免一个测试修改了共享状态影响另一个测试（测试隔离原则）。

5. **`assertEquals` 比较浮点数要给误差范围**
   `assertEquals(expected, actual, delta)`，如 `assertEquals(0.3, 0.1 + 0.2, 0.0001)`，避免精度误差导致误判。

6. **`assertSame` vs `assertEquals`**
   `assertSame` 比较引用（是否同一对象），`assertEquals` 比较内容（调用 `equals()`）。

7. **断言异常要用 lambda 包裹**
   `assertThrows(Exception.class, () -> { ... })`，把可能抛异常的代码放进 lambda，否则异常在断言前就抛出，测试直接失败。

8. **测试命名要清晰**
   方法名/ `@DisplayName` 应表达"测什么、期望什么"，如 `divideByZero_throwsException`，便于失败时快速定位。

9. **main 测试类与业务代码分离**
   学习阶段可以混写，正式项目应把测试放到 `src/test/java`，避免打包进生产代码。

10. **一个测试只验证一件事**
    单个测试方法聚焦一个行为，失败时更容易定位问题；用 `assertAll` 可以在一个测试里做多断言但仍汇总报告。
