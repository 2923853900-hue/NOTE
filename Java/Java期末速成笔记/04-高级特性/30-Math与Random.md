# 30 Math 与 Random

> **一句话理解**：Math 提供一堆数学函数（绝对值、幂、开方、取整），Random 负责造随机数——考试最爱考"四种取整的区别"。

## 核心要点

| 方法 | 作用 | 返回值 |
|---|---|---|
| `Math.abs(x)` | 绝对值 | 同类型 |
| `Math.max/min(a,b)` | 最大/最小 | 同类型 |
| `Math.pow(a,b)` | a 的 b 次方 | double |
| `Math.sqrt(x)` | 平方根 | double |
| `Math.round(x)` | 四舍五入 | **long** |
| `Math.ceil(x)` | 向上取整 | double |
| `Math.floor(x)` | 向下取整 | double |
| `Math.random()` | `[0,1)` 随机小数 | double |

`Random.nextInt(n)` 返回 `[0, n)`。

## 示例 1：四种取整的区别（必考）

```java
public class RoundDemo {
    public static void main(String[] args) {
        double[] nums = {3.4, 3.5, 3.6, -3.4, -3.5, -3.6};

        for (double x : nums) {
            System.out.printf("%.1f → round=%d, ceil=%.1f, floor=%.1f%n",
                    x, Math.round(x), Math.ceil(x), Math.floor(x));
        }
        // 3.4 → 3, 4.0, 3.0
        // 3.5 → 4, 4.0, 3.0
        // 3.6 → 4, 4.0, 3.0
        // -3.4 → -3, -3.0, -4.0   ← ceil 向"大"取，-3 比 -4 大
        // -3.5 → -3, -3.0, -4.0
        // -3.6 → -4, -3.0, -4.0
    }
}
```

**记忆**：`ceil` 天花板（向上），`floor` 地板（向下），负数时方向别搞反。

## 示例 2：常用数学计算

```java
public class MathUse {
    public static void main(String[] args) {
        System.out.println(Math.abs(-5));        // 5
        System.out.println(Math.max(3, 9));      // 9
        System.out.println(Math.min(3, 9));      // 3
        System.out.println(Math.pow(2, 10));     // 1024.0
        System.out.println(Math.sqrt(16));      // 4.0
        System.out.println(Math.PI);             // 3.141592653589793
        System.out.println(Math.E);

        // 判断完全平方数
        int n = 144;
        int r = (int) Math.sqrt(n);
        System.out.println(r * r == n ? "是完全平方数" : "不是");
    }
}
```

## 示例 3：生成指定范围的随机数

```java
import java.util.Random;

public class RandomDemo {
    // [min, max] 闭区间
    static int randomInt(int min, int max) {
        return (int)(Math.random() * (max - min + 1)) + min;
    }

    public static void main(String[] args) {
        System.out.println(randomInt(1, 6));    // 模拟骰子

        Random r = new Random();
        System.out.println(r.nextInt(100));     // [0, 100)
        System.out.println(r.nextInt(50) + 1); // [1, 50]
        System.out.println(r.nextBoolean());
        System.out.println(r.nextDouble());     // [0, 1)

        // 固定种子：每次运行结果相同（便于测试）
        Random fixed = new Random(42);
        System.out.println(fixed.nextInt(100));

        // 从数组里随机挑一个
        String[] names = {"小明", "小红", "小刚"};
        System.out.println(names[r.nextInt(names.length)]);
    }
}
```

**公式**：`(int)(Math.random() * (max - min + 1)) + min`，少写 `+1` 就取不到 max。

## 示例 4：造验证码

```java
import java.util.Random;

public class Captcha {
    public static void main(String[] args) {
        String chars = "abcdefghijklmnopqrstuvwxyz0123456789";
        Random r = new Random();
        StringBuilder sb = new StringBuilder();

        for (int i = 0; i < 6; i++) {
            sb.append(chars.charAt(r.nextInt(chars.length())));
        }
        System.out.println("验证码：" + sb);
    }
}
```

## 容易踩的坑

- `Math.round(3.5)` 返回 **long**，赋给 int 要强转。
- `Math.round(-3.5)` 结果是 **-3**（不是 -4），因为它是"加 0.5 后向下取整"。
- `Math.random()` 永远取不到 1。
- `r.nextInt(n)` 的 n 必须为正数，否则抛 `IllegalArgumentException`。
- `Math.sqrt` 返回 double，判断整数时要强转后再平方验证。

## 对应考点

- 填空：`ceil`/`floor`/`round` 的区别
- 编程题：随机数、验证码、骰子
- 选择：`Math.round(3.5)` 的类型（long）
