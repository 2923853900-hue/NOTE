# 43 迭代器与 Collections 工具类

> **一句话理解**：迭代器是"集合的遍历遥控器"，用它可以边遍历边安全删除；Collections 是一箱"集合的瑞士军刀"（排序、反转、最值、只读包装）。

## 核心要点

### Iterator 三个方法

```java
Iterator<T> it = list.iterator();
it.hasNext();     // 还有下一个吗
it.next();        // 取下一个
it.remove();      // 删掉刚取出的那个（唯一安全的遍历删除方式）
```

### Collections 常用

| 方法 | 作用 |
|---|---|
| `sort(list)` | 排序（元素可比较） |
| `sort(list, cmp)` | 自定义排序 |
| `reverse` | 反转 |
| `max / min` | 最值 |
| `shuffle` | 随机打乱 |
| `swap` | 交换两个位置 |
| `unmodifiableList` | 变成只读 |
| `frequency` | 统计出现次数 |

## 示例 1：迭代器基本用法

```java
import java.util.*;

public class IteratorBasic {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(Arrays.asList("a", "b", "c"));

        Iterator<String> it = list.iterator();
        while (it.hasNext()) {
            String s = it.next();
            System.out.println(s);
        }

        // 迭代器只能遍历一次，想再遍历要重新拿
        Iterator<String> it2 = list.iterator();
        while (it2.hasNext()) {
            if (it2.next().equals("b")) it2.remove();   // 安全删除
        }
        System.out.println(list);       // [a, c]
    }
}
```

## 示例 2：三种遍历删除对比（含异常现场）

```java
import java.util.*;

public class RemoveCompare {
    public static void main(String[] args) {
        // ❌ 增强 for 删除 → ConcurrentModificationException
        List<String> l1 = new ArrayList<>(Arrays.asList("a", "b", "c"));
        try {
            for (String s : l1) {
                if (s.equals("b")) l1.remove(s);
            }
        } catch (ConcurrentModificationException e) {
            System.out.println("增强 for 删除失败：" + e.getClass().getSimpleName());
        }

        // ✅ 迭代器
        List<String> l2 = new ArrayList<>(Arrays.asList("a", "b", "c"));
        Iterator<String> it = l2.iterator();
        while (it.hasNext()) {
            if (it.next().equals("b")) it.remove();
        }
        System.out.println("迭代器后：" + l2);

        // ✅ removeIf（最简洁）
        List<String> l3 = new ArrayList<>(Arrays.asList("a", "b", "c"));
        l3.removeIf(s -> s.equals("b"));
        System.out.println("removeIf 后：" + l3);
    }
}
```

## 示例 3：Collections 排序与最值

```java
import java.util.*;

class Student {
    String name;
    int score;
    Student(String name, int score) { this.name = name; this.score = score; }
    @Override public String toString() { return name + ":" + score; }
}

public class CollectionsUse {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>(Arrays.asList(3, 1, 4, 1, 5));

        Collections.sort(nums);
        System.out.println(nums);                 // [1, 1, 3, 4, 5]

        Collections.reverse(nums);
        System.out.println(nums);                 // [5, 4, 3, 1, 1]

        System.out.println(Collections.max(nums));  // 5
        System.out.println(Collections.min(nums));  // 1
        System.out.println(Collections.frequency(nums, 1));   // 2

        Collections.shuffle(nums);
        System.out.println("打乱：" + nums);

        Collections.swap(nums, 0, 1);
        System.out.println("交换后：" + nums);

        // 自定义对象排序
        List<Student> list = new ArrayList<>(Arrays.asList(
                new Student("小明", 88), new Student("小红", 95), new Student("小刚", 72)));
        Collections.sort(list, (a, b) -> b.score - a.score);   // 降序
        System.out.println(list);
    }
}
```

## 示例 4：只读包装与空集合

```java
import java.util.*;

public class ReadOnly {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(Arrays.asList("a", "b"));
        List<String> readOnly = Collections.unmodifiableList(list);

        System.out.println(readOnly);          // [a, b]
        try {
            readOnly.add("c");                 // 抛异常
        } catch (UnsupportedOperationException e) {
            System.out.println("只读列表不能改");
        }

        // 注意：原列表改了，只读视图也会跟着变（是"视图"不是"副本"）
        list.add("c");
        System.out.println(readOnly);          // [a, b, c]

        // 空集合（避免返回 null）
        List<String> empty = Collections.emptyList();
        System.out.println(empty.size());      // 0

        // 单元素集合
        Set<String> single = Collections.singleton("only");
        System.out.println(single);
    }
}
```

## 示例 5：Iterator 与增强 for 的区别

```java
import java.util.*;

public class IterVsFor {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);

        // 增强 for 底层也是迭代器，只是看不到
        int sum = 0;
        for (int v : list) sum += v;
        System.out.println("和：" + sum);

        // 需要删除时只能用显式迭代器（或 removeIf）
        List<Integer> copy = new ArrayList<>(list);
        Iterator<Integer> it = copy.iterator();
        while (it.hasNext()) {
            if (it.next() % 2 == 0) it.remove();
        }
        System.out.println("删偶数后：" + copy);   // [1, 3, 5]
    }
}
```

## 容易踩的坑

- 一个迭代器遍历到末尾后再 `next()` → `NoSuchElementException`。
- 循环里连续调两次 `next()`，会跳过元素。
- `Collections.unmodifiableList` 是视图，原集合改了它也会变。
- `Collections.sort` 对不可变列表（`List.of`）会抛异常。
- 对 `Arrays.asList` 的结果 `add` 抛 `UnsupportedOperationException`。

## 对应考点

- 编程题：遍历删除、排序、统计
- 选择：哪种删除方式安全
- 填空：`UnsupportedOperationException` 的触发场景
