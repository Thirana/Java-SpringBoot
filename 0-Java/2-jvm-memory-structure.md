# JVM Memory — Structure

> What each memory area is, what lives there, and how it maps to your running Spring Boot app.

---

## 1. Process vs Threads — The OS Model

### What is a process?

- The OS-level unit of isolation
- Has its own virtual address space, its own file descriptors, its own heap
- Two processes cannot read each other's memory without explicit inter-process communication (IPC)
- Each process is fully independent — crashing one doesn't crash others

**Real-life examples:**

- Opening Chrome browser → one OS process
- Opening Chrome + IntelliJ at the same time → two separate processes (they cannot share memory)
- Restarting Chrome doesn't affect IntelliJ — separate address spaces

**Java context:**

- Running `java -jar app.jar` → one OS process spawned
- Running the same jar twice in two terminals → two separate JVM processes
- Each microservice on a machine is a separate process

### What is a thread?

- Lives inside a process and shares the process's entire address space
- Multiple threads within one process can read and write the same variables
- Each thread owns privately:
  - Its own call stack (the chain of method calls currently active)
  - Its execution position (where it is in the instruction stream)

**Real-life examples:**

- Chrome process has many threads:
  - UI rendering thread — draws the page
  - Network thread — fetches resources in the background
  - Download thread — handles file downloads while you keep browsing
  - JavaScript engine thread — runs page scripts
- All are inside the same Chrome process, sharing the same memory

**Java / Spring Boot context:**

- `java -jar app.jar` starts one JVM process
- Every `new Thread(() -> doWork())` creates an OS-level thread inside that process
- Spring MVC: a thread pool handles HTTP requests — each in-flight request runs on one thread
- All those threads share the same heap — a `CustomerService` bean is one object visible to all of them

> The JVM is a single OS process. Every `new Thread()` you create in Java is an OS-level thread living inside that one process.

This is the foundation for everything else: **shared areas** (Heap, Metaspace) are visible to all threads; **per-thread areas** (Stack, PC Register) are private.

---

## 2. JVM Runtime Data Areas — Full Map

