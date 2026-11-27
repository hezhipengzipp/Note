# Dart 单线程与 Mutex：为什么单线程还需要锁

> 面试高频追问：Dart 不是单线程吗？同一时间只有一个线程执行代码，为什么还需要 Mutex 锁？
>
> 一句话答案：**单线程保证的是"同一时刻只有一段 Dart 同步代码在跑"，它不保证"一个跨 `await` 的业务流程不会被其他异步任务插队"。Mutex 保护的是逻辑上的原子性，而不是物理上的并行互斥。**

相关文档：[单线程模型与 EventLoop](单线程模型与EventLoop.md) · [Future 原理详解](Future原理详解.md) · [并发请求控制-固定并发数](并发请求控制-固定并发数.md) · [Flutter 多线程与 Isolate 用法](Flutter多线程与Isolate用法.md)

---

## 一、单线程、并发、并行：三个概念不要混

| 概念 | 定义 | Dart 主 Isolate |
|---|---|---|
| **单线程** | 同一时刻只有一段用户 Dart 代码在执行 | ✅ |
| **并发** | 多个任务在时间上重叠、交替推进 | ✅ Future / Stream |
| **并行** | 多个任务在同一时刻真正同时执行 | ❌ 单个 Isolate 内做不到 |

```
并行（Java 多线程，多核）
  CPU Core 1: ── 任务 A ──────────────
  CPU Core 2: ── 任务 B ──────────────
              同一时刻，A 和 B 都在跑

并发（Dart 单 Isolate）
  线程:       ── A ──┐   ┌── A ──┐   ┌── B ──
                      └───┘       └───┘
              同一时刻只有一个任务在跑，但 A、B 交替推进
```

**关键区分**：

- 单线程 ≠ 只能同步阻塞。Dart 通过 Event Loop 实现非阻塞异步。
- 单线程 ≠ 任务不会交错。多个 Future 可以在 `await` 处互相插队。
- Flutter 引擎确实有 Platform / UI / Raster / IO 多个 TaskRunner（线程 + 消息循环），但**主 Isolate 的 Dart 代码只在 UI TaskRunner 上执行**。"单线程"说的是 Dart 代码，不是整个 App 进程。

一个 Isolate 的结构：

```
┌─────────────────────────────────────────────────┐
│  Isolate                                        │
│                                                 │
│  独立堆内存（其他 Isolate 看不到）                 │
│                                                 │
│  ┌───────────────────────────────────────────┐  │
│  │ 用户 Dart 代码（同一时刻只在一个线程上执行）   │  │
│  │ main / build / 回调 / await 恢复后的代码     │  │
│  └───────────────────────────────────────────┘  │
│                                                 │
│  Event Loop                                     │
│   ├─ Microtask Queue（优先级高，先清空）          │
│   └─ Event Queue（Timer / I/O / 用户输入）        │
└─────────────────────────────────────────────────┘
```

注意：**Isolate 不是线程**。它是一个拥有独立内存和 Event Loop 的隔离执行单元；同一时刻由某个线程（mutator thread）执行它的 Dart 代码。多个 Isolate 才可能并行，但内存不共享。

---

## 二、竞态是怎么在单线程里发生的

### 2.1 经典场景：check-then-act

```dart
int money = 100;

Future<void> withdraw() async {
  if (money >= 100) {
    // ⚠️ 检查和扣款之间出现了一个挂起点
    await Future<void>.delayed(const Duration(seconds: 1));
    money -= 100;
  }
}

void main() {
  withdraw(); // 任务 A
  withdraw(); // 任务 B
}
```

很多人第一反应：Dart 是单线程的，两个 `withdraw()` 不可能同时执行。

但实际执行过程是**两个异步任务交替推进**：

```
同步阶段（各自执行到第一个 await 为止）

A: withdraw()
   if (money >= 100)  → 读到 100，通过 ✅
   await ...          → A 挂起，控制权回到 Event Loop
   ─────────────────────────────────────────────┐
                                                 │
B: withdraw()                                    │
   if (money >= 100)  → 仍然读到 100，也通过 ✅   │
   await ...          → B 挂起                   │
   ─────────────────────────────────────────────┤
                                                 │
1 秒后，Event Loop 依次恢复 A、B：                 ▼
A: money -= 100  →  money = 0
B: money -= 100  →  money = -100
```

**问题不在"两个线程同时执行"，而在"两个任务在 `await` 处发生了交替"。**

