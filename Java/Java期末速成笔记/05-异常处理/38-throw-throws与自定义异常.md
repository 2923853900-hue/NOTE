# 38 throw、throws 与自定义异常

> **一句话理解**：`throw` 是"我现在就把这个东西扔出去"，`throws` 是"提前声明我可能会扔，你接好"。

## 核心要点

| 关键字 | 位置 | 后面跟 | 作用 |
|---|---|---|---|
| `throw` | 方法体内 | 异常**对象** | 真正抛出 |
| `throws` | 方法声明 | 异常**类名**（可多个） | 声明可能抛 |

自定义异常：
- 继承 `Exception` → 受检，调用方必须处理
- 继承 `RuntimeException` → 非受检，调用方可不管

## 示例 1：throw 与 throws 配合

```java
public class ThrowDemo {
    // 声明可能抛异常
    public static void checkAge(int age) throws IllegalArgumentException {
        if (age < 0 || age > 150) {
            throw new IllegalArgumentException("年龄不合法：" + age);   // 抛对象
        }
        System.out.println("年龄合法：" + age);
    }

    public static void main(String[] args) {
        try {
            checkAge(200);
        } catch (IllegalArgumentException e) {
            System.out.println("被捕获：" + e.getMessage());
        }

        checkAge(19);        // 年龄合法：19
    }
}
```

## 示例 2：受检异常必须声明

```java
import java.io.IOException;

public class ThrowsChecked {
    // 受检异常：不 try-catch 就必须在方法上声明
    static void readFile() throws IOException {
        throw new IOException("磁盘读失败");
    }

    public static void main(String[] args) {
        try {
            readFile();
        } catch (IOException e) {
            System.out.println("处理：" + e.getMessage());
        }
    }
}
```

**如果 `main` 也不处理**：写成 `public static void main(String[] args) throws IOException`，交给 JVM（最终打印堆栈）。

## 示例 3：自定义受检异常 + 业务场景

```java
// 受检异常：余额不足，调用方必须处理
class BalanceException extends Exception {
    private final double balance;

    public BalanceException(String msg, double balance) {
        super(msg);
        this.balance = balance;
    }

    public double getBalance() { return balance; }
}

class Account {
    private double balance;

    Account(double balance) { this.balance = balance; }

    public void withdraw(double amount) throws BalanceException {
        if (amount > balance) {
            throw new BalanceException("余额不足", balance);
        }
        balance -= amount;
    }

    public double getBalance() { return balance; }
}

public class CustomChecked {
    public static void main(String[] args) {
        Account acc = new Account(100);
        try {
            acc.withdraw(200);
        } catch (BalanceException e) {
            System.out.println(e.getMessage() + "，当前余额 " + e.getBalance());
        }
    }
}
```

## 示例 4：自定义非受检异常（业务开发更常用）

```java
class BizException extends RuntimeException {
    private final int code;

    public BizException(int code, String msg) {
        super(msg);
        this.code = code;
    }

    public int getCode() { return code; }
}

public class CustomUnchecked {
    static void pay(double amount) {
        if (amount <= 0) {
            throw new BizException(1001, "支付金额必须大于 0");
        }
        System.out.println("支付 " + amount);
    }

    public static void main(String[] args) {
        pay(99);
        try {
            pay(-1);
        } catch (BizException e) {
            System.out.println("错误码 " + e.getCode() + "：" + e.getMessage());
        }
    }
}
```

## 容易踩的坑

- `throw new Exception("x")` 在受检位置却没在方法上 `throws` → 编译错误。
- `throws` 后面写对象（`throws new IOException()`）→ 语法错误。
- 自定义异常忘了 `super(msg)`，`getMessage()` 返回 null。
- 抛 `Error` 的子类（如 `new StackOverflowError()`）虽然能编译，但语义不对。
- catch 了异常却什么都不做（空 catch），问题被吞掉。

## 对应考点

- 选择：throw 与 throws 的区别
- 编程题：自定义异常 + 校验 + try-catch
- 填空：自定义受检异常继承哪个类
