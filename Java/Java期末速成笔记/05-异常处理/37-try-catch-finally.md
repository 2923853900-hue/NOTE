# 37 try-catch-finally

> **一句话理解**：`try` 是"可能出事的操作区"，`catch` 是"出事后的应急方案"，`finally` 是"不管出不出事都要收尾"。

## 核心要点

- `finally` **几乎一定执行**（除 `System.exit()`、Error、线程被杀）
- try 里有 `return`，finally 仍会先执行
- **finally 里的 `return` 会覆盖 try 的 `return`**
- 多重 catch：**子类异常必须写在父类前面**
- JDK7+ 支持 `catch (A | B e)` 合并

## 示例 1：基本结构

```java
public class TryBasic {
    public static void main(String[] args) {
        try {
            int[] arr = new int[3];
            System.out.println(arr[5]);            // 越界
        } catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("下标越界：" + e.getMessage());
        } finally {
            System.out.println("收尾工作");
        }
        System.out.println("程序继续");
    }
}
```

## 示例 2：finally 与 return 的四种组合（必考）

```java
public class FinallyReturn {
    // ① try 有 return，finally 仍执行（且在 return 前）
    static int f1() {
        try {
            return 1;
        } finally {
            System.out.println("f1 finally");
        }
    }

    // ② finally 也有 return → 覆盖 try 的
    static int f2() {
        try {
            return 1;
        } finally {
            return 2;
        }
    }

    // ③ finally 改基本类型变量 → 不影响已确定的返回值
    static int f3() {
        int x = 1;
        try {
            return x;
        } finally {
            x = 100;
        }
    }

    // ④ finally 改对象属性 → 会影响（同一个对象）
    static int[] f4() {
        int[] a = {1};
        try {
            return a;
        } finally {
            a[0] = 100;
        }
    }

    public static void main(String[] args) {
        System.out.println(f1());          // f1 finally → 1
        System.out.println(f2());          // 2
        System.out.println(f3());          // 1
        System.out.println(f4()[0]);       // 100
    }
}
```

## 示例 3：多重 catch 的顺序

```java
public class MultiCatch {
    public static void main(String[] args) {
        try {
            String s = null;
            System.out.println(s.length());
        } catch (NullPointerException e) {       // 子类先
            System.out.println("空指针");
        } catch (RuntimeException e) {            // 父类后
            System.out.println("运行时异常");
        } catch (Exception e) {                   // 最父最后
            System.out.println("其他异常");
        }

        // 反过来写会编译错误：exception has already been caught
    }
}
```

## 示例 4：合并 catch + 异常信息

```java
public class CatchInfo {
    public static void main(String[] args) {
        try {
            int n = Integer.parseInt("abc");
            System.out.println(10 / n);
        } catch (NumberFormatException | ArithmeticException e) {   // JDK7+
            System.out.println("类型：" + e.getClass().getSimpleName());
            System.out.println("消息：" + e.getMessage());
            e.printStackTrace();                 // 打印堆栈（调试用）
        }
    }
}
```

**注意**：合并的异常类型之间不能有继承关系（否则编译错误）。

## 容易踩的坑

- finally 里写 return，把 try 的结果覆盖了，还吞掉了异常。
- catch 顺序父类在前 → 编译错误。
- finally 里抛异常，会覆盖 try 里的异常。
- 在 finally 里 `return` 会"吞掉"异常（异常不再向上抛）。
- 以为 finally 一定执行（`System.exit(0)` 就不执行）。

## 对应考点

- 程序阅读：finally + return 的输出（超高频）
- 选择：哪个 catch 顺序合法
- 简答：finally 的作用与执行时机