```
┌──────────────────────────────────────────────────────────────────────┐
│                          JVM PROCESS                                 │
│                                                                      │
│  ── SHARED BY ALL THREADS ─────────────────────────────────────────  │
│                                                                      │
│  ┌─────────────────────────┐  ┌──────────────────────────────────┐   │
│  │          HEAP           │  │    METHOD AREA (Metaspace)       │   │
│  │                         │  │                                  │   │
│  │  All objects & arrays   │  │  Class metadata & static fields  │   │
│  │  String Pool            │  │  Method bytecodes                │   │
│  │  GC-managed             │  │  Runtime constant pool           │   │
│  │  -Xms / -Xmx            │  │  -XX:MaxMetaspaceSize            │   │
│  └─────────────────────────┘  └──────────────────────────────────┘   │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │  DIRECT MEMORY (Off-Heap)  — NOT GC-managed                  │    │
│  │  ByteBuffer.allocateDirect(), Netty buffers, NIO channels    │    │
│  │  -XX:MaxDirectMemorySize                                     │    │
│  └──────────────────────────────────────────────────────────────┘    │
│                                                                      │
│  ── PER-THREAD (PRIVATE) ──────────────────────────────────────────  │
│                                                                      │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │    THREAD 1      │  │    THREAD 2      │  │    THREAD 3      │   │
│  │  ┌────────────┐  │  │  ┌────────────┐  │  │  ┌────────────┐  │   │
│  │  │ JVM Stack  │  │  │  │ JVM Stack  │  │  │  │ JVM Stack  │  │   │
│  │  │  (frames)  │  │  │  │  (frames)  │  │  │  │  (frames)  │  │   │
│  │  └────────────┘  │  │  └────────────┘  │  │  └────────────┘  │   │
│  │  ┌────────────┐  │  │  ┌────────────┐  │  │  ┌────────────┐  │   │
│  │  │PC Register │  │  │  │PC Register │  │  │  │PC Register │  │   │
│  │  └────────────┘  │  │  └────────────┘  │  │  └────────────┘  │   │
│  │  ┌────────────┐  │  │  ┌────────────┐  │  │  ┌────────────┐  │   │
│  │  │ Native     │  │  │  │ Native     │  │  │  │ Native     │  │   │
│  │  │ Stack      │  │  │  │ Stack      │  │  │  │ Stack      │  │   │
│  │  └────────────┘  │  │  └────────────┘  │  │  └────────────┘  │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 3. Heap

**In plain terms:** The heap is the main memory area where all your objects live while the app is running. Every time you do `new Something()`, it goes here. It's shared by all threads, and the garbage collector is responsible for cleaning up objects that are no longer needed.

**Real-life analogy:** A shared office desk area — every employee (thread) can walk up and use or modify anything on it. A cleaner (GC) regularly walks through and removes items nobody is using anymore.

**What lives here:**

- Every object created with `new` — `new Customer()`, `new ArrayList<>()`, `new Order()`
- All arrays — `int[]`, `String[]`
- The **String Pool** (Java 8+)
- Spring singleton beans — the single `CustomerService` instance all request threads share

**Java examples:**

```java
Customer c = new Customer();      // Customer object → heap; variable c (reference) → stack
List<Order> orders = new ArrayList<>();   // ArrayList object → heap
String status = "ACTIVE";         // String object → heap (String Pool)
```

**Spring Boot at runtime:**

- `@Service CustomerService` → one object on the heap, referenced by Spring IoC
- `repository.findAll()` → returns a `List` and `Customer` objects, all on the heap
- HTTP request/response objects → created per request, die after the response is sent

### GC Sub-Regions

| Sub-region             | Real-life analogy                                                 | Purpose                                       |
| ---------------------- | ----------------------------------------------------------------- | --------------------------------------------- |
| **Eden (Young Gen)**   | New hire's inbox — most tasks are done and discarded the same day | New objects born here; most die here quickly  |
| **Survivor (S0 / S1)** | In-progress tray — survived one review cycle, still active        | Objects that survived one Minor GC            |
| **Old Gen (Tenured)**  | Long-term filing cabinet — stable, ongoing work                   | Objects promoted after surviving multiple GCs |

- **Minor GC** — cleans Eden + Survivor only; fast, frequent (milliseconds); usually stop-the-world briefly
- **Major / Full GC** — collects Old Gen; slow, longer stop-the-world pauses; avoid frequent Full GCs in production

**Tuning:**

```
-Xms512m    # initial heap size (pre-allocate to avoid resize on startup)
-Xmx4g      # maximum heap size
```

**Failure:** `OutOfMemoryError: Java heap space` — GC ran but couldn't free enough memory to satisfy an allocation.

---

### String Pool

**In plain terms:** The JVM keeps a special pool of strings so that identical string literals are stored only once in memory. If ten objects all have the status `"ACTIVE"`, they all point to the same single string rather than each holding their own copy.

**Real-life analogy:** A company glossary pinned on the wall — instead of every employee writing "Status: ACTIVE" on their own notepad, they all point to the same glossary entry. One copy exists no matter how many people reference it.

**How it works:**

- String literals (`"ACTIVE"`, `"PENDING"`) are automatically **interned** — stored once in the pool
- All variables holding the same literal point to the same pool object (same memory address)
- `new String("ACTIVE")` bypasses the pool — creates a brand new heap object
- `String.intern()` — manually add a runtime string to the pool; returns the shared reference

**Java examples:**

```java
String a = "ACTIVE";
String b = "ACTIVE";
a == b;                      // true — both point to the same pool object

String c = new String("ACTIVE");
a == c;                      // false — c is a separate heap object
a.equals(c);                 // true — same content, different reference