检查余额和扣款本来应该是一个整体，但中间被 `await` 切开了：

```
A 的视角：检查（100） ──────await────── 扣款
B 的视角：              检查（还是 100） ──────await────── 扣款
                        ↑
                    B 在 A 扣款之前完成了检查
```

这就是 **check-then-act**（先检查后执行）竞态：检查时条件成立，执行时前提已经被别人破坏。

### 2.2 更隐蔽：read-modify-write（丢失更新）

```dart
int count = 0;

Future<void> increment() async {
  final old = count;          // ① 读
  await Future<void>.value(); // ② 挂起（即使 Future 已完成，也会让出执行权）
  count = old + 1;            // ③ 写回旧值 + 1
}

void main() {
  increment();
  increment();
}
```

执行结果：

```
A: 读到 old = 0，await 挂起
B: 读到 old = 0，await 挂起
A: count = 0 + 1 = 1
B: count = 0 + 1 = 1   ← 基于同一个旧值写回，B 的更新覆盖了 A

最终 count == 1，而不是 2
```

**特别注意**：这里的 `await Future<void>.value()` 是一个**已经完成**的 Future，但仍然会让出执行权。因为 `await` 的恢复逻辑会被排进 Microtask Queue，而不是立即同步执行。

这也是为什么"随便加个 `await` 看看"经常会凭空制造竞态。

### 2.3 竞态发生的两个必要条件

```
① 共享可变状态
② 在"读"和"写"之间存在挂起点（await / 任务回调边界）

两者同时满足 → 才可能发生竞态
```

推论：

- **纯同步代码不需要锁**：没有挂起点，其他 Dart 任务根本没有机会插进来。
- **不共享状态不需要锁**：每个任务操作自己的局部变量或副本，互不影响。
- **有 `await` 但不共享状态，也不需要锁**：比如两个独立的网络请求各自处理自己的响应。

这也是判断"要不要加 Mutex"的第一道筛子，而不是看到 `async` 就加锁。

### 2.4 为什么同步代码天然安全

```dart
void withdrawSync(int amount) {
  if (money >= amount) {
    money -= amount; // 检查和修改之间没有 await
  }
}
```

在同一个 Isolate 内，一段同步代码一旦开始执行，就会连续执行到结束（或主动让出），**其他 Dart 任务无法从中插队**。所以这三行天然是一个原子块。

再强调一次：

```dart
money = money - 100;
```

虽然这一行内部也包含"读 money"和"写 money"，但它是同步表达式，单线程下不可能在读到写之间被其他 Dart 代码打断。

**真正被破坏的原子性，是跨 `await` 的多步骤业务逻辑，而不是某个单独的同步语句。**

---

## 三、Mutex 到底保护什么

### 3.1 临界区

```
临界区（Critical Section）：
一段需要"整体执行、不能被其他任务插队"的逻辑。
它中间可以包含 await，但对外必须表现为一个原子步骤。
```

以余额扣款为例，临界区不是 `money -= 100` 这一行，而是：

```
┌────────────── 临界区 ──────────────┐
│ 检查余额 → await 远程扣款 → 本地扣款 │
└────────────────────────────────────┘
```

只给 `money -= 100` 加锁没有意义，因为竞态发生在检查和扣款之间的等待窗口。

### 3.2 Mutex 的保证

```
任务 A: ┌──────── 持有锁 ────────┐
        │ 检查 → await → 扣款     │
        └────────────────────────┘
任务 B:          （挂起等待）          ┌──────── 持有锁 ────────┐
                                     │ 检查 → await → 扣款     │
                                     └────────────────────────┘
```

| Mutex 提供 | 说明 |
|---|---|
| **互斥** | 同一时刻最多一个任务处于临界区 |
| **排队** | 后到的任务挂起等待，而不是失败或忙等 |
| **释放后继续** | 前一个任务结束（成功或抛异常）后，下一个才能进入 |
| **异常安全** | 通过 `protect` / `try-finally` 保证异常时也会释放 |

| Mutex 不提供 | 说明 |
|---|---|
| 跨 Isolate 同步 | 锁对象和状态都在单个 Isolate 的堆里 |
| 防住所有代码 | 绕过锁直接改状态的代码不受保护 |
| 事务回滚 | 临界区失败后的数据补偿要自己做 |
| 公平性保证 | 常见实现按调用顺序排队，但不应把这一点当作规范保证 |
| 可重入 | 常见 Mutex 不可重入，重入会死锁 |

