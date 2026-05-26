# JVM Memory — Runtime Behavior

> How JVM memory behaves at runtime: concurrency hazards, GC strategies, diagnosing problems, and modern improvements.

---

## 1. Java Memory Model (JMM) — Visibility & Ordering

### The problem most developers miss

The heap is shared across all threads — but CPUs are not. Each CPU core has its own cache (L1/L2/L3). A write by Thread A on Core 1 goes into Core 1's cache first. Thread B on Core 2 may not see that change for a long time, or ever, without explicit synchronization.

**Real-life analogy:**
- Two remote employees both editing the same project document
- Each has a local draft on their own laptop
- Employee A saves a change to their local draft
- Employee B won't see it until they explicitly sync — they're still reading their stale local copy
- `volatile` = always read/write the shared Google Doc directly, never use a local draft
- `synchronized` = lock the document, make your edits, sync everything to all copies, then unlock

**What goes wrong without JMM guarantees:**

```java
// Thread A (running on Core 1):
boolean running = true;
// ... does some work ...
running = false;               // writes to Core 1's CPU cache — may not flush to RAM

// Thread B (running on Core 2):
while (running) {              // reads from Core 2's cache — still sees running = true
    doWork();                  // may loop forever
}
```

Thread B may never stop because the CPU never flushed Thread A's write to shared memory.

**Spring Boot real-life scenario:**
- A background `@Scheduled` task sets `boolean jobRunning = false` to signal it's done
- A controller thread reads `jobRunning` to return the current status
- Without `volatile`, the controller thread may read a stale cached value and report wrong status

### `volatile` keyword

- Forces every read/write to go directly to main memory — no CPU cache buffering
- Guarantees visibility: any write to a `volatile` field is immediately visible to all threads reading it
- Does **not** guarantee atomicity — `volatile int count; count++` is still a data race (read-modify-write is 3 steps)

```java
volatile boolean running = true;   // every thread always reads the latest value

// Thread A:
running = false;   // immediately flushed to main memory

// Thread B:
while (running) { ... }   // always reads from main memory — sees the update
```

### `synchronized` — two effects, not one

Most developers know `synchronized` prevents concurrent access. The less-obvious effect:
- **Mutual exclusion** — only one thread executes the block at a time
- **Memory visibility** — entering a `synchronized` block reads fresh values from main memory; exiting flushes all writes back to main memory

```java
@Service
public class OrderService {
    private int processedCount = 0;

    public synchronized void process(Order order) {
        // On enter: reads fresh processedCount from main memory
        processedCount++;
        // On exit: flushes updated processedCount to main memory
    }
}
```

### Happens-Before Rules

"A happens-before B" means: A's effects are fully visible to B before B executes.

| Rule | Example |
|---|---|
| Program order | Each line in a thread happens-before the next line in that same thread |
| `volatile` write → read | Writing a `volatile` field happens-before any subsequent read of that field by any thread |
| Monitor unlock → lock | Releasing `synchronized` happens-before any thread acquires the same lock next |
| `Thread.start()` | All actions before `thread.start()` happen-before any action in the started thread |
| `Thread.join()` | All actions in a thread happen-before `join()` returns in the joining thread |

**Java example:**
```java
int value = 0;
volatile boolean ready = false;

// Thread A:
value = 42;        // happens-before the volatile write below
ready = true;      // volatile write

// Thread B:
if (ready) {       // volatile read — happens-after Thread A's write
    // value is guaranteed to be 42 here, not 0
    System.out.println(value);
}
```

---

## 2. GC Algorithms

### Real-life analogies

| Algorithm | Real-life analogy |
|---|---|
| **Serial GC** | One janitor. When cleaning time comes, the entire office stops, the janitor cleans alone, then work resumes |
| **Parallel GC** | A team of janitors. Office still stops, but 8 janitors clean simultaneously — done faster |
| **G1 GC** | Janitors divide the office into numbered regions. They prioritize the messiest regions, clean them during short scheduled breaks, and do background scanning while work continues |
| **ZGC** | Janitors who clean almost entirely while everyone keeps working. They tag items for removal and relocate objects to clean areas with minimal disruption — only a brief pause at the very start and end |
| **Shenandoah** | Similar to ZGC — concurrent compaction, sub-10ms pauses regardless of heap size |