String d = c.intern();
a == d;                      // true — intern() returned the pool entry
```

**Real Spring Boot scenario:**

- An `Order` entity with `String status = "ACTIVE"`. With 100,000 Order objects all having status `"ACTIVE"`, the pool means all 100,000 reference the same single `String` object in memory instead of 100,000 separate objects.

**Where it lives:** Java 7+: inside the heap (Old Gen). Before Java 7: inside PermGen.

---

### TLAB — Thread Local Allocation Buffer

**In plain terms:** Each thread gets its own small private chunk of memory carved out of Eden. When that thread creates a new object, it uses its own chunk without needing to coordinate with any other thread. Only when the chunk runs out does it need to go back and get a new one — which is the only moment any locking is needed.

**Real-life analogy:** Each developer has a small stack of sticky notes on their own desk. They grab a sticky note instantly without asking anyone. Only when they run out do they go to the stationery cupboard (Eden) and grab a fresh stack — that single trip requires coordination, but individual sticky note use is completely free.

**How it works:**

- Each thread is given a private chunk of Eden space (its TLAB)
- The thread allocates new objects inside its own TLAB with zero synchronization
- When the TLAB fills up, the thread requests a fresh chunk from Eden (requires locking — brief)
- Between TLAB refills, every `new` allocation is just a pointer bump — extremely fast

**Why it matters:**

- Without TLAB: every `new SomeObject()` would need a lock on the global Eden pointer → constant thread contention
- With TLAB: thousands of allocations per second per thread with no contention at all

**Java example:**

```java
// Processing 100,000 orders in a loop:
for (int i = 0; i < 100_000; i++) {
    Order o = new Order(i);   // allocated in this thread's TLAB — no lock
    process(o);
}
// The TLAB refills a handful of times total — only those moments need coordination
```

---

## 4. Method Area (Metaspace)

**In plain terms:** This is where the JVM stores everything about your classes themselves — not the objects you create, but the class definitions. So method bytecode, static fields, and class metadata like field names and types all live here. It's loaded once per class and shared by everyone.

**Real-life analogy:** A company's blueprint vault — stores architectural plans (class definitions) for every building type. When you construct a new house (object), you consult the blueprint; the blueprint itself is stored once and shared by all constructions.

**What lives here:**

- Class metadata — field names, types, access modifiers, inheritance chain
- Bytecode of every method (`processOrder()`, `findAll()`, `save()`)
- Static fields and their current values (`static int orderCount`)
- Runtime Constant Pool per class — resolved references to other classes, methods, fields

**Java examples:**

- `CustomerService.class` is loaded → its method bytecodes and field descriptors stored in Metaspace
- `static final String DEFAULT_STATUS = "ACTIVE"` → value lives in Metaspace
- `@Entity Customer` → Hibernate reads Customer's Metaspace metadata via reflection to build SQL queries
- Every `@Service`, `@Repository`, `@Controller` class → class definition in Metaspace

### PermGen vs Metaspace

|                | PermGen (Java ≤ 7)                | Metaspace (Java 8+)                        |
| -------------- | --------------------------------- | ------------------------------------------ |
| Location       | Inside JVM heap                   | Native memory (outside heap)               |
| Max size       | Fixed (`-XX:MaxPermSize`)         | Dynamic (grows to available system memory) |
| OOM error      | `OutOfMemoryError: PermGen space` | `OutOfMemoryError: Metaspace`              |
| Common trigger | JSP-heavy apps, too many classes  | Classloader leak                           |

**Failure mode:** `OutOfMemoryError: Metaspace` — almost always a **classloader leak**:

- Frameworks generating classes dynamically: Hibernate proxies, cglib, Groovy scripts
- Old ClassLoader instances not GC'd because something still holds a reference
- Classic symptom on Tomcat: deploying a new WAR without restarting the JVM — old WAR's classes stay loaded

**Tuning:**

```
-XX:MaxMetaspaceSize=256m    # cap Metaspace growth (useful to catch leaks early)
```

---

## 5. JVM Stack

**In plain terms:** Every thread has its own stack that tracks which methods are currently running and what local variables they hold. Each time a method is called, a new frame is added on top. When it returns, that frame is removed. Nothing on the stack is visible to other threads.

**Real-life analogy:** Each waiter (thread) carries a personal order pad. Every time they take a new table's order (method call), they clip a fresh sheet on top. When they finish serving that table (method returns), they remove that sheet. The pad is completely private — no other waiter can read it.

**What lives here (per thread):**

- One **stack frame** per active method call
- Frames push when a method is called, pop when it returns
- Everything here is private — no other thread can access it

**Java example — frame stack:**

```
HTTP request thread calls: handleRequest() → processOrder() → calculateTotal()

