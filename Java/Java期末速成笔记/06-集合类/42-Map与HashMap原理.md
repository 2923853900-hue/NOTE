# 42 Map 与 HashMap 原理

> **一句话理解**：Map 是"字典"——给一个键，换一个值；HashMap 是最快的那本，底下是"数组 + 链表 + 红黑树"。

## 核心要点

| 方法 | 作用 |
|---|---|
| `put(k, v)` | 存/覆盖 |
| `get(k)` | 取，没有返回 null |
| `getOrDefault(k, d)` | 取，没有返回默认值 |
| `containsKey / containsValue` | 判断 |
| `remove(k)` | 删 |
| `keySet / values / entrySet` | 三种遍历入口 |

### HashMap 关键数字（必背）

| 参数 | 值 |
|---|---|
| 默认初始容量 | 16 |
| 负载因子 | 0.75 |
| 扩容 | 2 倍 |
| 树化阈值 | 链表 ≥ 8 且容量 ≥ 64 |
| 退化阈值 | 树节点 ≤ 6 |

**put 流程**：算 hash → 定下标 → 空则放 → 有则 equals 比（相同覆盖，不同挂链表）→ 链表到 8 转树 → 超过 0.75 扩容。

## 示例 1：基本操作

```java
import java.util.*;

public class MapBasic {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("语文", 90);
        map.put("数学", 95);
        map.put("英语", 88);
        map.put("语文", 92);                      // 键存在 → 覆盖

        System.out.println(map.get("数学"));        // 95
        System.out.println(map.get("物理"));        // null
        System.out.println(map.getOrDefault("物理", 0));   // 0
        System.out.println(map.containsKey("英语"));      // true
        System.out.println(map.size());                   // 3

        map.remove("英语");
        System.out.println(map.keySet());         // [语文, 数学]
        System.out.println(map.values());         // [92, 95]
    }
}
```

## 示例 2：三种遍历

```java
import java.util.*;

public class MapLoop {
    public static void main(String[] args) {
        Map<String, Integer> map = new HashMap<>();
        map.put("a", 1);
        map.put("b", 2);

        // 1. 遍历键
        for (String k : map.keySet()) {
            System.out.println(k + " = " + map.get(k));
        }

        // 2. 遍历键值对（推荐，只查一次）
        for (Map.Entry<String, Integer> e : map.entrySet()) {
            System.out.println(e.getKey() + " = " + e.getValue());
        }

        // 3. forEach
        map.forEach((k, v) -> System.out.println(k + " → " + v));
    }
}
```

## 示例 3：词频统计（最常考的集合题）

```java
import java.util.*;

public class WordCount {
    public static void main(String[] args) {
        String text = "apple banana apple cherry banana apple";
        String[] words = text.split(" ");

        Map<String, Integer> count = new HashMap<>();
        for (String w : words) {
            count.put(w, count.getOrDefault(w, 0) + 1);
        }

        System.out.println(count);   // {banana=2, cherry=1, apple=3}

        // 按次数降序输出
        count.entrySet().stream()
                .sorted((a, b) -> b.getValue() - a.getValue())
                .forEach(e -> System.out.println(e.getKey() + " : " + e.getValue()));
    }
}
```

## 示例 4：模拟 HashMap 的 put 思路（手写简化版）

```java
public class MiniMap {
    private static class Node {
        int key, value;
        Node next;
        Node(int key, int value, Node next) {
            this.key = key; this.value = value; this.next = next;
        }
    }

    private Node[] table = new Node[16];      // 数组
    private int size;

    public void put(int key, int value) {
        int idx = (key & 0x7fffffff) % table.length;    // 算下标
        for (Node n = table[idx]; n != null; n = n.next) {
            if (n.key == key) {                // 键相同 → 覆盖
                n.value = value;
                return;
            }
        }
        table[idx] = new Node(key, value, table[idx]);  // 头插链表
        size++;
    }

    public Integer get(int key) {
        int idx = (key & 0x7fffffff) % table.length;
        for (Node n = table[idx]; n != null; n = n.next) {
            if (n.key == key) return n.value;
        }
        return null;
    }

    public static void main(String[] args) {
        MiniMap m = new MiniMap();
        m.put(1, 100);
        m.put(17, 200);      // 与 1 同桶（16 取模相同）
        m.put(1, 300);       // 覆盖

        System.out.println(m.get(1));    // 300
        System.out.println(m.get(17));   // 200
        System.out.println(m.get(99));   // null
    }
}
```

**这段代码就是 HashMap 的骨架**：数组定位置、链表解决冲突、equals 判重复、超阈值扩容。

## 示例 5：HashMap / Hashtable / ConcurrentHashMap

```java
import java.util.*;
import java.util.concurrent.*;

public class MapTypes {
    public static void main(String[] args) {
        Map<String, String> hash = new HashMap<>();
        hash.put(null, "允许 null 键");        // ✅
        hash.put("k", null);                  // ✅ 允许 null 值
        System.out.println(hash.get(null));

        // Hashtable 不允许 null
        Hashtable<String, String> table = new Hashtable<>();
        try {
            table.put(null, "x");
        } catch (NullPointerException e) {
            System.out.println("Hashtable 不允许 null 键");
        }

        // ConcurrentHashMap 线程安全，也不允许 null
        ConcurrentHashMap<String, Integer> cm = new ConcurrentHashMap<>();
        cm.put("a", 1);
        System.out.println(cm.get("a"));

        // LinkedHashMap 保留插入顺序
        Map<String, Integer> lm = new LinkedHashMap<>();
        lm.put("c", 3); lm.put("a", 1); lm.put("b", 2);
        System.out.println(lm.keySet());       // [c, a, b]

        // TreeMap 按键排序
        Map<Integer, String> tm = new TreeMap<>();
        tm.put(5, "e"); tm.put(1, "a");
        System.out.println(tm.keySet());       // [1, 5]
    }
}
```

## 容易踩的坑

- `get` 返回 null 有两种含义：键不存在，或值就是 null。要区分用 `containsKey`。
- 用自定义对象当键，必须重写 hashCode + equals。
- 遍历 map 时 remove 要用 `Iterator.remove()` 或 `map.remove` 之后别再用旧迭代器。
- HashMap 不保证顺序，要顺序用 LinkedHashMap。
- 初始容量给 100 时，实际会变成 128（2 的幂）。

## 对应考点

- 编程题：词频统计、按值排序
- 简答：HashMap 底层结构、put 流程、扩容机制
- 填空：默认容量 16、负载因子 0.75、树化阈值 8