### Comparison Table

| GC | Default since | Pause type | Best for |
|---|---|---|---|
| Serial | — | Stop-the-world (single thread) | Single-CPU machines, tiny embedded apps |
| Parallel | Java 8 default | Stop-the-world (multi-thread, faster) | Batch jobs where throughput > latency |
| **G1** | **Java 9+ default** | **Short, predictable pauses** | **General purpose — most Spring Boot APIs** |
| ZGC | Java 15 GA | < 1ms regardless of heap size | Latency-critical APIs, huge heaps (TB scale) |
| Shenandoah | Java 15 | < 10ms regardless of heap size | Low-latency, any heap size |

**How to select:**
```
-XX:+UseG1GC             # G1 (default Java 9+, no flag needed)
-XX:+UseZGC              # ZGC (Java 15+, great for large heaps)
-XX:+UseShenandoahGC     # Shenandoah (Java 15+, OpenJDK)
-XX:+UseParallelGC       # Parallel (Java 8 default, high throughput batch)
-XX:+UseSerialGC         # Serial (rarely used in production)
```

**Spring Boot production guidance:**
- Default (G1): suitable for most REST APIs — predictable pauses, good throughput
- Heap > 16GB + strict p99 latency SLA → consider ZGC
- Batch processing where raw throughput matters more than pause times → Parallel GC

---

## 3. Thread Safety — Stack vs Heap

**Core rule:**
- **Stack** = private to one thread → anything that stays here is inherently thread-safe
- **Heap** = shared across all threads → requires synchronization if multiple threads mutate it

### What is safe without synchronization

| Scenario | Why safe |
|---|---|
| Local variables inside a method | Live on the thread's private stack — no other thread can access them |
| Method parameters | Copied into the current frame's local variable table — private |
| Immutable objects (`String`, `Integer`, records, `final` fields) | No mutation possible after construction |
| Objects that don't escape the method | Never passed to another thread, so no other thread can reach them |

**Java example:**
```java
public BigDecimal calculateTax(BigDecimal price, double rate) {
    // All locals are on this thread's private stack — completely safe
    BigDecimal taxRate = BigDecimal.valueOf(rate);          // new object, only this thread has ref
    BigDecimal tax = price.multiply(taxRate);               // immutable BigDecimal — safe
    return tax;
}
```

### What requires synchronization

| Scenario | Why unsafe |
|---|---|
| `static` fields | Live in Metaspace, readable/writable from all threads simultaneously |
| Instance fields of a shared object | The shared object is on the heap, accessible from any thread |
| Spring singleton bean's mutable fields | One bean instance shared by every request thread |
| Collections passed between threads | Same collection object on heap, multiple writers possible |

**Spring Boot real-life mistake:**
```java
@Service
public class OrderService {
    private int requestCount = 0;    // instance field on heap — SHARED by all request threads

    public OrderResponse process(Order order) {
        requestCount++;              // data race: read-modify-write is NOT atomic
        // Two threads both read 5, both compute 6, both write 6 → lost update
    }
}
```

**Fix:**
```java
private final AtomicInteger requestCount = new AtomicInteger(0);

public OrderResponse process(Order order) {
    requestCount.incrementAndGet();   // atomic — thread-safe
}
```

---

## 4. GC Roots — What Keeps Objects Alive

**Real-life analogy:** The GC is trying to discard unused items in the office. It starts from a fixed set of "anchor points" — anything reachable from an anchor (directly or through a chain of references) is kept. Everything else is garbage and gets collected.

### GC root types

| Root type | Real-life example | Java example |
|---|---|---|
| **JVM Stack local variables** | A sticky note currently in someone's hand | `Customer c = new Customer()` in an active method — `c` is a root |
| **Static fields** | Items locked in a permanent display cabinet | `static List<Order> cache` — the list and everything in it are always alive |
| **Active threads** | Employees currently at their desks | Thread objects themselves and all objects they reference |
| **JNI references** | Items handed to the external contractor | Objects passed to native code via JNI |

