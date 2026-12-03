# 46 线程安全与 synchronized

> **一句话理解**：多个线程同时改同一份数据，谁先谁后说不准，结果就乱；`synchronized` 就是"进门前先拿钥匙，一次只许一个人进"。

## 核心要点

### 为什么乱

`tickets--` 不是一步完成的：**读 → 改 → 写**，中间可能被别的线程插队，于是重复卖票或卖成负数。

### synchronized 三种用法

| 用法 | 锁对象 |
|---|---|
| 修饰实例方法 | `this` |
| 修饰静态方法 | `类名.class` |
| 同步代码块 | 括号里指定的对象 |

**铁律**：多个线程必须锁**同一个对象**才互斥；锁不同对象等于没锁。

### 四个特性

互斥、可重入、可见性、不保证公平。

## 示例 1：先复现超卖

```java
class Ticket implements Runnable {
    private int tickets = 10;

    @Override
    public void run() {
        while (true) {
            if (tickets > 0) {
                try { Thread.sleep(5); } catch (InterruptedException e) { }
                tickets--;
                System.out.println(Thread.currentThread().getName() + " 卖一张，剩 " + tickets);
            } else break;
        }
    }
}

public class UnsafeDemo {
    public static void main(String[] args) {
        Ticket task = new Ticket();
        new Thread(task, "窗口1").start();
        new Thread(task, "窗口2").start();
        new Thread(task, "窗口3").start();
        // 可能出现 -1、-2，也可能同一张票被卖两次
    }
}
```

## 示例 2：synchronized 方法修好它

```java
class SafeTicket implements Runnable {
    private int tickets = 10;

    @Override
    public void run() {
        while (true) {
            if (!sellOne()) break;
            try { Thread.sleep(5); } catch (InterruptedException e) { }
        }
    }

    private synchronized boolean sellOne() {      // 锁 this
        if (tickets <= 0) return false;
        System.out.println(Thread.currentThread().getName() + " 卖第 " + tickets + " 号");
        tickets--;
        return true;
    }
}

public class SafeDemo {
    public static void main(String[] args) {
        SafeTicket task = new SafeTicket();        // 同一个任务对象 → 同一把锁
        new Thread(task, "窗口1").start();
        new Thread(task, "窗口2").start();
    }
}
```

**关键**：三个线程共用**同一个** `SafeTicket` 实例，所以锁的是同一个 `this`。

## 示例 3：同步代码块（锁范围更小）

```java
class Counter implements Runnable {
    private int count = 0;
    private final Object lock = new Object();    // 专用锁对象

    @Override
    public void run() {
        for (int i = 0; i < 1000; i++) {
            synchronized (lock) {                // 只锁这一小段
                count++;
            }
            // 锁外的代码可以并发执行
        }
    }

    public static void main(String[] args) throws InterruptedException {
        Counter c = new Counter();
        Thread t1 = new Thread(c);
        Thread t2 = new Thread(c);
        t1.start(); t2.start();
        t1.join(); t2.join();
        System.out.println("最终 count = " + c.count);   // 2000
    }
}
```

## 示例 4：锁不同对象 = 白锁（反例）

```java
class WrongLock implements Runnable {
    @Override
    public void run() {
        for (int i = 0; i < 100; i++) {
            synchronized (new Object()) {        // ❌ 每次都 new 一把新锁
                Shared.count++;
            }
        }
    }
}

class Shared {
    static int count = 0;
}

public class WrongLockDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(new WrongLock());
        Thread t2 = new Thread(new WrongLock());
        t1.start(); t2.start();
        t1.join(); t2.join();
        System.out.println(Shared.count);       // 通常远小于 200
    }
}
```

## 示例 5：静态方法的锁

```java
class StaticSync {
    private static int total = 0;

    static synchronized void add() {     // 锁的是 StaticSync.class
        total++;
    }

    static int get() { return total; }
}

public class StaticSyncDemo {
    public static void main(String[] args) throws InterruptedException {
        Runnable r = () -> { for (int i = 0; i < 1000; i++) StaticSync.add(); };
        Thread t1 = new Thread(r);
        Thread t2 = new Thread(r);
        t1.start(); t2.start();
        t1.join(); t2.join();
        System.out.println(StaticSync.get());   // 2000
    }
}
```

## 容易踩的坑

- 每个线程 `new` 一个任务对象 → 锁不同 this，照样超卖。
- `synchronized (new Object())` 等于没锁。
- 锁范围太大（整个方法）→ 性能差，尽量缩小临界区。
- `synchronized` 不保证公平，可能某线程一直抢不到。
- 静态方法用 `synchronized` 锁的是类对象，不是实例。

## 对应考点

- 编程题：卖票、计数器加锁
- 简答：synchronized 的三种用法、锁对象是谁
- 程序阅读：加锁与不加锁的结果差异