从并发模型看，**Mutex 就是容量为 1 的异步信号量**：它不增加线程，只是让临界区排队执行。

一个直观类比：

> 银行只有一个柜员（单线程），两个转账请求都在"查余额"和"扣款"之间去调用征信系统（await）。柜员只有一双手，但两个请求的中间步骤仍然会交错。Mutex 相当于规定：处理一笔转账的整个流程期间，其他转账单先排队。

---

## 四、Mutex 的底层原理：Future 链式排队

### 4.1 一个 30 行的教学实现

```dart
import 'dart:async';

/// 教学用简化 Mutex：不处理重入、超时、取消。
class SimpleMutex {
  /// 队尾：上一个持有者"释放完成"的 Future。
  Future<void> _tail = Future<void>.value();

  Future<T> protect<T>(Future<T> Function() action) async {
    // ① 同步地把自己接到队尾（这里没有 await，不会被插队）
    final previous = _tail;
    final done = Completer<void>();
    _tail = done.future;

    // ② 等前一个持有者释放
    await previous;

    // ③ 执行临界区；无论成功还是异常，都要唤醒下一个
    try {
      return await action();
    } finally {
      done.complete();
    }
  }
}
```

### 4.2 执行时序

连续三个任务 A、B、C 调用 `protect`：

```
A 调用：
  previous = Future.value()（已完成）
  _tail = A.done.future
  await previous → 让出，进入微任务

B 调用：
  previous = A.done.future
  _tail = B.done.future
  await A.done.future → 排队

C 调用：
  previous = B.done.future
  _tail = C.done.future
  await B.done.future → 排队

……

A 恢复 → 执行 action A → finally: A.done.complete()
                                      │
                                      ▼
                           B 恢复 → 执行 action B → finally: B.done.complete()
                                                            │
                                                            ▼
                                                 C 恢复 → 执行 action C
```

`_tail` 的变化：

```
初始          : Future.value()（已完成）
A protect 后  : A.done.future
B protect 后  : B.done.future
C protect 后  : C.done.future
```

### 4.3 三个关键设计

**① 同步接队尾**

```dart
final previous = _tail;
_tail = done.future;
```

这两行发生在第一个 `await` 之前，是同步执行的。单线程下不会有两个任务同时改 `_tail`，所以"调用顺序 = 排队顺序"。

**② `await previous` 保证互斥**

B 等待的 `previous` 是 A 的 `done.future`，而 A 只有在临界区执行完后才会 `complete()`。因此 B 不可能在 A 还没结束时进入临界区。

**③ `finally` 保证异常也能释放**

```dart
try {
  return await action();
} finally {
  done.complete();
}
```

如果 `action` 抛异常，`finally` 仍会执行 `done.complete()`，下一个任务得以继续；异常本身会沿 Future 链抛给调用方。

**若漏掉 `finally`**：一次异常就会让 `done` 永远不完成，后续所有任务永远排队 —— 这就是 Dart 里的死锁。

**一个容易写错的细节**：

```dart
try {
  return action();       // ❌ finally 会立刻执行，锁提前释放
} finally {
  done.complete();
}

try {
  return await action(); // ✅ finally 等 action 的 Future 完成后才执行
} finally {
  done.complete();
}
```

实测时序：

```
with await:     action 完成 → finally
without await:  finally → action 完成
```

不加 `await` 就 `return`，等于临界区还没结束就把锁交了，互斥失效。

### 4.4 教学版和生产版的差距

真实使用的 Mutex 库还要处理：

| 能力 | 教学版 | 生产库 |
|---|---|---|
| 手动加锁/解锁 | 无 | `acquire()` / `release()` |
| 获取锁超时 | 无 | `package:synchronized` 支持 `timeout` |
| 可重入 | 不支持 | `Lock(reentrant: true)` |
| 读写锁 | 无 | `ReadWriteMutex`（`mutex` 包）：多读单写 |
| 多把锁 | 无 | `MultiLock`（`synchronized` 包）：按固定顺序获取，避免锁序死锁 |
| 跨进程协调 | 无 | `GlobalLock`（`synchronized` 包）：依赖平台机制，不是共享内存锁 |
| 取消 | 无 | Dart Future 本身不可取消，需业务层处理 |

### 4.5 真实项目中的写法