### Memory leak via static field

```java
public class OrderCache {
    // GC root — this list is always reachable → never collected
    static final List<Order> cache = new ArrayList<>();

    public void process(Order o) {
        cache.add(o);   // Orders added here are pinned in memory forever
        // If this runs indefinitely: heap grows → eventually OOM
    }
}
```

**Real Spring Boot scenario:** `@Autowired` injecting a `List` as a static field, or using a static `Map` as an in-memory cache without an eviction policy → classic memory leak.

### Pinning memory with long-running method scopes

```java
void generateReport() {
    List<Customer> allCustomers = repository.findAll();   // 1M customers loaded to heap
    // ... lots of processing for several minutes ...
    // allCustomers stays in scope → GC root → 1M Customer objects pinned in memory
    // Even if you finished using the list early, GC cannot collect it until method returns

    allCustomers = null;   // release reference early if you're done — lets GC reclaim it
}
```

---

## 5. OutOfMemoryError — Diagnosis by Type

| Error message | Failed area | Common cause | First step |
|---|---|---|---|
| `Java heap space` | Heap | Memory leak, undersized heap, loading too much data at once | Take heap dump, analyze with Eclipse MAT; tune `-Xmx` |
| `GC overhead limit exceeded` | Heap | GC spending >98% of time, recovering <2% memory | Same as above — effectively OOM, GC is thrashing |
| `Metaspace` | Metaspace | Classloader leak (Hibernate proxies, cglib, Groovy scripts) | Find leaking ClassLoader; tune `-XX:MaxMetaspaceSize` |
| `Direct buffer memory` | Direct Memory | ByteBuffers not released, Netty buffer leak | Check `release()` calls in Netty/NIO code; tune `-XX:MaxDirectMemorySize` |
| `unable to create new native thread` | Native (thread stacks) | Too many threads, OS process limit hit | Reduce thread pool sizes; reduce `-Xss` |
| `StackOverflowError` | JVM Stack | Deep or infinite recursion | Fix recursion logic; only increase `-Xss` if recursion depth is legitimately large |

### Spring Boot production scenarios

**`Metaspace` on Tomcat hot-redeploy:**
- Deploy a new WAR without restarting the JVM
- Old WAR's ClassLoader keeps old class definitions alive → Metaspace grows with each deploy
- Solution: restart the JVM between deploys; or use Spring Boot's embedded server (no WAR, always clean restart)

**`Direct buffer memory` in Spring WebFlux / Netty:**
- `ByteBuf` allocated for a request/response but `release()` not called after use
- Netty tracks refcounts on ByteBufs — forgetting to release leaks direct memory
- Solution: check every code path in custom handlers for `ReferenceCountUtil.release()`

**`GC overhead limit exceeded` in a batch job:**
- Loading an entire database table into memory at once for processing
- Solution: use Spring Batch cursor-based `ItemReader`, JPA stream queries, or paginate results

---

## 6. Thread Dumps — Diagnosing Live JVM Issues

**What a thread dump is:** A point-in-time snapshot of every thread in the JVM — its current bytecode position (PC) and its full call stack (frame chain).

**Real-life analogy:** Pausing a movie at an exact frame and seeing a photograph of every actor — who's moving, who's waiting, who's blocking someone else's path.

### How to take one

```bash
jstack <pid>                   # command-line tool, works on any JVM
kill -3 <pid>                  # SIGQUIT — JVM prints dump to stdout/log (Linux/Mac)
# Or: IntelliJ → Run → Dump Threads; VisualVM; Java Mission Control
```

### Thread states

| State | Meaning | What to investigate |
|---|---|---|
| `RUNNABLE` | Currently executing or ready to execute | Normal |
| `BLOCKED` | Waiting to acquire a `synchronized` monitor lock | Lock contention — find who owns the lock and why it's held so long |
| `WAITING` | Waiting indefinitely — `Object.wait()`, `LockSupport.park()` | Deadlock, thread pool exhaustion, consumer waiting for producer |
| `TIMED_WAITING` | Waiting with a timeout — `Thread.sleep()`, `wait(n)` | Usually normal; abnormal if all threads are here |