Stack (top = currently executing):
┌────────────────────┐  ← active frame
│  calculateTotal()  │
├────────────────────┤
│   processOrder()   │
├────────────────────┤
│   handleRequest()  │
└────────────────────┘  ← oldest frame
```

### Stack Frame Anatomy

```
┌─────────────────────────────────────────┐
│              STACK FRAME                │
│          processOrder(order, qty)       │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │      Local Variable Table       │   │
│  │  slot 0: this (OrderService)    │   │
│  │  slot 1: order (→ heap object)  │   │
│  │  slot 2: qty   (int value: 5)   │   │
│  │  slot 3: total (double value)   │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │         Operand Stack           │   │
│  │  Working scratch space for      │   │
│  │  current bytecode operation     │   │
│  └─────────────────────────────────┘   │
│  ┌─────────────────────────────────┐   │
│  │           Frame Data            │   │
│  │  Return address (where to go    │   │
│  │  when this method returns)      │   │
│  │  Exception table reference      │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

#### 1. Local Variable Table

- Fixed-size array of slots — size determined at compile time
- Slot 0 (instance methods): always holds `this`
- Subsequent slots: method parameters in order, then local variable declarations
- Primitive types (`int`, `long`, `double`) stored **directly as values**
- Object types store a **reference (pointer)** — not the object itself (object is on the heap)

**Java example:**

```java
void processOrder(Order order, int qty) {
    // slot 0: this          (reference → OrderService object on heap)
    // slot 1: order         (reference → Order object on heap)
    // slot 2: qty           (int value 5, stored directly — no heap involved)
    double total = order.getPrice() * qty;
    // slot 3: total         (double value, stored directly)
}
```

> **Why Java is "pass by value":** Passing an object copies the _reference_ (pointer) into a new slot, not the object itself. Reassigning that reference inside the method doesn't affect the caller. But mutating the object's fields does — both the caller and the callee hold references pointing to the same heap object.

#### 2. Operand Stack

- The JVM is a **stack machine** — instructions pop operands, compute, push results
- Working scratch space for the current operation
- Like a calculator's display — you push numbers, apply an operation, result appears

**In plain terms:** When the JVM executes bytecode, it needs a scratch space to hold intermediate values during a computation — like the numbers you're currently adding together. The operand stack is that scratch space. Each bytecode instruction pushes values onto it or pops them off to work with.

**Real-life analogy:** A cashier's register display — shows the running total, cleared after each transaction.

```
// Java: int result = a + b;
// Generated bytecode:
iload_1    // push value from local slot 1 (a) onto operand stack
iload_2    // push value from local slot 2 (b) onto operand stack
iadd       // pop two ints, add them, push the result
istore_3   // pop result and store in local slot 3 (result)
```

#### 3. Frame Data

- Reference to the class's Runtime Constant Pool (for resolving method/field references during execution)
- **Return address** — the bytecode instruction to resume in the calling frame after this method returns
- Exception table reference — which `catch` blocks apply to which bytecode ranges in this method

### Stack Failure Modes

| Error                                                  | Cause                   | Real-life example                                                  |
| ------------------------------------------------------ | ----------------------- | ------------------------------------------------------------------ |
| `StackOverflowError`                                   | Stack depth exceeded    | `fibonacci(n)` with no base case — frames pile up forever          |
| `OutOfMemoryError: unable to create new native thread` | OS refused a new thread | Spawning 10,000 threads each with 1MB stack = 10GB just for stacks |

**Tuning:**