**注意**：`Mutex` 不是 `dart:async` 的内置能力，Dart 语言也没有 `synchronized` 关键字。常见的是两个 pub 包：

```yaml
dependencies:
  mutex: ^3.1.0            # hoylen.com 维护：Mutex / ReadWriteMutex
  synchronized: ^3.6.0     # tekartik.com 维护：Lock
```

```dart
// package:mutex
import 'package:mutex/mutex.dart';

final mutex = Mutex();

Future<void> withdraw(int amount) {
  return mutex.protect(() async {
    if (money >= amount) {
      await Future<void>.delayed(const Duration(seconds: 1));
      money -= amount;
    }
  });
}
```

```dart
// package:synchronized
import 'package:synchronized/synchronized.dart';

final lock = Lock();

Future<void> withdraw(int amount) {
  return lock.synchronized(() async {
    if (money >= amount) {
      await Future<void>.delayed(const Duration(seconds: 1));
      money -= amount;
    }
  });
}
```

两者的核心语义一样：**异步临界区串行化**。`synchronized` 还支持获取超时：

```dart
await lock.synchronized(
  () async {
    // 临界区
  },
  timeout: const Duration(seconds: 3), // 只是等锁超时，不会取消已开始的临界区
);
```

手动 `acquire` / `release` 时，必须用 `try-finally`：

```dart
await mutex.acquire();
try {
  await doSomething();
} finally {
  mutex.release();
}
```

---

## 五、Flutter 实战：哪些地方真的需要 Mutex

### 5.1 Token 刷新（最经典的场景）

```
请求 1：发现 token 过期 → 发起刷新
请求 2：发现 token 过期 → 也发起刷新
        ↓
两次刷新并发执行：
  · 浪费一次网络请求
  · 后返回的 token 可能覆盖先返回的
  · 服务端可能把先签发的 token 作废
  · 旧请求带着已失效 token 重试
```

**方案一：Mutex + 双重检查**

```dart
class TokenManager {
  String? _token;
  final Mutex _mutex = Mutex();

  Future<String> getToken() async {
    final cached = _token;
    if (cached != null && !_isExpired(cached)) {
      return cached; // 快路径：token 有效，不加锁
    }

    return _mutex.protect(() async {
      // 双重检查：等锁期间可能已经被别的任务刷新了
      final again = _token;
      if (again != null && !_isExpired(again)) {
        return again;
      }

      final fresh = await _login();
      _token = fresh;
      return fresh;
    });
  }
}
```

和 Java 的 DCL（双重检查锁）很像，但有一个重要区别：

> Java 的 DCL 需要 `volatile` 来防止指令重排和内存可见性问题；Dart 同一 Isolate 内共享同一份内存，不存在跨核可见性问题，双重检查要防的只是"重复执行刷新"这件业务上的事。

**方案二：Single-flight（共享同一个 Future）**

如果目的只是"同一个操作并发时只执行一次"，单飞模式更轻：

```dart
Future<String>? _refreshing;

Future<String> refreshToken() {
  return _refreshing ??= _doRefresh().whenComplete(() {
    _refreshing = null; // 成功后清空；失败也清空，下次可重试
  });
}
```

所有并发调用拿到的是**同一个 Future**：

```
请求 1 ──┐
请求 2 ──┼──▶ 同一个 _refreshing Future ──▶ 只发一次刷新请求
请求 3 ──┘
```

对比：

| 方案 | 适用场景 | 注意点 |
|---|---|---|
| Mutex | 多步骤、需要保护共享状态的临界区 | 所有参与者串行，注意死锁和粒度 |
| Single-flight | 同一个异步操作去重 | 只适合"一个操作"，不适合复杂临界区 |
| 同步标志位 | 简单的防重入开关 | 标志必须在第一个 `await` 之前设置 |

### 5.2 防重复登录 / 重复提交

```dart
final _loginLock = Lock();
bool _isLoggedIn = false;

Future<void> login() {
  return _loginLock.synchronized(() async {
    if (_isLoggedIn) return; // 等锁期间别人已经登录成功
    await _doLogin();
    _isLoggedIn = true;
  });
}
```

注意：**按钮置灰、防抖只是 UI 层的减少入口，不能替代逻辑层去重**。重试、多入口、深链、异步回调都可能绕过按钮状态。

### 5.3 数据库 / 文件的读改写

进程内的共享状态可以用 Mutex；但存储层的并发往往不止一个 Isolate，甚至不止一个进程。

