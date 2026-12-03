# 48 线程池、volatile 与原子类

> **一句话理解**：线程池是"养一批固定工人"（来活就派，干完回池）；`volatile` 保证"看得见"，`AtomicInteger` 保证"抢得到"。

## 核心要点

### 线程池七个参数

```java
new ThreadPoolExecutor(
    corePoolSize,       // 核心线程数
    maximumPoolSize,    // 最大线程数
    keepAliveTime,      // 空闲存活时间
    unit,               // 时间单位
    workQueue,          // 工作队列
    threadFactory,      // 线程工厂
    handler             // 拒绝策略
);
```

### 任务提交流程

核心线程未满 → 新建核心线程；核心满 → 进队列；队列满 → 建非核心线程；最大也满 → 拒绝策略。

### 四种拒绝策略

| 策略 | 行为 |
|---|---|
| `AbortPolicy`（默认） | 抛 `RejectedExecutionException` |
| `CallerRunsPolicy` | 交给提交任务的线程执行 |
| `DiscardPolicy` | 静默丢弃 |
| `DiscardOldestPolicy` | 丢队列里最老的 |

## 示例 1：固定线程池

```java
import java.util.concurrent.*;

public class Pool1 {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 6; i++) {
            final int id = i;
            pool.execute(() -> {
                System.out.println(Thread.currentThread().getName() + " 处理任务 " + id);
                try { Thread.sleep(200); } catch (InterruptedException e) { }
            });
        }

        pool.shutdown();      // 不再接新任务，等已提交的跑完
        // pool.shutdownNow();  // 立刻中断
    }
}
```

## 示例 2：提交有返回值的任务

```java
import java.util.concurrent.*;

public class Pool2 {
    public static void main(String[] args) throws Exception {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        Future<Integer> f1 = pool.submit(() -> {
            Thread.sleep(300);
            return 10;
        });

        Future<Integer> f2 = pool.submit(() -> 20);

        System.out.println("f2 = " + f2.get());   // 20（可能先完成）
        System.out.println("f1 = " + f1.get());   // 10（阻塞等）

        pool.shutdown();
    }
}
```

## 示例 3：自定义线程池 + 拒绝策略

```java
import java.util.concurrent.*;

public class Pool3 {
    public static void main(String[] args) {
        ThreadPoolExecutor pool = new ThreadPoolExecutor(
                1,                                   // 核心 1
                2,                                   // 最大 2
                60L, TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(2),          // 队列只能排 2 个
                Executors.defaultThreadFactory(),
                new ThreadPoolExecutor.AbortPolicy()  // 满了抛异常
        );

        for (int i = 1; i <= 8; i++) {
            final int id = i;
            try {
                pool.execute(() -> {
                    System.out.println("任务 " + id + " 由 " + Thread.currentThread().getName() + " 执行");
                    try { Thread.sleep(500); } catch (InterruptedException e) { }
                });
            } catch (RejectedExecutionException e) {
                System.out.println("任务 " + id + " 被拒绝");
            }
        }

        pool.shutdown();
    }
}
```

**算一下**：1 核心 + 2 队列 + 1 非核心 = 4 个能接，第 5 个开始被拒（视执行速度而定）。

## 示例 4：volatile 的可见性

```java
public class VolatileDemo {
    static volatile boolean running = true;   // 去掉 volatile，子线程可能读不到修改

    public static void main(String[] args) throws InterruptedException {
        new Thread(() -> {
            int i = 0;
            while (running) {
                i++;
            }
            System.out.println("子线程退出，i = " + i);
        }).start();

        Thread.sleep(300);
        running = false;          // 主线程改，子线程要能"看见"
        System.out.println("主线程已通知停止");
    }
}
```

**注意**：`volatile` 只保证可见性和禁止重排，**不保证原子性**，`count++` 依然不安全。

## 示例 5：AtomicInteger 解决计数

```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicDemo {
    static AtomicInteger count = new AtomicInteger(0);

    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> {
            for (int i = 0; i < 1000; i++) {
                count.incrementAndGet();      // 原子 +1
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start(); t2.start();
        t1.join(); t2.join();

        System.out.println("最终：" + count.get());   // 2000

        // 其他常用方法
        System.out.println(count.addAndGet(10));      // 2010
        System.out.println(count.getAndSet(5));       // 返回旧值 2010，然后设为 5
        System.out.println(count.compareAndSet(5, 99)); // true，CAS
        System.out.println(count.get());              // 99
    }
}
```

## 容易踩的坑

- 用 `Executors.newFixedThreadPool` 做生产环境（队列无界，可能 OOM），规范要求手写 `ThreadPoolExecutor`。
- `shutdown()` 后再 `execute` → `RejectedExecutionException`。
- `volatile` 修饰 `count++` 仍然不安全。
- 忘记 `pool.shutdown()`，程序可能不退出。
- `Future.get()` 会阻塞，放主线程里要注意顺序。

## 对应考点

- 填空：线程池七个参数、四种拒绝策略
- 简答：线程池的好处、任务提交流程
- 选择：volatile 能否保证原子性（不能）