### Diagnosing deadlocks

```
"http-exec-1" BLOCKED on lock <0x1a2b> (owned by "http-exec-2")
"http-exec-2" BLOCKED on lock <0x3c4d> (owned by "http-exec-1")
```

- Thread 1 holds lock A, wants lock B
- Thread 2 holds lock B, wants lock A
- Neither can proceed — classic deadlock
- `jstack` automatically reports: `Found 1 deadlock`

**Spring Boot example:** Two services both calling each other with `@Transactional` and locking the same rows in opposite orders → database-level deadlock (detected by DB, not JVM), but same diagnosis pattern.

### Diagnosing thread pool exhaustion

```
"http-nio-8080-exec-1"  WAITING at sun.misc.Unsafe.park (slow DB query)
"http-nio-8080-exec-2"  WAITING at sun.misc.Unsafe.park (slow DB query)
"http-nio-8080-exec-3"  WAITING at sun.misc.Unsafe.park (slow DB query)
... all 200 threads WAITING on the same DB call ...
```

All request threads blocked on a slow query → incoming requests queue up → response timeouts. Fix: add DB query timeout, increase connection pool size, or switch to async processing.

### Diagnosing hot contention

A method appearing in nearly every thread's stack trace = a contention bottleneck. Every thread is waiting for the same resource.

---

## 7. Virtual Threads (Java 21+ / Project Loom)

### The problem they solve

Traditional OS threads are expensive:
- Each consumes ~1MB of native memory for its stack
- OS scheduler overhead grows with thread count
- Spring MVC with 200 threads handles 200 concurrent requests; to handle more, you need more threads

**Real-life analogy (old model):**
A restaurant with 10 waiters. Each waiter can only serve one table at a time. If all 10 are at the kitchen window waiting for food (blocked on I/O), no new tables can be served — even though the waiters are just standing idle.

**Real-life analogy (virtual threads):**
Same 10 waiters, but now: when a waiter is waiting at the kitchen window, they can go check on another table. Their current table's task is noted on a clipboard (Continuation on the heap). When the kitchen calls, they pick up the clipboard and resume exactly where they left off.

### How it works technically

```
Virtual thread blocks (DB query, HTTP call, file read):
  → JVM stack is serialized to the heap as a Continuation object
  → OS thread is freed to run another virtual thread

I/O completes:
  → Virtual thread is rescheduled
  → Continuation (stack) deserialized from heap back onto an OS thread
  → Execution resumes exactly where it blocked
```

### Old threads vs Virtual threads

| Aspect | Platform (OS) threads | Virtual threads |
|---|---|---|
| How many you can create | ~thousands (limited by OS + memory) | ~millions (cheap, heap-backed when blocked) |
| Stack location when blocked | Native memory (~1MB, wasted) | Heap (Continuation object, ~few KB) |
| Memory per blocked thread | ~1MB native | ~few KB heap |
| OS scheduler pressure | High (one OS thread per Java thread) | Low (few OS threads, many virtual threads) |
| Best for | CPU-intensive work | I/O-intensive work (DB, HTTP, file) |

### Java 21 usage

```java
// Old: fixed thread pool — 200 platform threads max
ExecutorService pool = Executors.newFixedThreadPool(200);

// New: one virtual thread per task — millions possible
ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor();
```

**Spring Boot 3.2+:**
```properties
# application.properties
spring.threads.virtual.enabled=true
```
This switches the Tomcat thread pool to virtual threads — each HTTP request gets its own virtual thread.

### The tradeoff

- Blocked virtual threads serialize their stack to the **heap** → more heap usage and GC pressure when millions of virtual threads are blocked simultaneously
- The bottleneck shifts from native memory (stack) to heap memory (Continuation objects)
- For most Spring Boot apps making DB/HTTP calls: virtual threads dramatically improve throughput with negligible GC impact

### When to use

- **I/O-bound apps** (REST APIs, DB-heavy services, microservice clients): virtual threads shine — handle far more concurrency with far fewer OS threads
- **CPU-bound work** (image processing, heavy computation, machine learning): no benefit — the bottleneck is CPU time, not thread count
