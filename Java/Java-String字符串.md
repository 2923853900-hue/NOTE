# Java String 字符串

> Java 核心类知识点整理 · 图表优先 · Obsidian 兼容

## 目录

- [一、String 是什么](#一string-是什么)
- [二、两种创建方式与常量池](#二两种创建方式与常量池)
- [三、String 的不可变性](#三string-的不可变性)
- [四、`==` 与 `equals`](#四--与-equals)
- [五、常用方法速查](#五常用方法速查)
- [六、String、StringBuilder、StringBuffer 对比](#六stringstringbuilderstringbuffer-对比)
- [七、字符串拼接原理](#七字符串拼接原理)
- [八、intern 方法](#八intern-方法)
- [九、完整可运行示例](#九完整可运行示例)
- [十、常见易错点与高频考点](#十常见易错点与高频考点)

---

## 一、String 是什么

`String` 是 Java 中表示**字符串**的类，属于引用类型（不是 8 种基本类型之一），位于 `java.lang` 包。

| 特性 | 说明 |
|---|---|
| 类型 | 引用类型（类） |
| 父类 | `Object` |
| 实现的接口 | `Serializable`、`Comparable<String>`、`CharSequence` |
| 内部存储 | Java 8：`char[]`；Java 9+：`byte[]` + 编码标记（Compact Strings） |
| 是否可变 | ❌ **不可变**（对象一旦创建，内容不能改） |
| 是否线程安全 | ✅ 天然线程安全（因为不可变） |

```java
String s = "Hello";          // 字面量创建
String t = new String("Hi"); // new 创建
```

> String 是 Java 中使用频率最高的类，也是面试高频考点，核心围绕**常量池、不可变性、拼接效率**三大主题。

---

## 二、两种创建方式与常量池

### 创建方式对比

| 方式 | 代码 | 对象位置 | 是否复用 |
|---|---|---|---|
| 字面量 | `String s = "abc";` | 字符串常量池 | ✅ 复用池中已有对象 |
| new 创建 | `String s = new String("abc");` | 堆中新建对象 | ❌ 每次都新建 |

### 创建过程（Mermaid 流程图）

```mermaid
flowchart TD
    A["String s = 字面量 或 new?"] --> B{"字面量?"}
    B -->|是| C{"常量池中已有相同内容?"}
    C -->|是| D["直接返回池中引用<br/>不新建对象"]
    C -->|否| E["在常量池创建<br/>并返回引用"]
    B -->|否, new| F["堆中新建 String 对象<br/>常量池无则也创建字面量"]
    F --> G["变量指向堆中对象"]

    style D fill:#d4edda,stroke:#28a745
    style E fill:#d4edda,stroke:#28a745
    style G fill:#fff3cd,stroke:#ffc107
```

### 经典示例

```java
String s1 = "abc";                    // 常量池
String s2 = "abc";                    // 复用同一个对象
String s3 = new String("abc");        // 堆中新建
String s4 = new String("abc");        // 堆中再新建

System.out.println(s1 == s2);         // true  —— 同一对象
System.out.println(s1 == s3);         // false —— 不同对象
System.out.println(s1.equals(s3));    // true  —— 内容相同
System.out.println(s3 == s4);         // false —— 两个不同的堆对象
```

内存示意（ASCII）：

```
┌──── 字符串常量池 ────┐      ┌──── 堆（Heap）────┐
│  "abc"  ←───┐        │      │  new String("abc")│
└─────────────┼────────┘      │  new String("abc")│
              │               └───────────────────┘
   s1 ────────┤
   s2 ────────┘        s3 ──► 堆对象1    s4 ──► 堆对象2
```

> 字符串常量池的位置：Java 6 及以前在方法区（永久代），Java 7 起移到**堆**中。

---

## 三、String 的不可变性

### 什么是不可变

`String` 对象一旦创建，其内容（字符序列）就**不能再改变**。任何"修改"操作实际上都是**创建新对象**。

```java
String s = "Hello";
s = s + " World";     // 不是改原对象，而是创建新对象 "Hello World"，s 指向它
// 原来的 "Hello" 对象仍在常量池中，没有改变
```

### 底层原理（Mermaid 类图）

```mermaid
classDiagram
    class String {
        -final byte[] value
        -final byte coder
        +length() int
        +charAt(int) char
        +substring(int) String
        +concat(String) String
    }
    note for String "value 数组被 final 修饰<br/>且 String 类本身也是 final<br/>没有提供修改 value 的方法"
```

关键设计：

1. `value` 数组用 `final` 修饰，引用不可变；
2. `String` 类是 `final` 的，不能被继承重写；
3. 不提供任何修改内部数组的方法（没有 setter）；
4. 所有看似修改的方法（toLowerCase、replace 等）都**返回新对象**。

### 为什么设计成不可变

| 好处 | 说明 |
|---|---|
| 常量池可行 | 多个引用共享同一对象，若可变会互相污染 |
| 线程安全 | 不可变对象天然线程安全，无需同步 |
| 缓存 hashCode | String 的哈希值缓存复用，作为 HashMap key 效率高 |
| 安全性 | 作为文件路径、网络连接、密码等参数时不会被意外篡改 |
| 类加载可靠 | 类名等用 String 表示，不可变保证加载过程稳定 |

### 不可变带来的性能问题

频繁拼接字符串会产生大量临时对象 → 引出 `StringBuilder`（见第六节）。

---

## 四、`==` 与 `equals`

### 判定流程（Mermaid 流程图）

```mermaid
flowchart TD
    A["比较两个 String"] --> B{"使用哪个?"}
    B -->|"=="| C["比较引用地址<br/>是否同一对象"]
    B -->|equals| D["比较字符内容<br/>是否相同"]
    C --> E["常量池字面量通常相同<br/>new 出来的不同"]
    D --> F["内容相同即 true<br/>与是否同一对象无关"]

    style C fill:#fff3cd,stroke:#ffc107
    style D fill:#d4edda,stroke:#28a745
```

### 对比示例

```java
String a = "abc";
String b = "abc";
String c = new String("abc");
String d = new String("abc");

//       表达式        结果     原因
a == b             // true    同一常量池对象
a == c             // false   一个在池、一个在堆
c == d             // false   堆中两个不同对象
a.equals(b)        // true    内容相同
a.equals(c)        // true    内容相同
c.equals(d)        // true    内容相同
```

| 比较方式 | 比较的是什么 | 字符串比较应该用 |
|---|---|---|
| `==` | 引用地址 | ❌ 一般不用 |
| `equals` | 字符内容 | ✅ 推荐 |
| `compareTo` | 字典序（返回差值） | 需要排序时 |

> 注意：`equals` 比较时把**确定的字符串**放在前面可避免空指针：`"abc".equals(str)` 而非 `str.equals("abc")`。

---

## 五、常用方法速查

### 长度与字符

| 方法 | 作用 | 示例 |
|---|---|---|
| `length()` | 返回字符长度 | `"abc".length()` → `3` |
| `charAt(int)` | 取指定下标字符 | `"abc".charAt(1)` → `'b'` |
| `isEmpty()` | 是否为空串 | `"".isEmpty()` → `true` |
| `isBlank()` (Java 11+) | 是否为空白串 | `"  ".isBlank()` → `true` |

### 查找与判断

| 方法 | 作用 | 示例 |
|---|---|---|
| `contains(CharSequence)` | 是否包含 | `"abc".contains("b")` → `true` |
| `indexOf(String)` | 首次出现下标 | `"abca".indexOf("c")` → `2` |
| `lastIndexOf(String)` | 最后出现下标 | `"abca".lastIndexOf("a")` → `3` |
| `startsWith(String)` | 是否以…开头 | `"abc".startsWith("a")` → `true` |
| `endsWith(String)` | 是否以…结尾 | `"abc".endsWith("c")` → `true` |
| `equals(Object)` | 内容相等 | — |
| `equalsIgnoreCase` | 忽略大小写相等 | `"ABC".equalsIgnoreCase("abc")` → `true` |

### 截取与转换

| 方法 | 作用 | 示例 |
|---|---|---|
| `substring(int)` | 从下标截到末尾 | `"abcd".substring(1)` → `"bcd"` |
| `substring(int,int)` | 截取区间 [a,b) | `"abcd".substring(1,3)` → `"bc"` |
| `toLowerCase()` | 转小写 | `"AB".toLowerCase()` → `"ab"` |
| `toUpperCase()` | 转大写 | `"ab".toUpperCase()` → `"AB"` |
| `trim()` | 去首尾空白 | `" a ".trim()` → `"a"` |
| `strip()` (Java 11+) | 去首尾空白（支持 Unicode） | 推荐替代 trim |
| `replace(old,new)` | 替换 | `"aba".replace("a","x")` → `"xbx"` |
| `replaceAll(regex,new)` | 正则替换 | `"a1b2".replaceAll("\\d","")` → `"ab"` |
| `split(regex)` | 按正则拆分 | `"a,b,c".split(",")` → `["a","b","c"]` |
| `concat(String)` | 拼接（返回新对象） | `"a".concat("b")` → `"ab"` |
| `toCharArray()` | 转字符数组 | — |
| `format(...)` | 格式化 | `String.format("%d岁",20)` → `"20岁"` |
| `join(delim, items)` | 拼接集合 | `String.join(",", "a","b")` → `"a,b"` |

> Java 11+ 新增 `isBlank`、`strip`、`repeat(int)`、`lines()` 等实用方法。

---

## 六、String、StringBuilder、StringBuffer 对比

### 三者对比表

| 对比项 | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| 是否可变 | ❌ 不可变 | ✅ 可变 | ✅ 可变 |
| 线程安全 | ✅（不可变） | ❌ 不安全 | ✅ 安全（方法 synchronized） |
| 性能 | 拼接时低（产生大量对象） | 高 | 中等（同步开销） |
| 适用场景 | 少量字符串、常量 | 单线程大量拼接 | 多线程大量拼接 |
| 出现版本 | 早期 | Java 5 | Java 1.0 |
| 默认容量 | — | 16 | 16 |

### 性能差异示意（Mermaid 类图）

```mermaid
classDiagram
    class String {
        -final byte[] value
        +concat(String) String
    }
    class StringBuilder {
        -byte[] value
        +append(String) StringBuilder
    }
    class StringBuffer {
        -byte[] value
        +synchronized append(String) StringBuffer
    }
    String <.. StringBuilder : 拼接时频繁创建新对象
    StringBuilder <|-- StringBuffer : 线程安全版本
    note for StringBuilder "append 直接在原数组上追加<br/>不新建对象，效率高"
```

### 拼接效率对比

```java
// ❌ 低效：循环中每次 + 都创建新对象
String s = "";
for (int i = 0; i < 10000; i++) {
    s += i;                    // 产生 10000 个临时对象
}

// ✅ 高效：StringBuilder 只创建一个对象
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10000; i++) {
    sb.append(i);
}
String result = sb.toString();
```

> 经验：**循环内拼接字符串一律用 `StringBuilder`**；单线程用 `StringBuilder`，多线程共享时才用 `StringBuffer`。

---

## 七、字符串拼接原理

### 编译期 vs 运行期（Mermaid 流程图）

```mermaid
flowchart TD
    A["字符串拼接表达式"] --> B{"是否都是编译期常量?"}
    B -->|是| C["编译期常量折叠<br/>直接生成结果字符串"]
    B -->|否, 含变量| D["运行期拼接"]
    D --> E["Java 8: 编译器转为 StringBuilder append"]
    D --> F["Java 9+: invokedynamic 动态调用"]

    style C fill:#d4edda,stroke:#28a745
```

### 示例

```java
String a = "a" + "b" + "c";       // 编译期折叠为 "abc"，常量池一个对象
String x = "ab";
String b = x + "c";               // 运行期拼接，结果在堆中

final String y = "ab";            // final 常量
String c = y + "c";               // 编译期折叠，结果在常量池

System.out.println(a == c);       // true —— 都是常量池中的 "abc"
System.out.println(a == b);       // false —— b 是运行期生成
```

> `final` 修饰的局部变量/字段在编译期可确定为常量，参与常量折叠。

---

## 八、intern 方法

`intern()` 是 String 的一个 native 方法：如果字符串常量池中已存在内容相同的字符串，返回池中引用；否则把当前字符串加入池中并返回引用。

```java
String s1 = new String("abc");     // 堆中对象
String s2 = s1.intern();           // 返回常量池中的 "abc" 引用
String s3 = "abc";                 // 常量池引用

System.out.println(s1 == s2);      // false —— s1 在堆，s2 在池
System.out.println(s2 == s3);      // true  —— 都在池中
```

| 场景 | 结果 |
|---|---|
| 池中已有相同内容 | 返回池中已有引用 |
| 池中没有 | JDK 7+ 把堆对象引用加入池中并返回 |

> 用途：大量重复字符串时可 `intern()` 节省内存；但滥用可能增加常量池开销，需谨慎。

---

## 九、完整可运行示例

```java
public class TestString {
    public static void main(String[] args) {
        // ===== 创建与常量池 =====
        String s1 = "abc";
        String s2 = "abc";
        String s3 = new String("abc");
        System.out.println("s1==s2: " + (s1 == s2));       // true
        System.out.println("s1==s3: " + (s1 == s3));       // false
        System.out.println("s1.equals(s3): " + s1.equals(s3)); // true

        // ===== 不可变性 =====
        String origin = "Hello";
        String changed = origin.concat(" World");
        System.out.println("origin: " + origin);           // Hello（没变）
        System.out.println("changed: " + changed);         // Hello World

        // ===== 常用方法 =====
        String text = "  Java,String  ";
        System.out.println("length: " + text.length());
        System.out.println("trim: [" + text.trim() + "]");
        System.out.println("contains Java: " + text.contains("Java"));
        System.out.println("replace: " + text.replace(",", " / "));
        System.out.println("upper: " + text.trim().toUpperCase());

        String csv = "a,b,c";
        String[] parts = csv.split(",");
        System.out.println("split: " + String.join("-", parts)); // a-b-c

        // ===== StringBuilder 拼接 =====
        StringBuilder sb = new StringBuilder();
        for (int i = 1; i <= 5; i++) {
            sb.append(i).append(" ");
        }
        System.out.println("builder: " + sb.toString().trim()); // 1 2 3 4 5

        // ===== intern =====
        String heapStr = new String("xyz");
        String pooled = heapStr.intern();
        System.out.println("heap==pooled: " + (heapStr == pooled)); // false
        System.out.println("pooled==literal: " + (pooled == "xyz")); // true
    }
}
```

运行结果：

```
s1==s2: true
s1==s3: false
s1.equals(s3): true
origin: Hello
changed: Hello World
length: 15
trim: [Java,String]
contains Java: true
replace:   Java / String  
upper: JAVA,STRING
split: a-b-c
builder: 1 2 3 4 5
heap==pooled: false
pooled==literal: true
```

---

## 十、常见易错点与高频考点

| # | 易错点 | 正确理解 |
|---|---|---|
| 1 | String 是基本类型 | ❌ String 是引用类型（类），8 种基本类型不含 String |
| 2 | `s1 == s2` 比较内容 | ❌ `==` 比地址，比内容用 `equals` |
| 3 | `new String("abc")` 只创建一个对象 | 可能创建两个：堆对象 + 常量池字面量（池中无时） |
| 4 | String 可以被修改 | ❌ 不可变，所有"修改"方法都返回新对象 |
| 5 | 循环中用 `+` 拼接没性能问题 | ❌ 每次生成新对象，应用 StringBuilder |
| 6 | StringBuilder 线程安全 | ❌ 不安全；StringBuffer 才是线程安全的 |
| 7 | `equals` 调用空指针 | 用 `"常量".equals(变量)` 把常量放前面避免 NPE |
| 8 | `substring(1,3)` 含下标 3 | ❌ 区间是左闭右开 `[1,3)`，取下标 1、2 |
| 9 | `trim()` 能去所有空白 | 只能去首尾 ASCII 空白；Java 11+ 用 `strip()` 更全面 |
| 10 | `replace` 和 `replaceAll` 一样 | `replace` 是普通字符替换，`replaceAll` 是正则替换 |
| 11 | `intern()` 一定省内存 | 滥用会撑大常量池，需权衡 |
| 12 | String 可作为 HashMap key | ✅ 正因不可变、hashCode 缓存，非常适合做 key |
| 13 | `final` 字符串变量参与常量折叠 | ✅ final 常量在编译期确定，拼接发生在编译期 |
| 14 | 空串 `""` 和 `null` 一样 | ❌ 空串是有效对象（长度 0），null 表示不指向任何对象 |

---

> 相关文档：[[Java-基本类型与引用类型]]、[[Java-重载与重写]]
