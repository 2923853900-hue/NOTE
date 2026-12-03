# 35 注解、反射与 var

> **一句话理解**：注解是贴在代码上的"标签"（给编译器或框架看）；反射是运行期"看穿"类的透视眼；`var` 只是让编译器帮你推断类型，不是弱类型。

## 核心要点

### 注解

| 注解 | 作用 |
|---|---|
| `@Override` | 检查是否真的重写 |
| `@Deprecated` | 标记过时 |
| `@SuppressWarnings` | 压制警告 |
| `@Target` | 元注解：能贴在哪 |
| `@Retention` | 元注解：保留到哪个阶段 |

### 反射三件套

```java
Class<?> c = Class.forName("全类名");   // 拿 Class
Object o = c.getDeclaredConstructor().newInstance();  // 造对象
c.getMethod("方法名").invoke(o);          // 调方法
```

### var

只能用于**局部变量**且有初始值，编译期就定死类型。

## 示例 1：自定义注解 + 反射读取

```java
import java.lang.annotation.*;
import java.lang.reflect.Method;

@Retention(RetentionPolicy.RUNTIME)       // 保留到运行期，反射才能读到
@Target(ElementType.METHOD)               // 只能贴方法
@interface Info {
    String value() default "无说明";
    int level() default 1;
}

class Service {
    @Info(value = "保存用户", level = 3)
    public void save() { System.out.println("执行 save"); }

    @Info
    public void other() { }
}

public class AnnoDemo {
    public static void main(String[] args) throws Exception {
        Class<Service> c = Service.class;
        for (Method m : c.getDeclaredMethods()) {
            Info info = m.getAnnotation(Info.class);
            if (info != null) {
                System.out.println(m.getName() + " → " + info.value() + "，级别 " + info.level());
            }
        }
        // save → 保存用户，级别 3
        // other → 无说明，级别 1
    }
}
```

## 示例 2：反射造对象、改私有属性

```java
import java.lang.reflect.Field;

class User {
    private String name = "默认";
    public int getLen() { return name.length(); }
}

public class ReflectDemo {
    public static void main(String[] args) throws Exception {
        Class<?> c = Class.forName("User");            // 1. 拿 Class
        Object u = c.getDeclaredConstructor().newInstance();   // 2. 造对象

        Field f = c.getDeclaredField("name");          // 3. 拿私有属性
        f.setAccessible(true);                          //    突破 private
        System.out.println(f.get(u));                   // 默认
        f.set(u, "小明");                               // 4. 改值
        System.out.println(f.get(u));                   // 小明

        Object len = c.getMethod("getLen").invoke(u);   // 5. 调方法
        System.out.println(len);                        // 2
    }
}
```

## 示例 3：var 的能与不能

```java
import java.util.*;

public class VarDemo {
    public static void main(String[] args) {
        var n = 10;                              // int
        var s = "abc";                           // String
        var list = new ArrayList<String>();      // ArrayList<String>
        var map = new HashMap<String, Integer>();

        list.add("x");
        System.out.println(n + s + list.size() + map.size());

        // ❌ 以下都不能用
        // var x;                没初始值
        // var y = null;         推不出类型
        // 方法参数、返回值、成员变量也不能用 var
    }
}
```

**注意**：`var` 推断出的类型编译期就固定，后面不能再赋别的类型。

## 示例 4：注解的真实用途（替代常量）

```java
import java.lang.annotation.*;

@Retention(RetentionPolicy.RUNTIME)
@interface Range {
    int min() default 0;
    int max() default 100;
}

class Score {
    @Range(min = 0, max = 150)
    int value;

    Score(int v) { value = v; }
}

public class RangeCheck {
    public static void main(String[] args) throws Exception {
        Score s = new Score(120);
        var f = Score.class.getDeclaredField("value");
        Range r = f.getAnnotation(Range.class);
        System.out.println("合法范围：" + r.min() + "~" + r.max());
        System.out.println("当前值：" + s.value + (s.value <= r.max() ? " 合法" : " 越界"));
    }
}
```

## 容易踩的坑

- 注解没加 `@Retention(RUNTIME)`，反射读不到（默认是 CLASS）。
- `getDeclaredField` 只能拿本类声明的字段，父类要用 `getField`（仅 public）。
- 反射改 private 必须先 `setAccessible(true)`。
- `var` 不是 JS 的 var，类型一旦推断就固定。
- 反射性能低，日常代码别乱用。

## 对应考点

- 选择：`@Override`、`@Deprecated` 的作用
- 填空：`@Retention` 的三种取值
- 判断：`var` 让 Java 变成弱类型（错）