```dart
// ❌ 读改写跨越 await，两个并发调用可能都读到 0
final value = await prefs.getInt('count') ?? 0;
await prefs.setInt('count', value + 1);
```

```dart
// ✅ 同一个 Isolate 内加锁
await _prefsLock.synchronized(() async {
  final value = await prefs.getInt('count') ?? 0;
  await prefs.setInt('count', value + 1);
});
```

但更好的做法通常是**把原子性下沉到存储层**：

```sql
-- 数据库原子更新，天然并发安全（跨进程也成立）
UPDATE account
SET balance = balance - :amount
WHERE id = :id AND balance >= :amount;
```

原则：

- 进程内共享变量 → Mutex 够用。
- 跨 Isolate / 跨进程 → Mutex 无效，用数据库事务、原子 SQL、OS 文件锁或单一所有者 Isolate。
- 文件写入 → 进程内可加锁；跨进程需要 `flock` 之类的 OS 级文件锁。

### 5.4 页面重复跳转

```dart
// ❌ 不推荐：用 Mutex 防止重复导航，成本过高
await _navLock.synchronized(() async {
  await Navigator.push(...);
});
```

重复导航更适合：

```dart
if (!mounted) return;
if (ModalRoute.of(context)?.isCurrent != true) return;
```

或者用一个同步标志位 / 防抖。**不是所有并发问题都值得上锁，先找更便宜的约束手段。**

### 5.5 场景选择速查

| 场景 | 推荐方案 |
|---|---|
| Token 刷新、缓存击穿 | Single-flight，或 Mutex + 双重检查 |
| 防重复登录 / 提交 | 同步标志位；多步骤流程用 Mutex |
| 进程内共享状态读改写 | Mutex |
| 数据库 / 文件 | 事务、原子 SQL、OS 锁；Mutex 只保护进程内 |
| UI 连点 / 重复跳转 | 防抖、节流、路由判断 |
| CPU 密集计算 | Isolate，不是 Mutex |

---

## 六、Mutex vs Java synchronized

| 维度 | Java `synchronized` | Dart Mutex（常见实现） |
|---|---|---|
| **竞争来源** | 多个线程真并行访问共享内存 | 同一 Isolate 内多个异步任务在 `await` 处交错 |
| **底层机制** | JVM Monitor（对象头 Mark Word / Monitor） | Future + Completer 链式排队 |
| **等待方式** | 线程阻塞 / park，OS 调度其他线程 | Future 挂起，Event Loop 继续执行其他任务 |
| **是否可重入** | 可重入 | 通常不可重入（`Lock(reentrant: true)` 可选） |
| **内存语义** | 锁建立 happens-before，保证可见性与有序性 | 同 Isolate 共享同一份内存，无跨核可见性问题，只关心执行顺序 |
| **死锁表现** | 线程互相等待，线程被 park，`jstack` 可见 | Future 永远不完成，Event Loop 照常运行，日志表现为流程停住 |
| **保护范围** | 进程内所有线程 | 单个 Isolate；跨 Isolate 无效 |
| **释放方式** | 代码块结束自动释放 | `protect` 自动释放，或 `try-finally` 手动释放 |
| **性能成本** | 可能引起线程上下文切换 | 主要是微任务调度和排队，无线程切换 |

几个值得记住的差异：

1. **Java 的锁解决"并行 + 共享内存"；Dart 的 Mutex 解决"异步交错 + 共享状态"。**
2. **Java 等待锁会阻塞线程；Dart 等待锁只是挂起 Future**，Event Loop 还能继续处理 UI、定时器和其他请求。
3. **Java 的锁还负责内存可见性**（happens-before）；Dart 单 Isolate 内没有这个问题，因为大家本来就读写同一份内存，Mutex 只负责执行顺序。
4. **Java 的 `synchronized` 是语言关键字；Dart 的 Mutex 是库实现的协作式锁**。绕过锁的代码依然能破坏不变量，锁不是内核强制的。
5. **Dart 死锁更隐蔽**：没有线程被真正阻塞，DevTools 里看不到"blocked thread"，只有某些 Future 永远不完成。

一句话总结：

> **Java 的锁主要解决多个线程同时访问共享内存的问题；Dart 的 Mutex 很多时候解决的是多个异步任务在 `await` 处交错执行导致的竞态问题。**

---

## 七、边界：Mutex 管不了多个 Isolate

