# Java private 与 protected 对比

> 访问修饰符专题 · 用图表讲清楚两者的区别与访问规则

## 目录

- [一、一句话核心区别](#一一句话核心区别)
- [二、四种访问修饰符总览](#二四种访问修饰符总览)
- [三、访问范围判定流程](#三访问范围判定流程)
- [四、private 详解](#四private-详解)
- [五、protected 详解](#五protected-详解)
- [六、核心差异对比表](#六核心差异对比表)
- [七、跨包访问规则（重点）](#七跨包访问规则重点)
- [八、典型应用场景](#八典型应用场景)
- [九、完整示例](#九完整示例)
- [十、常见易错点](#十常见易错点)

---

## 一、一句话核心区别

| 修饰符 | 一句话 |
|---|---|
| `private` | **只有自己能访问**——把成员彻底藏起来，实现强封装 |
| `protected` | **自家人 + 外地子类能访问**——对外隐藏，但给子类留了口子 |

两者都用于**封装**，区别在于"给不给子类访问权"：

```
访问范围（从小到大）
private  ⊂  默认(package-private)  ⊂  protected  ⊂  public
  自己        自己 + 同包       自己+同包+跨包子类     所有人
```

---

## 二、四种访问修饰符总览

| 访问位置 | `public` | `protected` | 默认(package-private) | `private` |
|---|:---:|:---:|:---:|:---:|
| 同一个类中 | ✅ | ✅ | ✅ | ✅ |
| 同一个包的其他类 | ✅ | ✅ | ✅ | ❌ |
| 不同包的**子类** | ✅ | ✅ | ❌ | ❌ |
| 不同包的**非子类** | ✅ | ❌ | ❌ | ❌ |

> 关键差异格：**不同包的子类**——`protected` ✅，`private` ❌。这是两者最本质的区别。

### 可见范围嵌套关系（Mermaid）

```mermaid
flowchart LR
    PUB["public<br/>所有人"] -->|包含| PRO["protected<br/>同包 + 跨包子类"]
    PRO -->|包含| DEF["默认权限<br/>同包"]
    DEF -->|包含| PRI["private<br/>仅本类"]
    style PUB fill:#e4f0ff,stroke:#06c
    style PRI fill:#ffe4e4,stroke:#d00
```

---

## 三、访问范围判定流程

判断某个成员能否被访问，按下面的流程走（Mermaid 流程图）：

```mermaid
flowchart TD
    A["访问 private/protected 成员"] --> B{"在同一个类中?"}
    B -->|是| OK["✅ 都可访问"]
    B -->|否| C{"成员是 private?"}
    C -->|是| NO["❌ 不可访问"]
    C -->|否| D{"在同一个包中?"}
    D -->|是| OK2["✅ protected 可访问"]
    D -->|否| E{"是子类且通过子类引用访问?"}
    E -->|是| OK3["✅ protected 可访问"]
    E -->|否| NO2["❌ 不可访问"]

    style OK fill:#d4edda,stroke:#28a745
    style OK2 fill:#d4edda,stroke:#28a745
    style OK3 fill:#d4edda,stroke:#28a745
    style NO fill:#f8d7da,stroke:#dc3545
    style NO2 fill:#f8d7da,stroke:#dc3545
```

**读图要点**：`private` 在流程第二步就被拦下（只要不在本类就不可访问）；`protected` 能走到后面，在"同包"或"跨包子类 + 子类引用"两个分支通过。

---

## 四、private 详解

### 语义

`private` 是**最严格的访问级别**：成员只在声明它的类内部可见，外界（包括子类、同包的类）一律不可见。

### 能修饰的目标

| 目标 | 能否用 private |
|---|:---:|
| 成员变量 | ✅ |
| 成员方法 | ✅ |
| 构造方法 | ✅ |
| 内部类 | ✅ |
| 外部类（顶层） | ❌ |
| 局部变量 | ❌ |
| 接口方法 | ❌（Java 9+ 可有 private 方法） |

### 典型用法

```java
public class Student {
    private String name;              // 字段私有
    private int age;

    public String getName() { return name; }   // 通过 public 方法对外暴露
    public void setAge(int age) {
        if (age >= 0 && age <= 150) this.age = age;  // setter 中校验
    }

    private void validate() { }       // 私有方法：内部辅助逻辑
    private Student() { }             // 私有构造：单例/工具类
}
```

### 与继承的关系（Mermaid 类图）

```mermaid
classDiagram
    class Parent {
        -String privateField
        -privateMethod()
        +publicMethod()
    }
    class Child {
        +test()
    }
    Parent <|-- Child : extends（private 成员不可见）

    note for Child "子类看不到父类的 private 成员\n同名方法不是重写，而是新方法"
```

---

## 五、protected 详解

### 语义

`protected` 有**两层可见性**：

1. 同包内：任何类都能访问（和默认权限一样）；
2. 跨包：只有该类的子类能访问，且有访问方式限制。

### 能修饰的目标

| 目标 | 能否用 protected |
|---|:---:|
| 成员变量 | ✅ |
| 成员方法 | ✅ |
| 构造方法 | ✅ |
| 内部类 | ✅ |
| 外部类（顶层） | ❌ |
| 局部变量 | ❌ |

### 典型用法

```java
package com.a;
public class Animal {
    protected String name = "动物";          // 给子类用
    protected void eat() { }                 // 给子类用/重写
}

package com.b;
public class Dog extends Animal {
    public void show() {
        System.out.println(this.name);   // ✅ 跨包子类可访问
    }
}
```

### 跨包子类的访问限制（Mermaid）

```mermaid
flowchart LR
    subgraph pkgA["包 com.a"]
        P["Parent<br/>protected 成员"]
    end
    subgraph pkgB["包 com.b"]
        C["Child extends Parent"]
        CR["Child 类型引用"]
        PR["Parent 类型引用"]
    end
    P -->|"this / 子类引用"| C
    C --> CR
    C -.->|"❌ 编译错误"| PR
    style CR fill:#d4edda,stroke:#28a745
    style PR fill:#f8d7da,stroke:#dc3545
```

---

## 六、核心差异对比表

| 对比项 | `private` | `protected` |
|---|---|---|
| 可见范围 | 仅本类 | 同包 + 跨包子类 |
| 子类能否访问 | ❌ 不能 | ✅ 能（跨包有限制） |
| 同包其他类能否访问 | ❌ 不能 | ✅ 能 |
| 是否被继承 | ❌ 不被继承 | ✅ 被继承 |
| 方法能否被重写 | ❌ 不能（同名是新方法） | ✅ 能 |
| 重写时权限变化 | 不适用 | 子类权限 ≥ 父类 |
| 封装强度 | 最强 | 中等 |
| 典型用途 | 字段私有、内部实现 | 留给子类的扩展点 |
| 设计意图 | "外人别碰，子类也别碰" | "外人别碰，子类可以用" |

---

## 七、跨包访问规则（重点）

### 场景

父类 `com.a.Parent`，子类 `com.b.Child`，三种访问方式对比：

| 访问方式 | 代码 | 结果 |
|---|---|---|
| 子类内部隐式访问 | `this.protectedField` | ✅ 合法 |
| 通过子类引用访问 | `Child c = new Child(); c.protectedField` | ✅ 合法 |
| 通过父类引用访问 | `Parent p = new Parent(); p.protectedField` | ❌ 编译错误 |

### 为什么父类引用不行？

```mermaid
flowchart TD
    A["允许 Parent 引用访问 protected?"] --> B{"若允许"}
    B --> C["任何人都能写 Parent p = new Parent(); p.x"]
    C --> D["protected 退化成 public"]
    D --> E["失去'仅对子类可见'的语义"]
    E --> F["❌ 所以 Java 禁止跨包通过父类引用访问"]

    style F fill:#f8d7da,stroke:#dc3545
```

> 注意：这个限制**只在跨包时存在**。如果父类和子类在同一个包，通过父类引用也能访问 protected 成员。

---

## 八、典型应用场景

| 场景 | 推荐修饰符 | 理由 |
|---|---|---|
| 类的字段（数据） | `private` | 强封装，防外部随意篡改 |
| 内部辅助方法 | `private` | 隐藏实现细节 |
| 单例/工具类的构造方法 | `private` | 禁止外部 new |
| 需要子类重写的方法 | `protected` | 对外隐藏，但留扩展点 |
| 模板方法模式中的钩子 | `protected` | 供子类定制 |
| 给子类的公共数据 | `protected` | 子类可直接访问，外部不可 |

### 设计模式中的体现（Mermaid 类图）

```mermaid
classDiagram
    class Template {
        +final templateMethod() void
        #primitiveOperation1() void
        #primitiveOperation2() void
    }
    class ConcreteTemplate {
        #primitiveOperation1() void
        #primitiveOperation2() void
    }
    Template <|-- ConcreteTemplate
    note for Template "井号标记表示 protected：\n对外隐藏，供子类重写"
```

---

## 九、完整示例

```java
// ===== com/a/Parent.java =====
package com.a;

public class Parent {
    private String secret = "私有数据";        // private：外部和子类都看不到
    protected String shared = "共享数据";      // protected：同包 + 跨包子类可见

    private void privateMethod() {
        System.out.println("私有方法");
    }

    protected void protectedMethod() {
        System.out.println("受保护方法");
    }

    // 通过 public 方法间接暴露 private 数据
    public String getSecret() {
        return secret;
    }
}
```

```java
// ===== com/b/Child.java（不同包）=====
package com.b;
import com.a.Parent;

public class Child extends Parent {
    public void test() {
        // ✅ protected：跨包子类，通过 this 访问
        System.out.println(shared);
        protectedMethod();

        // ✅ protected：通过子类引用访问
        Child other = new Child();
        System.out.println(other.shared);

        // ❌ protected：通过父类引用访问 —— 编译错误
        // Parent p = new Parent();
        // System.out.println(p.shared);

        // ❌ private：子类完全不可见
        // System.out.println(secret);
        // privateMethod();

        // ✅ 通过 public 方法间接访问 private 数据
        System.out.println(getSecret());
    }
}
```

```java
// ===== com/a/SamePackage.java（同包，非子类）=====
package com.a;

public class SamePackage {
    public void test(Parent p) {
        System.out.println(p.shared);       // ✅ 同包，protected 可见
        p.protectedMethod();                // ✅ 同包，protected 可见
        // System.out.println(p.secret);    // ❌ private 仍不可见
    }
}
```

---

## 十、常见易错点

| # | 易错点 | 正确理解 |
|---|---|---|
| 1 | private 成员被子类继承 | ❌ 不被继承，子类只能通过 public/protected 方法间接访问 |
| 2 | 子类同名方法是重写 | private 方法对子类不可见，同名方法是**新方法**，加 `@Override` 会报错 |
| 3 | protected 跨包随便访问 | 只能通过**子类引用**访问，通过父类引用访问编译报错 |
| 4 | 默认权限 = protected | 同包时一样，跨包时 protected 子类可见、默认不可见 |
| 5 | 顶层类用 private/protected | 都不行，顶层类只能是 public 或默认 |
| 6 | 局部变量加访问修饰符 | 不行，编译报错 |
| 7 | 重写缩小权限 | 父类 protected 方法，子类重写只能 protected/public，不能更小 |
| 8 | protected 只给子类 | 同包内任何类都能访问，不只子类 |
| 9 | 字段用 public 更方便 | 破坏封装，失去校验和扩展点，应优先 private |
| 10 | private 绝对安全 | 反射可 `setAccessible(true)` 突破，private 是语言级封装非安全机制 |

---

> 配套文档：`Java-private关键字.md`（封装详解）、`Java-protected关键字.md`（跨包访问详解）