```
-Xss512k    # per-thread stack size (default ~512KB–1MB depending on JVM/OS)
```

> 1,000 threads × 1MB stack = 1GB of native memory consumed just by stacks, before any heap object is created. Reducing `-Xss` is a key lever on thread-heavy servers.

---

## 6. PC Register (Program Counter)

**In plain terms:** Every thread has a tiny register that just stores one thing — a pointer to the exact bytecode instruction it's currently executing. This is how the JVM knows where to resume a thread after it was paused by the OS scheduler.

**Real-life analogy:** A bookmark in a book — tells you exactly which line you were reading when you stopped. When you put the book down (thread paused by OS scheduler) and pick it up again later (thread resumed), you open straight to the bookmarked page.

**What it is:**

- One register per thread — holds the address of the **currently executing bytecode instruction**
- Updated after every instruction — always points to the next instruction to run
- Entirely private to the thread

**Lifecycle:**

- On method call: current PC is saved in the calling frame's frame data; PC jumps to first instruction of the invoked method
- On method return: PC is restored from the saved value in the calling frame
- On thread context switch: OS saves all CPU state including the PC; restores it on resume
- Native method executing: PC value is `undefined` — native C/C++ code is tracked by the OS, not the JVM

**Real-life Java context:**

- `jstack <pid>` output shows the PC + frame chain for every thread at that instant
- `"BLOCKED at com.example.OrderService.processOrder(OrderService.java:47)"` → that thread's PC is pointing at line 47's bytecode

---

## 7. Native Method Stack

**In plain terms:** When Java calls into native C or C++ code via JNI, that code needs its own call stack — it can't use the JVM stack because it follows completely different rules. So the JVM maintains a separate native stack for exactly those moments, one per thread.

**Real-life analogy:** Hiring an external contractor who works at their own office with their own tools and workflows. When you need their work done (native method call), they go to their workspace (native stack). They don't use your company's desk space or filing system (JVM stack).

**What it is:**

- Separate call stack for native code invoked via JNI (`native` keyword)
- Uses OS/CPU calling conventions — not JVM stack frames
- One per thread, active only while native code is executing

**Java examples where the native stack is active:**

- `System.arraycopy()` — implemented natively for maximum performance
- `Object.hashCode()` — default implementation is native
- JDBC drivers making OS-level socket or file system calls
- `ByteBuffer.allocateDirect()` — calls the OS memory allocator
- TensorFlow Java bindings, LWJGL (OpenGL), hardware driver integrations

**When it matters:**

- Standard Java profilers cannot show what happens inside native frames — need native agent support
- Heavy JNI code can overflow the native stack independently from the JVM stack

---

## 8. Direct Memory (Off-Heap)

**In plain terms:** This is memory that sits completely outside the JVM heap — allocated directly from the OS. The garbage collector doesn't touch it, so you get much faster I/O because the OS can move data straight in and out without going through the heap. Tools like Netty rely heavily on this.

**Real-life analogy:** Renting an external warehouse separate from your office. The office facilities team (GC) doesn't manage it — they don't clean it, don't inventory it, don't know it exists. You're fully responsible for it. The benefit: freight trucks (OS I/O) can load and unload directly at the warehouse loading dock without routing through your office reception (JVM heap) — much faster for bulk transfers.

**What it is:**

- Memory allocated outside the JVM heap via `ByteBuffer.allocateDirect()`
- Lives in native OS memory — not tracked or collected by the GC
- Freed when the `ByteBuffer` object itself is GC'd (via a `Cleaner`), or manually

**Why use it:**

- **Zero-copy I/O** — the OS can move data directly between a network socket/disk and this memory without copying it through the JVM heap first
- Avoids GC pressure for large, long-lived I/O buffers
- Critical for high-throughput systems moving gigabytes of data

**Real-world users:**

- **Netty** — all network I/O buffers are direct; this is a key reason Netty outperforms blocking I/O
- **Kafka** — zero-copy transfers between disk and network socket use direct memory
- **Spring Boot file upload** — ultimately flows through direct buffers inside the servlet container (Tomcat/Undertow)
- **NIO channels** — `FileChannel.transferTo()` uses direct memory internally