```
主 Isolate                              Worker Isolate
┌────────────────────────┐             ┌────────────────────────┐
│ Mutex 实例 A            │             │ Mutex 实例 B            │
│ 独立堆                  │             │ 独立堆                  │
│ 被保护的数据 A           │             │ 被保护的数据 B           │
└────────────────────────┘             └────────────────────────┘
          ✗ 锁对象不能共享，数据也不能共享
```

- 每个 Isolate 有独立堆内存，普通对象不能跨 Isolate 共享。
- 通过 `SendPort` 发送对象时，通常是**复制**（或转移）；即使 Mutex 对象能被发过去，它也是副本，锁状态不会同步。
- 因此，**Dart Mutex 是 Isolate 内锁，不是跨 Isolate 锁。**

跨 Isolate 协调状态的正确姿势是 **Actor 模型**：让一个 Isolate 独占状态，其他 Isolate 发消息给它。

```
其他 Isolate ──消息──▶ 状态所有者 Isolate
                        ├─ 串行处理消息
                        ├─ 维护唯一的状态副本
                        └─ 返回结果
```

这相当于把"临界区"搬到了一个 Isolate 内部，由消息队列天然串行化。

补充：

- `package:synchronized` 的 `GlobalLock` 可以跨 Isolate、进程或浏览器标签页协调（依赖平台机制），但它协调的是"谁可以进入某段流程"，不是共享 Dart 内存。
- 如果通过 FFI 使用原生共享内存，可以用原生侧的 OS mutex；这已经超出 Dart 内存模型的范畴。
- 多 Isolate 并行执行时，Dart 对象之间没有数据竞争；但共享的文件、数据库、原生资源仍然需要额外同步。

---

## 八、什么时候不需要 Mutex：更轻的替代方案

| 方案 | 适用场景 | 核心思路 |
|---|---|---|
| **同步检查 + 预留** | 余额、库存、标志位 | 把读改写放进同一个同步块，消灭挂起点 |
| **同步标志位** | 防重复提交、防重复导航 | 在第一个 `await` 之前置位，结束时清除 |
| **Single-flight** | Token 刷新、缓存击穿 | 并发调用共享同一个进行中的 Future |
| **串行队列** | 任务必须严格按顺序执行 | 用 Future 链或队列串起来 |
| **数据库原子操作 / 事务** | 持久化计数、库存扣减 | 把不变量下沉到存储层 |
| **防抖 / 节流** | 按钮连点 | 降低事件频率，不解决逻辑层并发 |

### 8.1 同步检查 + 预留

```dart
Future<void> withdraw(int amount) async {
  if (money < amount) return;
  money -= amount; // 同步预扣，中间没有 await，不会被插队

  try {
    await _transfer(amount); // 再做耗时操作
  } catch (e) {
    money += amount;         // 失败补偿
    rethrow;
  }
}
```

注意：这能防止"超卖"，但引入了一致性问题 —— 远程扣款失败后必须能正确回滚。如果业务要求强一致，应该用事务或服务端幂等，而不是本地补偿。

### 8.2 同步标志位

```dart
bool _submitting = false;

Future<void> submit() async {
  if (_submitting) return; // 已经在提交，直接忽略
  _submitting = true;      // ⚠️ 必须在第一个 await 之前置位

  try {
    await _doSubmit();
  } finally {
    _submitting = false;
  }
}
```

如果把 `_submitting = true` 写在 `await` 之后，两个调用还是会同时通过检查，等于没防住。

### 8.3 串行队列

```dart
Future<void> _queue = Future<void>.value();

Future<T> enqueue<T>(Future<T> Function() task) {
  final result = _queue.then((_) => task());
  // 队列本身吞掉错误，避免一个任务失败后整条链断掉
  _queue = result.then<void>((_) {}, onError: (_) {});
  return result;
}
```

这适合"所有任务必须按提交顺序执行"的场景，本质上和 Mutex 很像，但它是**主动排队**，而不是"进入临界区才排队"。

### 8.4 选择顺序

```
1. 能否把读改写合并成一个同步块？        → 能，直接做，不用锁
2. 是否只是同一个异步操作去重？          → 用 single-flight
3. 是否只是一个开关？                  → 用同步标志位
4. 是否在持久化层？                    → 用事务/原子 SQL/OS 锁
5. 以上都不行，且确实有跨 await 的共享状态 → 才用 Mutex
```

