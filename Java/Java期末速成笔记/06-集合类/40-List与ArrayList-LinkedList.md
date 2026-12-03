# 40 List 与 ArrayList / LinkedList

> **一句话理解**：List 是"有下标、能重复"的容器；ArrayList 像一排连着的柜子（查快、中间插队慢），LinkedList 像手拉手的队伍（插队快、找第几个慢）。

## 核心要点

**集合体系**：

```
Collection
├── List（有序、可重复、有下标）
│   ├── ArrayList   数组，查快
│   ├── LinkedList  双向链表，增删快
│   └── Vector      古老、线程安全
└── Set（无序、不可重复）
Map（键值对）
```

ArrayList 关键数字：默认容量 **10**、扩容 **1.5 倍**、首次 add 才分配数组。

## 示例 1：增删改查一套

```java
import java.util.*;

public class ListBasic {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("苹果");
        list.add("香蕉");
        list.add(1, "橙子");                 // 插到下标 1
        System.out.println(list);            // [苹果, 橙子, 香蕉]

        System.out.println(list.get(0));     // 苹果
        System.out.println(list.size());     // 3
        System.out.println(list.contains("香蕉"));   // true
        System.out.println(list.indexOf("香蕉"));    // 2

        list.set(0, "西瓜");                 // 替换
        System.out.println(list);            // [西瓜, 橙子, 香蕉]

        list.remove("香蕉");                 // 按内容删
        System.out.println(list);            // [西瓜, 橙子]

        list.clear();
        System.out.println(list.isEmpty());  // true
    }
}
```

## 示例 2：remove(int) 与 remove(Object) 的歧义（必考）

```java
import java.util.*;

public class RemoveTrap {
    public static void main(String[] args) {
        List<Integer> nums = new ArrayList<>();
        nums.add(10);       // 下标 0
        nums.add(20);       // 下标 1
        nums.add(30);       // 下标 2

        nums.remove(1);                        // 删"下标 1" → 删除 20
        System.out.println(nums);               // [10, 30]

        nums.remove(Integer.valueOf(30));      // 删"内容 30"
        System.out.println(nums);               // [10]
    }
}
```

**记忆**：传 `int` → 下标版本；传 `Integer` 对象 → 内容版本。

## 示例 3：遍历删除的三种正确姿势

```java
import java.util.*;

public class RemoveWhileLoop {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(Arrays.asList("a", "b", "c", "b"));

        // ❌ 错误：增强 for 里 remove → ConcurrentModificationException
        // for (String s : list) if (s.equals("b")) list.remove(s);

        // ✅ 方案1：迭代器
        Iterator<String> it = list.iterator();
        while (it.hasNext()) {
            if (it.next().equals("b")) it.remove();
        }
        System.out.println(list);        // [a, c]

        // ✅ 方案2：倒序下标
        List<String> l2 = new ArrayList<>(Arrays.asList("a", "b", "c", "b"));
        for (int i = l2.size() - 1; i >= 0; i--) {
            if (l2.get(i).equals("b")) l2.remove(i);
        }
        System.out.println(l2);          // [a, c]

        // ✅ 方案3：removeIf
        List<String> l3 = new ArrayList<>(Arrays.asList("a", "b", "c", "b"));
        l3.removeIf(s -> s.equals("b"));
        System.out.println(l3);          // [a, c]
    }
}
```

## 示例 4：LinkedList 当栈 / 队列用

```java
import java.util.*;

public class LinkedListUse {
    public static void main(String[] args) {
        LinkedList<String> linked = new LinkedList<>();
        linked.add("a");
        linked.addFirst("start");
        linked.addLast("end");
        System.out.println(linked);        // [start, a, end]

        // 当栈
        linked.push("x");                  // 压栈（头部）
        System.out.println(linked.pop());  // x

        // 当队列
        linked.offer("y");                  // 入队（尾部）
        System.out.println(linked.poll());  // start（头部）

        System.out.println(linked.getFirst());
        System.out.println(linked.getLast());
    }
}
```

## 示例 5：ArrayList vs LinkedList 性能对比

```java
import java.util.*;

public class PerfCompare {
    public static void main(String[] args) {
        final int N = 100000;

        List<Integer> array = new ArrayList<>();
        long t1 = System.currentTimeMillis();
        for (int i = 0; i < N; i++) array.add(0, i);      // 头部插入，数组要挪
        long t2 = System.currentTimeMillis();
        System.out.println("ArrayList 头部插入：" + (t2 - t1) + " ms");

        List<Integer> linked = new LinkedList<>();
        long t3 = System.currentTimeMillis();
        for (int i = 0; i < N; i++) linked.add(0, i);     // 链表只改指针
        long t4 = System.currentTimeMillis();
        System.out.println("LinkedList 头部插入：" + (t4 - t3) + " ms");
    }
}
```

| 对比 | ArrayList | LinkedList |
|---|---|---|
| 取第 i 个 | **快 O(1)** | 慢 O(n) |
| 头/中插入删除 | 慢 | **快** |
| 内存 | 少 | 多（存指针） |
| 适用 | 查多改少 | 增删多 |

## 容易踩的坑

- `remove(1)` 删下标，不是删元素 1。
- 增强 for 里 remove → `ConcurrentModificationException`。
- `new ArrayList<>(10)` 只是定容量，`size()` 还是 0。
- `Arrays.asList` 返回固定长度，`add` 抛 `UnsupportedOperationException`。
- 用 `List.of()` 创建的是**完全不可变**列表，改也不行。

## 对应考点

- 编程题：List 增删改查、统计
- 程序阅读：remove 两个重载的结果
- 简答：ArrayList 与 LinkedList 区别