**Java example:**

```java
// 10MB of direct memory — outside the heap, not GC-managed
ByteBuffer directBuffer = ByteBuffer.allocateDirect(10 * 1024 * 1024);

// 10MB on the heap — GC-managed, but slower for bulk I/O
ByteBuffer heapBuffer = ByteBuffer.allocate(10 * 1024 * 1024);
```

**Tuning:**

```
-XX:MaxDirectMemorySize=512m    # cap total direct memory allocation
```

**Failure:** `OutOfMemoryError: Direct buffer memory` — direct memory pool exhausted. Common cause: ByteBuffers not being released after use (Netty buffer leak, missing `release()` calls).

---

## 9. Where Does Each Thing Actually Live?

```java
public class Order {
    static int orderCount = 0;          // → Metaspace (static field)
    String id;                          // → Heap (field on the Order instance)
    String status = "ACTIVE";           // → Heap (reference) → String Pool entry on heap

    public int calculate(int qty) {
        int price = 99;                 // → Stack (local variable slot in current frame)
        return qty * price;             // → Operand stack (during bytecode computation)
    }
}

// In OrderService (a Spring singleton — lives on the heap):
Order order = new Order();              // `order` reference → Stack frame slot
                                        // Order object itself → Heap (starts in Eden)
Order.orderCount++;                     // reads/writes Metaspace (static field)
order.calculate(5);                     // new stack frame pushed on this thread's stack
```

**Spring Boot app at runtime — full memory map:**

```
Metaspace
  ├─ OrderService.class        (method bytecodes, field descriptors)
  ├─ Customer.class            (all @Entity metadata Hibernate reads via reflection)
  ├─ OrderController.class     (@RequestMapping method bytecodes)
  └─ static DEFAULT_STATUS     (shared constant, readable from any thread)

Heap
  ├─ Spring singleton beans    (one OrderService, one CustomerRepo — shared by all threads)
  ├─ HTTP request/response     (created per request, die after response — Eden)
  ├─ JPA entity objects        (Customer, Order instances from DB — Eden → maybe Old Gen)
  └─ String Pool               ("ACTIVE", "PENDING", "SHIPPED" — one copy each, shared)

Direct Memory
  └─ Tomcat/Netty I/O buffers  (request/response byte buffers — outside heap)

Per-thread Stack (Spring MVC: one thread per in-flight HTTP request)
  ├─ Local vars in controller  (OrderRequest request, BindingResult result)
  ├─ Local vars in service     (Order o, int qty, double total)
  └─ Method call chain frames  (controller → service → repository → JPA internals)
```

---

## 10. Quick Reference

```
┌───────────────────────┬────────────────┬──────────────────────────────────────────┐
│ Area                  │ Scope          │ Holds                                    │
├───────────────────────┼────────────────┼──────────────────────────────────────────┤
│ Heap                  │ Shared         │ Objects, arrays, String Pool (GC-managed) │
│   └ Eden / Survivor   │ Shared         │ Newly created, short-lived objects        │
│   └ Old Gen           │ Shared         │ Long-lived objects (promoted from Eden)   │
│ Method Area           │ Shared         │ Class metadata, static fields,           │
│ (Metaspace)           │                │ method bytecodes, runtime constant pool   │
│ Direct Memory         │ Shared         │ Off-heap ByteBuffers (not GC-managed)     │
├───────────────────────┼────────────────┼──────────────────────────────────────────┤
│ JVM Stack             │ Per-thread     │ Stack frames per method call              │
│   └ Frame             │ Per-method     │ Local variable table, operand stack,      │
│                       │                │ return address, exception table ref       │
│ PC Register           │ Per-thread     │ Address of currently executing bytecode   │
│ Native Stack          │ Per-thread     │ JNI / native method call frames           │
└───────────────────────┴────────────────┴──────────────────────────────────────────┘
```
