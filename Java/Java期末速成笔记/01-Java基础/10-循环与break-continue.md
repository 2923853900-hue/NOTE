# 10 循环与 break / continue

> **一句话理解**：循环是"重复做同一件事"，`break` 是"这层不干了"，`continue` 是"这次跳过，下次继续"。

## 核心要点

| 循环 | 特点 | 使用场景 |
|---|---|---|
| `for` | 次数已知，三段式 | 遍历、计数 |
| `while` | 先判断，可能 0 次 | 次数未知、条件驱动 |
| `do-while` | 先执行，至少 1 次 | 必须先做一次 |
| 增强 for | 只读、无下标 | 遍历数组/集合 |

`do-while` 的 `while(...)` 后面**必须有分号**。

## 示例 1：九九乘法表（嵌套 for）

```java
public class Table99 {
    public static void main(String[] args) {
        for (int i = 1; i <= 9; i++) {          // 行
            for (int j = 1; j <= i; j++) {      // 列，只到 i
                System.out.printf("%d×%d=%2d  ", j, i, i * j);
            }
            System.out.println();
        }
    }
}
```

## 示例 2：while 与 do-while 的差别

```java
public class WhileDemo {
    public static void main(String[] args) {
        int n = 5;
        while (n < 3) {                 // 条件一开始就 false，一次都不执行
            System.out.println("while 执行");
            n++;
        }

        int m = 5;
        do {
            System.out.println("do-while 执行一次，m=" + m);   // 至少执行一次
            m++;
        } while (m < 3);                // 注意分号

        // 求 1~100 的和
        int sum = 0, i = 1;
        while (i <= 100) {
            sum += i;
            i++;
        }
        System.out.println(sum);        // 5050
    }
}
```

## 示例 3：break、continue、带标签一次跳两层

```java
public class JumpDemo {
    public static void main(String[] args) {
        // break：跳出当前循环
        for (int i = 0; i < 5; i++) {
            if (i == 3) break;
            System.out.print(i + " ");      // 0 1 2
        }
        System.out.println();

        // continue：跳过本次
        for (int i = 0; i < 5; i++) {
            if (i % 2 == 0) continue;
            System.out.print(i + " ");      // 1 3
        }
        System.out.println();

        // 标签：一次跳出两层
        outer:
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (i * j > 2) break outer;
                System.out.print(i + "" + j + " ");   // 00 01 02 10 11 12 20 21
            }
        }
        System.out.println();
    }
}
```

## 示例 4：两个真实场景

```java
public class LoopUse {
    public static void main(String[] args) {
        // 场景1：判断素数
        int num = 97;
        boolean isPrime = true;
        for (int i = 2; i <= Math.sqrt(num); i++) {
            if (num % i == 0) {
                isPrime = false;
                break;
            }
        }
        System.out.println(num + (isPrime ? " 是素数" : " 不是素数"));

        // 场景2：倒序遍历删除元素（避免下标错乱）
        int[] arr = {1, 2, 3, 4, 5, 6};
        int[] copy = arr.clone();
        int len = copy.length;
        for (int i = len - 1; i >= 0; i--) {
            if (copy[i] % 2 == 0) {
                // 演示用：标记为 0 代替删除
                System.out.print(copy[i] + " ");   // 6 4 2
            }
        }
    }
}
```

## 容易踩的坑

- `for (int i = 0; i < n; i--)` 步进写反 → 死循环。
- `while` 里忘了改条件变量 → 死循环。
- `do-while` 漏分号 → 编译错误。
- 增强 for 里改元素无效（改的是副本）。
- `break` 只跳出**一层**，多层用标签。

## 对应考点

- 编程题：九九乘法表、素数、求和
- 程序阅读：带标签 break 的输出
- 填空：do-while 的分号
- 判断：while 至少执行一次（错）
