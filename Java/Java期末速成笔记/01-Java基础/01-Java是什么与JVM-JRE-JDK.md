# 01 Java 是什么：JVM / JRE / JDK

> **一句话理解**：Java 先把代码翻译成一份"通用说明书"（字节码），再由每台机器上的 JVM 照着执行——所以同一份代码在 Windows 和 Mac 上都能跑。

## 核心要点

| 名称 | 全称 | 里面有什么 | 一句话 |
|---|---|---|---|
| JDK | Java Development Kit | JRE + javac 编译器 + 调试工具 | 开发要装的，**最大** |
| JRE | Java Runtime Environment | JVM + 核心类库 | 只运行不开发，中等 |
| JVM | Java Virtual Machine | 执行字节码的虚拟计算机 | **最小**，核心 |

包含关系：**JDK ⊃ JRE ⊃ JVM**。装 JDK 就什么都有。

Java 三大特征：**跨平台（靠 JVM）、面向对象、自动垃圾回收**。

## 示例 1：从源码到运行，两个命令

```bash
# 目录里只有一个文件
javac Hello.java      # 编译，生成 Hello.class（字节码）
java Hello            # 运行，注意不要写 .class
```

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

**验证跨平台**：把 `Hello.class`（不是 `.java`）拷到另一台装了 JRE 的电脑，直接 `java Hello` 就能跑。

## 示例 2：一个文件里写多个类，会编译出多个 class

```java
// 文件名：Multi.java（只能有一个 public 类，且名字必须等于文件名）
public class Multi {
    public static void main(String[] args) {
        System.out.println("主类");
    }
}

class Helper {                       // 非 public 类，名字随便起
    void help() { System.out.println("辅助类"); }
}
```

```bash
javac Multi.java
ls           # 得到 Multi.class 和 Helper.class 两个文件
java Multi   # 只运行主类
```

**这说明**：`.class` 是按"类"生成的，不是按文件生成的。

## 示例 3：查看版本，确认 JDK 装对了

```bash
java -version     # 看运行时版本，例如 java version "17.0.9"
javac -version    # 看编译器版本，两者应一致
```

如果 `java` 有输出而 `javac` 提示"命令未找到"，说明只装了 JRE，没装 JDK。

## 容易踩的坑

- `java Hello.class` 是错的，运行时只写类名。
- 文件名必须与 `public class` 的类名**完全一致**，大小写也算。
- 编译后改了 `.java` 却没重新 `javac`，运行的还是旧代码。
- 环境变量 `JAVA_HOME` 要指向 JDK 目录，`Path` 里要有 `%JAVA_HOME%\bin`。

## 对应考点

- 选择/填空：三者包含关系、谁是"最小单位"
- 简答："Java 为什么能跨平台"——答：编译成字节码，由各平台的 JVM 解释执行
- 判断："JDK 就是 JRE" —— 错
