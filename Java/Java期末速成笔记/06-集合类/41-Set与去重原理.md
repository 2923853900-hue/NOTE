# 41 Set 与去重原理

> **一句话理解**：Set 是"不许重复"的袋子，判重靠两步——先算哈希找桶（hashCode），再比内容（equals）。

## 核心要点

| 类型 | 顺序 | 底层 | 用途 |
|---|---|---|---|
| `HashSet` | 无序 | 哈希表 | 一般去重，最快 |
| `LinkedHashSet` | 插入顺序 | 哈希 + 链表 | 去重且要有序 |
| `TreeSet` | 排序后 | 红黑树 | 去重且要排序 |

**去重两步**：`hashCode()` 定位桶 → 桶内用 `equals()` 逐个比。
→ 自定义对象要去重，**必须同时重写 hashCode 和 equals**。

## 示例 1：基本去重

```java
import java.util.*;

public class SetBasic {
    public static void main(String[] args) {
        Set<String> set = new HashSet<>();
        set.add("苹果");
        set.add("香蕉");
        set.add("苹果");              // 重复，加不进去（add 返回 false）

        System.out.println(set.size());            // 2
        System.out.println(set.contains("苹果"));   // true
        set.remove("香蕉");
        System.out.println(set);                    // [苹果]

        System.out.println(set.add("橙子"));        // true
        System.out.println(set.add("橙子"));        // false
    }
}
```

## 示例 2：自定义对象去重（必须重写两方法）

```java
import java.util.*;

class Student {
    private String name;
    private int age;

    Student(String name, int age) { this.name = name; this.age = age; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        Student s = (Student) o;
        return age == s.age && Objects.equals(name, s.name);
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }

    @Override
    public String toString() { return name + "/" + age; }
}

public class SetObj {
    public static void main(String[] args) {
        Set<Student> set = new HashSet<>();
        set.add(new Student("小明", 19));
        set.add(new Student("小明", 19));   // 内容相同 → 去重
        set.add(new Student("小红", 19));

        System.out.println(set.size());      // 2
        System.out.println(set);
    }
}
```

## 示例 3：只重写 equals 的后果（对比实验）

```java
import java.util.*;

class Bad {
    String id;
    Bad(String id) { this.id = id; }

    @Override
    public boolean equals(Object o) {
        return o instanceof Bad && id.equals(((Bad) o).id);
    }
    // 故意不写 hashCode
}

class Good {
    String id;
    Good(String id) { this.id = id; }

    @Override
    public boolean equals(Object o) {
        return o instanceof Good && id.equals(((Good) o).id);
    }

    @Override
    public int hashCode() { return id.hashCode(); }
}

public class CompareHash {
    public static void main(String[] args) {
        Set<Bad> bad = new HashSet<>();
        bad.add(new Bad("A1"));
        bad.add(new Bad("A1"));
        System.out.println("只重写 equals：" + bad.size());     // 2，去重失败

        Set<Good> good = new HashSet<>();
        good.add(new Good("A1"));
        good.add(new Good("A1"));
        System.out.println("两个都重写：" + good.size());        // 1
    }
}
```

## 示例 4：LinkedHashSet 与 TreeSet

```java
import java.util.*;

public class SetKinds {
    public static void main(String[] args) {
        Set<String> hash = new HashSet<>();
        hash.add("c"); hash.add("a"); hash.add("b");
        System.out.println("HashSet: " + hash);          // 顺序不保证

        Set<String> linked = new LinkedHashSet<>();
        linked.add("c"); linked.add("a"); linked.add("b");
        System.out.println("LinkedHashSet: " + linked);   // [c, a, b]

        Set<Integer> tree = new TreeSet<>();
        tree.add(5); tree.add(1); tree.add(3);
        System.out.println("TreeSet: " + tree);           // [1, 3, 5]
        System.out.println(tree.first());                 // 1
        System.out.println(tree.last());                  // 5
        System.out.println(tree.headSet(3));              // [1]
        System.out.println(tree.tailSet(3));              // [3, 5]

        // TreeSet 存自定义对象：必须能比较
        Set<Student> byAge = new TreeSet<>((a, b) -> b.age - a.age);   // 自定义比较器
        byAge.add(new Student("小明", 19));
        byAge.add(new Student("小红", 18));
        System.out.println(byAge);
    }
}
```

## 示例 5：用 Set 做两个集合的运算

```java
import java.util.*;

public class SetOps {
    public static void main(String[] args) {
        Set<Integer> a = new HashSet<>(Arrays.asList(1, 2, 3, 4));
        Set<Integer> b = new HashSet<>(Arrays.asList(3, 4, 5));

        Set<Integer> union = new HashSet<>(a);
        union.addAll(b);                    // 并集 [1,2,3,4,5]
        System.out.println("并集：" + union);

        Set<Integer> inter = new HashSet<>(a);
        inter.retainAll(b);                 // 交集 [3,4]
        System.out.println("交集：" + inter);

        Set<Integer> diff = new HashSet<>(a);
        diff.removeAll(b);                  // 差集 [1,2]
        System.out.println("差集：" + diff);
    }
}
```

## 容易踩的坑

- 自定义对象只重写 equals 不重写 hashCode → 去重失败。
- 去重时对象的属性被修改了（参与哈希的属性）→ 找不到了。
- `TreeSet` 存不可比较对象 → `ClassCastException`。
- HashSet 允许一个 null，TreeSet 不允许 null（除非自定义比较器）。
- 以为 HashSet 有顺序（没有，要顺序用 LinkedHashSet）。

## 对应考点

- 简答：HashSet 如何去重
- 编程题：去重、求交集/并集
- 选择：三种 Set 的顺序与性能
