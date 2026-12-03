# 27 Object 类三大方法

> **一句话理解**：`Object` 是所有类的老祖宗，它有三个方法最常考：`toString`（打印时自动调）、`equals`（比内容）、`hashCode`（算"桶号"）。

## 核心要点

| 方法 | 默认行为 | 重写建议 |
|---|---|---|
| `toString()` | 返回 `类名@哈希值` | 返回有意义的内容 |
| `equals()` | 等价于 `==`（比地址） | 比关键属性 |
| `hashCode()` | 根据地址算 | 与 equals 保持一致 |

**铁律**：重写 `equals` 必须同时重写 `hashCode`，否则放进 HashSet/HashMap 会去重失败。

## 示例 1：toString 不重写 vs 重写

```java
class Student1 {
    String name = "小明";
}

class Student2 {
    String name;
    int age;

    Student2(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public String toString() {
        return "Student{name='" + name + "', age=" + age + "}";
    }
}

public class ToStringDemo {
    public static void main(String[] args) {
        System.out.println(new Student1());   // Student1@1b6d3586
        System.out.println(new Student2("小明", 19));   // Student{name='小明', age=19}
    }
}
```

## 示例 2：equals 的重写模板

```java
import java.util.Objects;

class Student {
    private String name;
    private int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                              // ① 同一对象
        if (o == null || getClass() != o.getClass()) return false; // ② 类型不同
        Student s = (Student) o;                                  // ③ 强转
        return age == s.age && Objects.equals(name, s.name);      // ④ 比关键属性
    }

    @Override
    public int hashCode() {
        return Objects.hash(name, age);
    }

    public static void main(String[] args) {
        Student a = new Student("小明", 19);
        Student b = new Student("小明", 19);

        System.out.println(a == b);        // false
        System.out.println(a.equals(b));   // true
        System.out.println(a.hashCode() == b.hashCode());   // true
    }
}
```

## 示例 3：只重写 equals 不重写 hashCode 的后果

```java
import java.util.HashSet;

class Bad {
    String id;

    Bad(String id) { this.id = id; }

    @Override
    public boolean equals(Object o) {
        if (!(o instanceof Bad)) return false;
        return id.equals(((Bad) o).id);
    }
    // 没有重写 hashCode
}

public class BadDemo {
    public static void main(String[] args) {
        HashSet<Bad> set = new HashSet<>();
        set.add(new Bad("A001"));
        set.add(new Bad("A001"));       // 内容相同，但 hashCode 不同

        System.out.println(set.size()); // 2，去重失败
    }
}
```

**修法**：加上 `@Override public int hashCode() { return id.hashCode(); }`，size 就会变 1。

## 示例 4：用 Objects 工具类避免空指针

```java
import java.util.Objects;

public class ObjectsDemo {
    public static void main(String[] args) {
        String a = null;
        String b = "abc";

        System.out.println(Objects.equals(a, b));      // false，不会空指针
        System.out.println(Objects.hashCode(a));        // 0
        System.out.println(Objects.toString(a, "默认")); // 默认
        System.out.println(Objects.requireNonNull(b).length());  // 3
        // Objects.requireNonNull(null);               // 抛 NullPointerException
    }
}
```

## 容易踩的坑

- `equals` 参数写成具体类（`equals(Student o)`）→ 这不是重写，是重载。
- 重写 equals 没重写 hashCode → HashSet/HashMap 行为错。
- `getClass() != o.getClass()` 与 `instanceof` 的选择：前者要求"完全同类"，后者允许子类。
- `toString` 里拼接大量字符串时注意性能（用 StringBuilder）。

## 对应考点

- 编程题：给类重写 toString、equals、hashCode
- 选择：equals 与 == 的区别
- 简答：为什么重写 equals 要重写 hashCode