---

## 九、常见坑与排查

### 1. Mutex 实例没有共享

```dart
Future<void> withdraw() async {
  final mutex = Mutex(); // ❌ 每次调用都是新锁，等于没锁
  await mutex.protect(() async { ... });
}
```

锁必须是被所有参与者共享的同一个实例：全局变量、单例、依赖注入的同一个对象、或类实例字段。

### 2. 不可重入导致死锁

```dart
final mutex = Mutex();

await mutex.protect(() async {
  // ❌ 同一任务再次请求同一把不可重入锁：自己等自己
  await mutex.protect(() async {
    // ...
  });
});
```

执行过程：

```
外层 protect 持有锁
  └─ 内层 protect 把 _tail 指向自己的 done
       └─ 内层 await 外层 done（但外层要等内层结束才 complete）
            └─ 循环等待 → 永远不完成
```

如果确实需要重入，使用 `Lock(reentrant: true)`；但更推荐先检查设计是否真的需要嵌套。

### 3. 锁顺序死锁

```dart
// 任务 A
await m1.protect(() => m2.protect(...));

// 任务 B
await m2.protect(() => m1.protect(...));
```

A 持有 m1 等 m2，B 持有 m2 等 m1，双方永远等下去。解决办法：

- 全局统一锁的获取顺序；
- 使用 `MultiLock` 一次性按固定顺序获取多把锁；
- 尽量只持有一把锁。

### 4. 临界区永不结束

```dart
await mutex.protect(() async {
  await Completer<void>().future; // ❌ 永远不完成
});
```

Future 不会被取消。即使调用方不再等待，临界区仍会继续执行并持有锁。网络请求、文件操作等都应该有超时。

### 5. 锁粒度过大

```dart
// ❌ 整个页面生命周期都持锁
await appLock.protect(() async {
  await loadPage();
  await saveDraft();
  await uploadAnalytics();
});
```

锁只应该覆盖"必须原子"的步骤。把无关操作放进临界区，会让所有并发请求排队，吞吐量急剧下降。

### 6. 只保护了参与者

Mutex 是协作式的：所有访问共享状态的代码都必须遵守同一把锁。只要有一处直接改状态，不变量就可能被破坏。

```dart
// A 遵守锁
await mutex.protect(() => _token = newToken);

// B 绕过锁
_token = anotherToken; // ❌ Mutex 拦不住
```

### 7. 用锁掩盖设计问题

如果大量业务都需要加锁，往往说明状态所有权不清晰。更好的设计可能是：

- 把状态收敛到一个管理类 / 单一数据源；
- 用串行队列或 Actor 取代散落的锁；
- 让存储层提供原子操作；
- 用状态机明确"当前是否允许操作"。

### 8. 死锁排查

Dart 死锁没有"线程 blocked"这种明显信号，排查时重点看：

- 在 `acquire` / `release` / `protect` 前后打日志，带上任务 ID 和锁名称；
- 检查是否有 `await` 永远不返回（无超时的网络、Completer 未完成）；
- 检查是否有同一任务嵌套获取同一把锁；
- 检查多把锁的获取顺序是否一致；
- 用测试注入延迟，扩大交错窗口，复现问题。

---

## 十、面试问答

### Q1：Dart 是单线程的，为什么还需要 Mutex？

> Dart 的单线程是指同一 Isolate 内用户 Dart 代码不会并行执行，但它并不保证一个跨 `await` 的业务流程不被其他异步任务插队。多个 Future 会在 Event Loop 中交替推进，如果它们共享可变状态，并且在"读"和"写"之间存在 `await`，就会出现 check-then-act 或 read-modify-write 竞态。Mutex 的作用是把一段跨 `await` 的临界区串行化，保证同一时刻只有一个任务能进入，从而恢复逻辑上的原子性。它保护的是异步交错下的不变量，不是多线程并行访问。

### Q2：Mutex 底层是怎么实现的？

> 常见的 Dart Mutex 不是操作系统线程锁，而是用 Future + Completer 实现的异步排队。内部维护一个 `_tail` 表示队尾：每次 `protect` 先同步记下当前的 `_tail` 作为 `previous`，再用一个新的 `Completer` 替换 `_tail`，然后 `await previous` 排队；轮到自己的时候执行临界区，最后在 `finally` 里 `complete()` 自己的 Completer，唤醒下一个。异常时 `finally` 也会释放，避免后续任务永久等待。整个过程没有线程阻塞，等待者只是挂起的 Future。

