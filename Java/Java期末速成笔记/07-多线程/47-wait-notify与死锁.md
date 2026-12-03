# 47 wait / notify 与死锁

> **一句话理解**：`wait` 是"我歇会儿，钥匙先给你"，`notify` 是"我好了，你可以来了"；死锁是"两个人各拿一半钥匙，都在等对方那半"。

## 核心要点

| 对比 | `wait()` | `sleep(ms)` |
|---|---|---|
| 定义在 | Object | Thread（static） |
| 释放锁 | ✅ 释放 | ❌ 不释放 |
| 使用位置 | **必须在 synchronized 里** | 任意位置 |
| 唤醒 | `notify/notifyAll` | 时间到 |

三条铁律：
1. `wait/notify` 不在同步块里 → `IllegalMonitorStateException`
2. 判断条件用 `while` 不用 `if`（防虚假唤醒）
3. `notifyAll` 比 `notify` 安全（避免唤错人）

### 死锁四条件

互斥、占有且等待、不可剥夺、循环等待。破坏任一条即可。

## 示例 1：生产者消费者（wait/notify 版）

```java
class Storage {
    private int count = 0;
    private final int MAX = 5;

    public synchronized void produce() throws InterruptedException {
        while (count >= MAX) {          // 用 while 防虚假唤醒
            wait();                     // 满了就等，释放锁
        }
        count++;
        System.out.println("生产 → " + count);
        notifyAll();                    // 叫醒消费者
    }

    public synchronized void consume() throws InterruptedException {
        while (count <= 0) {
            wait();
        }
        count--;
        System.out.println("消费 → " + count);
        notifyAll();
    }
}

public class ProdCons {
    public static void main(String[] args) {
        Storage s = new Storage();

        new Thread(() -> {
            for (int i = 0; i < 8; i++) {
                try { s.produce(); Thread.sleep(100); }
                catch (InterruptedException e) { break; }
            }
        }, "生产者").start();

        new Thread(() -> {
            for (int i = 0; i < 8; i++) {
                try { s.consume(); Thread.sleep(150); }
                catch (InterruptedException e) { break; }
            }
        }, "消费者").start();
    }
}
```

## 示例 2：wait 必须在同步块里的证明

```java
public class WaitRule {
    public static void main(String[] args) throws Exception {
        Object lock = new Object();

        try {
            lock.wait();        // ❌ 不在 synchronized 里
        } catch (IllegalMonitorStateException e) {
            System.out.println("没拿锁就 wait，抛 IllegalMonitorStateException");
        }

        synchronized (lock) {
            lock.wait(500);     // ✅ 限时等待，500ms 后自动醒
            System.out.println("等完了");
        }
    }
}
```

## 示例 3：用 while 而不是 if 的原因

```java
class Box {
    private boolean ready = false;

    synchronized void take() throws InterruptedException {
        while (!ready) {            // ✅ 被唤醒后重新检查
            wait();
        }
        System.out.println("取到了");
    }

    synchronized void put() {
        ready = true;
        notifyAll();
    }
}

public class WhileCheck {
    public static void main(String[] args) throws InterruptedException {
        Box box = new Box();

        new Thread(() -> {
            try { Thread.sleep(300); box.put(); } catch (Exception e) { }
        }).start();

        box.take();
    }
}
```

**原因**：线程可能在"没真正满足条件"时被唤醒（虚假唤醒），用 `while` 重新检查才安全。

## 示例 4：死锁现场（可运行，但别等太久）

```java
public class DeadLockDemo {
    private static final Object A = new Object();
    private static final Object B = new Object();

    public static void main(String[] args) {
        Thread t1 = new Thread(() -> {
            synchronized (A) {
                System.out.println("线程1 拿到 A");
                try { Thread.sleep(200); } catch (Exception e) { }
                synchronized (B) { System.out.println("线程1 拿到 B"); }
            }
        });

        Thread t2 = new Thread(() -> {
            synchronized (B) {
                System.out.println("线程2 拿到 B");
                try { Thread.sleep(200); } catch (Exception e) { }
                synchronized (A) { System.out.println("线程2 拿到 A"); }
            }
        });

        t1.start();
        t2.start();
        // 两个线程会各拿一把、各等一把，永久卡住
    }
}
```

## 示例 5：按固定顺序加锁，解决死锁

```java
public class FixDeadLock {
    private static final Object A = new Object();
    private static final Object B = new Object();

    static void work(String name, Object first, Object second) {
        synchronized (first) {
            System.out.println(name + " 拿到第一把");
            try { Thread.sleep(100); } catch (Exception e) { }
            synchronized (second) {
                System.out.println(name + " 拿到第二把，完成");
            }
        }
    }

    public static void main(String[] args) {
        // 都按 A → B 的顺序加锁，不会形成环
        new Thread(() -> work("线程1", A, B)).start();
        new Thread(() -> work("线程2", A, B)).start();
    }
}
```

## 容易踩的坑

- `wait()` 写成 `Thread.wait()` / `Thread.sleep()` 混用 → 编译错误或行为错。
- 用 `if` 判断条件，被虚假唤醒后直接往下走。
- `notify()` 只叫醒一个，可能叫醒了"不该醒的那个"，导致大家都卡住。
- 死锁排查：`jstack` 打印线程栈，会提示 "Found one Java-level deadlock"。
- `wait` 不会自动醒，必须有人 notify 或设超时。

## 对应考点

- 简答：wait 与 sleep 的区别（高频）
- 编程题：生产者消费者
- 填空：死锁四个必要条件
