# 08 键盘输入：Scanner

> **一句话理解**：Scanner 是"从键盘读数据的读卡器"，读整数、小数、整行各有各的方法，但**那个回车经常会坑你**。

## 核心要点

```java
import java.util.Scanner;

Scanner sc = new Scanner(System.in);
sc.nextInt();       // 读整数
sc.nextDouble();    // 读小数
sc.next();          // 读一个"词"（遇空格停）
sc.nextBoolean();
sc.nextLine();      // 读一整行（可含空格）
sc.hasNextInt();    // 判断下一个是不是整数（返回 boolean）
sc.close();
```

**最重要的一条**：`nextInt()` 读完后**回车还留在缓冲区**，紧接着 `nextLine()` 会读到空串。

## 示例 1：基本读取

```java
import java.util.Scanner;

public class Input1 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("姓名：");
        String name = sc.nextLine();       // 可以带空格

        System.out.print("年龄：");
        int age = sc.nextInt();

        System.out.print("身高：");
        double height = sc.nextDouble();

        System.out.printf("%s，%d 岁，%.1f 米%n", name, age, height);
        sc.close();
    }
}
```

## 示例 2：那个经典的回车坑 + 三种修法

```java
import java.util.Scanner;

public class Input2 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("年龄：");
        int age = sc.nextInt();            // 输入 18 后回车

        // 修法 1：多读一次，把回车吃掉
        sc.nextLine();

        System.out.print("姓名：");
        String name = sc.nextLine();
        System.out.println(name + " " + age);
    }
}
```

```java
// 修法 2：全部用 nextLine，再自己转
int age = Integer.parseInt(sc.nextLine().trim());

// 修法 3：用 next()（但读不了带空格的内容）
String name = sc.next();
```

## 示例 3：循环读取，直到输入 exit

```java
import java.util.Scanner;

public class InputLoop {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int sum = 0;

        while (true) {
            System.out.print("输入数字（exit 结束）：");
            String line = sc.nextLine().trim();

            if ("exit".equals(line)) break;

            try {
                sum += Integer.parseInt(line);
            } catch (NumberFormatException e) {
                System.out.println("不是合法数字，请重输");
            }
        }
        System.out.println("总和：" + sum);
        sc.close();
    }
}
```

## 示例 4：用 hasNextInt 做安全读取

```java
import java.util.Scanner;

public class SafeInput {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = 0;

        System.out.print("请输入一个整数：");
        if (sc.hasNextInt()) {
            n = sc.nextInt();
            System.out.println("你输入了 " + n);
        } else {
            System.out.println("输入的不是整数：" + sc.next());
        }
        sc.close();
    }
}
```

## 容易踩的坑

- `nextInt()` 后直接 `nextLine()` → 得到空串。
- 输入 `"12a"` 调 `nextInt()` → 抛 `InputMismatchException`。
- 忘记 `import java.util.Scanner`。
- 一个程序里创建多个 Scanner 读同一个 `System.in`，行为会怪，尽量只建一个。
- 输入 1.5 却用 `nextInt()`，也会 `InputMismatchException`。

## 对应考点

- 编程题：读入一行、读入 n 个数
- 程序阅读：`nextInt` + `nextLine` 的输出
- 填空：判断输入类型的 `hasNextXxx()` 系列方法