### Q3：Dart 的 Mutex 和 Java 的 synchronized 有什么区别？

> 主要区别在竞争来源和等待方式。Java 的锁解决多个线程并行访问共享内存的问题，底层是 JVM Monitor，等待锁会阻塞线程，还负责内存可见性，并且可重入。Dart 的 Mutex 解决同一个 Isolate 内多个异步任务在 `await` 处交错的问题，底层是 Future 队列，等待锁只是挂起 Future，Event Loop 继续运行，不存在跨核可见性问题，常见实现默认不可重入。Java 死锁表现为线程被阻塞，Dart 死锁表现为某些 Future 永远不完成，事件循环照常运行。

### Q4：什么情况下不需要 Mutex？

> 第一，纯同步代码不需要：没有挂起点，其他 Dart 任务无法插队。第二，不共享状态不需要。第三，如果只是同一个异步操作去重，可以用 single-flight 共享同一个 Future，比锁更轻。第四，如果只是防重复提交或重复导航，一个在首个 `await` 之前置位的同步标志位通常就够了。第五，持久化数据的并发应该优先交给数据库事务、原子 SQL 或 OS 文件锁，而不是进程内 Mutex。

### Q5：Mutex 能跨 Isolate 使用吗？

> 不能。每个 Isolate 有独立堆内存，锁对象和数据都不能共享，`SendPort` 发送的通常是副本，锁状态不会同步。跨 Isolate 协调状态应该用消息传递，让一个 Isolate 独占状态并按消息串行处理，也就是 Actor 模型。`package:synchronized` 的 `GlobalLock` 可以做一些跨 Isolate/进程的流程协调，但它不是共享内存锁；原生共享内存则需要原生侧的同步机制。

### Q6：Dart 里哪些写法容易造成死锁？

> 常见有三种：一是同一任务嵌套获取同一把不可重入锁，自己等自己；二是多个任务以相反顺序获取两把锁，形成循环等待；三是临界区里的某个 Future 永远不完成（比如没有超时的请求、未完成的 Completer），锁永远不释放。另外，忘记在 `finally` 中释放手动获取的锁，也会导致后续任务永久排队。

### Q7：下面代码执行后 `money` 是多少？

```dart
int money = 100;

Future<void> pay() async {
  if (money >= 100) {
    await Future<void>.delayed(const Duration(milliseconds: 10));
    money -= 100;
  }
}

void main() {
  pay();
  pay();
}
```

> 结果是 `-100`。两个 `pay()` 都同步执行到 `await` 为止，此时 `money` 还是 100，所以两次检查都通过；计时结束后两个任务依次恢复，各扣 100，最终变成 -100。这里没有两个线程，只是两个异步任务在 `await` 处发生了交错。如果去掉 `await`，两个 `pay()` 会同步执行完，第一次扣款后第二次检查不通过，`money` 就是 0，不需要任何锁。

---

## 十一、最后记住这几句话

1. **单线程消灭了"并行竞争"，但没有消灭"异步交错"。**
2. **竞态 = 共享可变状态 + 读写之间的挂起点。**
3. **同步代码块天然是原子的；跨 `await` 的多步骤逻辑才需要 Mutex。**
4. **Dart Mutex 是 Future 队列，不是 OS 线程锁；等待锁不阻塞线程。**
5. **锁保护的是不变量和临界区，不是某一行代码。**
6. **能不用锁就不用：同步预留、single-flight、状态标志位、数据库原子操作通常更简单。**
7. **Mutex 只在单个 Isolate 内有效；跨 Isolate 用消息传递 / Actor。**

---

## 参考资料

- [Dart：Concurrency](https://dart.dev/language/concurrency)
- [Dart：Isolates](https://dart.dev/language/isolates)
- [pub.dev：mutex](https://pub.dev/packages/mutex)（`Mutex`、`ReadWriteMutex`、`protect` / `acquire` / `release`）
- [pub.dev：synchronized](https://pub.dev/packages/synchronized)（`Lock`、`synchronized`、`reentrant`、`MultiLock`、`GlobalLock`）
- [API：Lock.synchronized](https://pub.dev/documentation/synchronized/latest/synchronized/Lock/synchronized.html)
- [pub.dev：fake_async](https://pub.dev/packages/fake_async)（在测试中控制时间与微任务）
