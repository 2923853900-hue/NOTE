# 34 Stream 流

> **一句话理解**：把集合变成一条流水线：筛（filter）→ 转（map）→ 排（sorted）→ 收（collect），最后一次性出结果。

## 核心要点

| 操作 | 类型 | 方法 |
|---|---|---|
| 中间操作（懒执行） | 返回 Stream | `filter`、`map`、`sorted`、`distinct`、`limit`、`skip` |
| 终止操作（触发计算） | 返回结果 | `collect`、`count`、`sum`、`max`、`min`、`forEach`、`reduce` |

**最重要一句**：没有终止操作，中间操作一个都不会执行。

## 示例 1：完整流水线

```java
import java.util.*;
import java.util.stream.Collectors;

public class Stream1 {
    public static void main(String[] args) {
        List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5, 6);

        List<Integer> result = nums.stream()
                .filter(n -> n % 2 == 0)        // 留偶数
                .map(n -> n * 10)               // 每个乘 10
                .sorted((a, b) -> b - a)        // 降序
                .collect(Collectors.toList());  // 收集

        System.out.println(result);             // [60, 40, 20]
    }
}
```

## 示例 2：统计四件套

```java
import java.util.*;

public class Stream2 {
    public static void main(String[] args) {
        List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5, 6);

        long count = nums.stream().filter(n -> n > 3).count();
        int sum = nums.stream().mapToInt(Integer::intValue).sum();
        Optional<Integer> max = nums.stream().max(Integer::compareTo);
        Optional<Integer> min = nums.stream().min(Integer::compareTo);

        System.out.println(count);          // 3
        System.out.println(sum);            // 21
        System.out.println(max.get());      // 6
        System.out.println(min.get());      // 1
    }
}
```

**Optional**：防止空指针的容器，用 `get()` 前最好 `isPresent()` 判断，或 `orElse(默认值)`。

## 示例 3：对象流的真实用法

```java
import java.util.*;
import java.util.stream.Collectors;

class Product {
    String name;
    double price;
    Product(String name, double price) { this.name = name; this.price = price; }
}

public class Stream3 {
    public static void main(String[] args) {
        List<Product> list = Arrays.asList(
                new Product("手机", 2999),
                new Product("耳机", 199),
                new Product("手环", 169),
                new Product("充电器", 69)
        );

        // 1. 千元以内，按价格升序，取名字
        List<String> cheap = list.stream()
                .filter(p -> p.price < 1000)
                .sorted(Comparator.comparingDouble(p -> p.price))
                .map(p -> p.name)
                .collect(Collectors.toList());
        System.out.println(cheap);          // [充电器, 手环, 耳机]

        // 2. 总价
        double total = list.stream().mapToDouble(p -> p.price).sum();
        System.out.println(total);          // 3436.0

        // 3. 拼接成字符串
        String names = list.stream().map(p -> p.name)
                .collect(Collectors.joining("、"));
        System.out.println(names);         // 手机、耳机、手环、充电器
    }
}
```

## 示例 4：去重、分组、取前几个

```java
import java.util.*;
import java.util.stream.Collectors;

public class Stream4 {
    public static void main(String[] args) {
        List<Integer> nums = Arrays.asList(1, 2, 2, 3, 3, 4, 5);

        // 去重
        System.out.println(nums.stream().distinct().collect(Collectors.toList()));
        // [1, 2, 3, 4, 5]

        // 分组：按奇偶分
        Map<Boolean, List<Integer>> g = nums.stream()
                .collect(Collectors.groupingBy(n -> n % 2 == 0));
        System.out.println(g.get(true));    // [2, 2, 4]

        // 求和（reduce 写法）
        int sum = nums.stream().reduce(0, Integer::sum);
        System.out.println(sum);           // 20

        // 取前 3 个 / 跳过前 2 个
        System.out.println(nums.stream().limit(3).collect(Collectors.toList()));
        System.out.println(nums.stream().skip(2).collect(Collectors.toList()));
    }
}
```

## 容易踩的坑

- 只写中间操作不写终止操作 → 什么都不发生。
- 流只能消费一次，第二次用抛 `IllegalStateException`。
- `map` 是"一对一转换"，`flatMap` 才是"一对多摊平"。
- `Optional.get()` 在空时抛 `NoSuchElementException`。
- 并行流 `parallelStream()` 里改共享变量会有线程安全问题。

## 对应考点

- 选择：哪些是中间操作、哪些是终止操作
- 编程题：用 Stream 筛选、排序、求和
- 简答：Stream 的懒执行
