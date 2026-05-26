# JIT Compilation

---

## Interpretation vs Compilation — The Foundation

Before understanding JIT, you need to be clear on what interpretation and compilation mean, because JIT is essentially a combination of both.

### Compilation

Compilation is the process of **translating your source code into another form before the program runs**. That translation happens once at build time. When the program actually executes, it runs the already-translated output — no translation work needed at runtime.

```
Source code  ──(compiler)──▶  Output  ──▶  Runs directly

Example (C language):
hello.c  ──(gcc compiler)──▶  hello (native binary)  ──▶  CPU executes directly
```

The CPU understands native machine code natively — it can execute it at full speed with no middleman.

### Interpretation

Interpretation means **reading and executing code one instruction at a time, at runtime**. There is no pre-translation step. The interpreter reads each instruction, figures out what it means, and immediately performs that operation — then moves to the next instruction.

```
Source/bytecode  ──▶  Interpreter reads line 1, executes it
                  ──▶  Interpreter reads line 2, executes it
                  ──▶  Interpreter reads line 3, executes it
                  ──▶  ... (repeated for every instruction, every time)
```

This works, but it is slower than compiled native code because the interpreter is doing translation work on every single instruction, every time it runs.

### Where Java fits

Java uses **both** — in sequence:

```
Step 1 — Compile (build time):
  CustomerService.java  ──(javac)──▶  CustomerService.class  (bytecode)
  Bytecode is NOT native machine code — no CPU can run it directly

Step 2 — Interpret (startup):
  JVM reads CustomerService.class bytecode and interprets it instruction by instruction
  Works immediately, but slow — the interpreter overhead is on every instruction

Step 3 — JIT compile (runtime, for hot methods):
  JVM detects frequently-called methods and compiles their bytecode → native machine code
  That native code is cached and used directly from then on — interpreter overhead gone
```

This is why Java services get faster after they "warm up" — the JIT has had time to compile the hot paths to native code. The first requests run interpreted; after warmup they run as native compiled code.

---

### Bytecode vs Native Machine Code

**Native machine code** is instructions written specifically for one CPU architecture — x86, ARM, etc. The CPU understands it directly and executes it without any translation. It is tied to the hardware — a binary compiled for an Intel x86 CPU won't run on an ARM chip (like Apple Silicon) without recompilation.

**Bytecode** is a middle ground — it is not source code, but it is also not native machine code. It is a compact, low-level set of instructions designed for the JVM to read, not for the CPU. No CPU natively understands bytecode — it can only run on top of a JVM.

**Concrete example — the same addition through all three stages:**

```java
// Stage 1 — Java source code (what you write):
int result = a + b;
```

```
// Stage 2 — Bytecode (what javac produces, lives in the .class file):
iload_1    // load variable 'a'
iload_2    // load variable 'b'
iadd       // add them
istore_3   // store into 'result'

// The CPU has no idea what iload_1 or iadd means.
// Only the JVM knows how to read this.
```

```
// Stage 3 — Native machine code (what JIT produces at runtime):
mov eax, [rbp-8]     // load 'a' into CPU register
add eax, [rbp-12]    // add 'b' directly on the CPU
mov [rbp-16], eax    // store result

// The CPU executes this directly — no translation, full speed.
```

**The key trade-off Java made:**

| | Native machine code | Bytecode |
|---|---|---|
| Who runs it | The CPU directly | The JVM |
| Speed | Fastest | Slower (needs interpretation or JIT) |
| Portability | Tied to one CPU/OS | Runs on any machine that has a JVM |

This is Java's "write once, run anywhere" promise — you compile your `.java` to bytecode once, and that same `.class` file runs on Windows, Linux, or Mac because each platform has its own JVM that knows how to interpret or JIT-compile it. The JVM acts as the portability layer between your code and the underlying hardware.

---

## Why Interpretation Is Slow — The Problem JIT Solves

When the JVM starts running your code, it uses a **template interpreter** to execute bytecode. For each bytecode instruction, the interpreter runs 5 steps:

1. **Fetch** — read the current instruction
2. **Decode** — figure out what operation it is
3. **Dispatch** — jump to the right handler code
4. **Execute** — perform the operation
5. **Advance** — update the PC register to the next instruction

That is 5 steps for every single bytecode instruction. For `int result = a + b`, the interpreter cycles through `iload_1`, `iload_2`, `iadd`, `istore_3` — 20 decode/dispatch steps just for one addition. Native compiled code has none of this overhead — the CPU executes one machine instruction per clock cycle, directly in registers.

**Why not just compile everything to native upfront (AOT)?**

- You don't know which methods will be called frequently until the program actually runs
- The interpreter can **profile** the running program — gathering type information, branch outcomes, and call counts that AOT cannot know
- That profiling data enables **speculative optimizations** that produce native code faster than static AOT compilers can

> **Core insight: JIT's superpower is that it compiles with knowledge of actual runtime behavior.**

---

## How HotSpot JIT Works — Tiered Compilation

HotSpot (the JVM in the JDK) uses a **tiered compilation** model with two compilers. Every method starts interpreted and may be promoted based on how frequently it is called.

```
┌──────────────────────────────────┐
│  Tier 0 — Interpreter            │  ← all methods start here
│  Walks bytecode directly         │
│  Collects invocation counts      │
└──────────────────┬───────────────┘
                   │ threshold: ~1,500 calls
                   ▼
┌──────────────────────────────────────────────┐
│  Tier 1–3 — C1 Compiler (client)             │
│  Quickly compiles method to native code      │
│  Instruments: type profile, branch outcomes  │
└──────────────────────┬───────────────────────┘
                       │ threshold: ~10,000 calls (method goes 'hot')
                       ▼
┌──────────────────────────────────────────────────────────┐
│  Tier 4 — C2 Compiler (server)                           │
│  Aggressively optimizes using collected profile data     │
│  Inlining, escape analysis, devirtualization,            │
│  loop unrolling, lock elision                            │
└──────────────────────────────────────────────────────────┘
         │
         │ (if a speculative assumption fails)
         └─────────────────────── deoptimize ──────────────▶ back to Tier 0
```

Most of your code never leaves Tier 0 or Tier 1. Only truly hot paths get C2-compiled.

### C1 (Client Compiler)

- Goal: **fast** compilation, not optimal code
- Produces decent native code quickly
- Instruments the code with profiling hooks that record:
  - What concrete types appear at each virtual call site
  - Which branches are taken and how often
  - Which call sites are called most frequently
- Builds a statistical model of the program's actual runtime behavior — this is what C2 consumes

### C2 (Server Compiler)

- Goal: **optimal** code, using C1's profile data
- A sophisticated optimizing compiler that makes aggressive speculative bets based on observed behavior
- Takes significantly longer to compile — the JVM only runs C2 on hot methods to avoid wasting compile time
- Capable of inlining, escape analysis, devirtualization, loop unrolling, and lock elision

**Spring Boot context:**
- On startup, Spring loads and initializes hundreds of beans — this causes a burst of class loading and initial C1 compilations
- Methods like `DispatcherServlet.doDispatch()`, your `@Service` methods, and JPA query execution paths become hot quickly under traffic and get C2-compiled
- The first few hundred requests after startup run on interpreted or C1 code — noticeably slower than steady state

---

## Key JIT Optimizations

### 1. Method Inlining — The Most Impactful Optimization

Inlining takes the body of a called method and pastes it directly into the caller, eliminating the call entirely.

**Why a method call has overhead:**
- Argument setup
- Frame push onto the stack
- PC save
- Execute
- Frame pop
- Return value handling

For tiny utility methods, this overhead can dwarf the actual work being done.

```
WITHOUT INLINING                     AFTER C2 INLINING

┌──────────────────────┐            ┌──────────────────────────────┐
│  add(x)              │            │  processAll()                │
│  return x + BASE     │            │                              │
├──────────────────────┤   ──────▶  │  // processItem() inlined    │
│  processItem(i)      │            │  // add() inlined            │
│  result += add(i.val)│            │                              │
├──────────────────────┤            │  result += i.val + BASE      │
│  processAll()        │            │                              │
│  processItem(i)      │            │  No calls. Pure CPU          │
└──────────────────────┘            │  arithmetic on registers.    │
                                    └──────────────────────────────┘
3 frame pushes, pops per item        0 calls, 0 frame overhead
```

**Why inlining is the gateway optimization:**
- Once a method is inlined, the JIT can see more code at once
- This exposes dead code, constant values, and loop bodies for further optimization
- Every other optimization listed below becomes more powerful after inlining

**Size limits:**
- Default: ~325 bytecodes per method
- Larger methods won't be inlined
- Keep hot utility methods small so they stay eligible

```bash
-XX:MaxInlineSize=35        # max bytecodes for trivial inlining
-XX:FreqInlineSize=325      # max bytecodes for hot method inlining
-XX:+PrintInlining          # see all inlining decisions in output
```

**Spring Boot context:**
- Spring's cglib proxies (`@Transactional`, `@Cacheable`) wrap your service methods with generated classes — these proxy calls are initially virtual dispatches, but after profiling, JIT inlines straight through them at steady state

---

### 2. Escape Analysis — Objects That Never Leave a Method

Escape analysis answers: does this object ever leave the method that creates it?

```java
public double distanceTo(double x2, double y2) {
    Point delta = new Point(x2 - this.x, y2 - this.y); // Does delta escape?
    return Math.sqrt(delta.x * delta.x + delta.y * delta.y);
}
```

Normally, `new Point(...)` allocates on the heap — GC-managed, object header overhead, potential GC pressure. But C2 can prove that `delta` is never stored in a field, never passed to another thread, never returned — it **does not escape** the method.

**What C2 does when an object does not escape:**

- **Stack allocation** — allocate the object's fields directly in the current stack frame as local variable slots. No heap allocation, no GC involvement.
- **Scalar replacement** — even better: C2 does not create the object at all. It replaces `delta.x` and `delta.y` with two plain local variables. What was an object reference becomes two CPU registers.

```java
// What you write:
for (int i = 0; i < 1_000_000; i++) {
    Point p = new Point(i, i * 2); // looks like 1M allocations
    process(p.x + p.y);
}

// What C2 actually runs (after escape analysis + scalar replacement):
for (int i = 0; i < 1_000_000; i++) {
    process(i + i * 2); // just arithmetic — no allocation at all
}
```

> This is why Java microbenchmarks sometimes show that creating a small object in a tight loop is surprisingly fast — C2 is not actually allocating anything.

---

### 3. Devirtualization — Removing the Virtual Dispatch Tax

Every call through an interface or superclass reference normally requires a **virtual dispatch** — looking up the concrete method at runtime via the vtable. That lookup prevents inlining.

```java
Animal animal = getAnimal(); // Could be Dog, Cat, Fish...
animal.makeSound();          // Virtual dispatch required — which makeSound()?
```

C1's type profiling records what actually gets passed. If `animal` has been a `Dog` 100% of the time across 10,000 calls, C2 **speculatively devirtualizes**:

```java
// What C2 generates (roughly):
if (animal.class == Dog.class) {
    // inlined Dog.makeSound() body directly — no dispatch
    System.out.println("Woof");
} else {
    // uncommon trap → deoptimize to interpreter
}
```

As long as the assumption holds, you get inlined, non-dispatching native code.

| Profile at call site | C2 strategy |
|---|---|
| Always one type | **Monomorphic** — one fast path + deopt trap |
| Two types (80/20) | **Bimorphic** — two fast paths + deopt trap |
| Three or more types | Falls back to full vtable dispatch |

**Spring Boot context:**
- Spring uses JDK dynamic proxies for interface-typed beans (`@Repository`, `@Service` injected as interfaces) — after profiling, JIT devirtualizes these call sites and inlines through the proxy

---

### 4. Dead Code Elimination

```java
private static final boolean DEBUG = false;

public void process() {
    if (DEBUG) {
        log("processing..."); // provably unreachable
    }
    doActualWork();
}
```

- C2 evaluates constant expressions at compile time
- `DEBUG` is `false` → the entire `if` block is removed from the generated native code
- No branch instruction, no overhead — the log call simply does not exist in the binary
- Dead code elimination **cascades**: inlining exposes more dead code → more constant folding → more simplification

---

### 5. Loop Optimizations

**Loop unrolling** — C2 replicates the loop body N times per iteration to reduce branch and counter overhead:

```java
// What you write:
int sum = 0;
for (int i = 0; i < 8; i++) {
    sum += arr[i];
}

// What C2 may generate (unrolled ×4):
int sum = 0;
sum += arr[0]; sum += arr[1]; sum += arr[2]; sum += arr[3];
sum += arr[4]; sum += arr[5]; sum += arr[6]; sum += arr[7];
// Loop counter check eliminated entirely
```

**Auto-vectorization** — C2 maps array loop patterns to SIMD CPU instructions:
- A single AVX `vpaddd` instruction adds 8 integers simultaneously using 256-bit registers
- For numeric loops over arrays, this alone can be an 8× throughput improvement

**Loop invariant hoisting** — expressions that don't change with the loop variable are moved outside:

```java
// What you write:
for (int i = 0; i < arr.length; i++) {
    result += arr[i] * Math.PI * scale; // Math.PI * scale is loop-invariant
}

// What C2 runs:
double factor = Math.PI * scale; // computed once, hoisted out
for (int i = 0; i < arr.length; i++) {
    result += arr[i] * factor;
}
```

---

### 6. Lock Elision

If escape analysis determines that a `synchronized` object is local and cannot be seen by another thread, C2 removes the lock entirely:

```java
public String buildKey(int id) {
    StringBuffer sb = new StringBuffer(); // StringBuffer is synchronized internally
    sb.append("user-");
    sb.append(id);
    return sb.toString();
}
```

- `sb` never escapes the method
- C2 strips out every `synchronized` block inside `StringBuffer`
- The generated code is identical to using an unsynchronized `StringBuilder`

> This is why the old advice "always use StringBuilder instead of StringBuffer for local variables" is less critical in modern JVMs — C2 handles it.

---

## On-Stack Replacement (OSR)

OSR solves a specific problem: what if a method has a very long-running loop that is entered only once? With normal tiered compilation, the method reaches the hot threshold only after the loop finishes — too late to benefit from compilation.

**OSR lets C2 compile a method while a loop inside it is still running.**

**How it works:**
1. The interpreter detects that a loop's back-edge counter has crossed the threshold
2. C2 is triggered to compile the method
3. When compilation finishes, execution is transferred from the interpreted loop into the compiled version **mid-iteration** — swapping the interpreter stack frame for a native stack frame on the fly
4. The compiled version resumes from exactly where the interpreter left off, using the same local variable values

```bash
# OSR compilations appear with a '%' flag in PrintCompilation output:
# timestamp  id  flags  method  size
#  1234      42   %    com/example/HotLoop::processAll @ 34 (127 bytes)
#                 ^
#                 % means OSR compilation
```

---

## Deoptimization — When JIT Bets Wrong

Every speculative optimization is a bet. When the bet is wrong, the JVM **deoptimizes**: throws away the compiled native code and falls back to the interpreter.

```java
// C2 compiled processData() assuming only Dog objects appear at the call site.
// 10,000,000 iterations: fine, all Dogs.
// Iteration 10,000,001: a Cat appears.
// Uncommon trap fires → deoptimize → recompile with updated type profile.
```

- One deoptimization is a brief pause
- If the new type keeps appearing, the JIT recompiles with the updated profile (**recompilation**)
- Frequent deoptimization on the same method = type instability in hot code — a performance problem worth investigating

### Common deoptimization triggers

| Trigger | Cause |
|---|---|
| Type profile invalidation | A new subtype appears at a previously monomorphic call site |
| Null encountered | C2 eliminated a null check — reference turned out to be null |
| Uncommon branch taken | A branch C2 assumed was cold is actually hit |
| Class loading | A new class loads and changes the hierarchy C2 reasoned about |

```bash
-XX:+PrintDeoptimization
# "made not entrant" in PrintCompilation output = method was deoptimized
# Frequent "made not entrant" on the same method = type instability in hot code
```

---

## Code Cache

The JIT compiles methods to native code and stores them in a fixed-size region of native memory called the **Code Cache**. If this fills up, the JVM silently stops compiling new methods — everything falls back to the interpreter and performance degrades.

**What happens when Code Cache fills up:**
- JVM logs: `CodeCache is full. Compiler has been disabled.`
- No new methods get compiled — hot paths stay interpreted
- Performance drops significantly and silently — no exception thrown, app keeps running but slowly
- Often happens gradually after hours or days of uptime, making it hard to diagnose

**Default sizes:**
- Java 8+: 240MB (split into three segments: non-method, profiled, non-profiled)
- Large Spring Boot apps with many beans, AOP proxies, and Hibernate-generated classes can hit this

**Spring Boot context:**
- Spring AOP (`@Transactional`, `@Cacheable`, `@Async`) generates cglib proxy classes — each adds methods to compile
- Hibernate generates proxy classes for lazy-loaded entities — adds more methods
- Apps with large numbers of `@Service`, `@Repository`, and `@Component` beans compile more methods on startup
- Microservices that have been running for days without restart are most vulnerable

**Tuning:**
```bash
-XX:ReservedCodeCacheSize=512m      # increase the Code Cache size
-XX:+UseCodeCacheFlushing           # enable flushing old compiled code when cache fills (Java 9+)
-XX:+PrintCodeCache                 # print Code Cache usage on JVM exit
```

**Monitoring in production:**
```bash
# Check Code Cache usage via JMX or:
java -XX:+PrintCodeCache -jar app.jar

# Output on exit:
# CodeCache: size=245760Kb used=84512Kb max_used=84512Kb free=161247Kb
```

---

## Graal JIT

GraalVM includes two separate things that share the same optimizer but serve different purposes:

| | Graal JIT | GraalVM Native Image |
|---|---|---|
| What it is | An alternative JIT compiler replacing C2 | AOT compiler — compiles entire app at build time |
| When code runs | At runtime (same as HotSpot) | At startup — no JIT at all |
| How to use | `-XX:+UseJVMCICompiler` in JDK 17+ | `native-image` tool, Spring Boot 3 AOT |
| Peak throughput | Higher than C2 for some workloads | Lower than warmed-up JIT (no runtime profiling) |
| Startup time | Same as HotSpot (requires warmup) | Milliseconds — no warmup needed |

### Graal JIT (runtime compiler)

- Written in Java — uses the **JVMCI** (JVM Compiler Interface) introduced in Java 9
- Available in JDK 17+ as an experimental option: `-XX:+UseJVMCICompiler`
- Produces better-optimized code than C2 for certain workloads (particularly partial escape analysis)
- Not commonly used in production yet — C2 is still the default and well-proven

### GraalVM Native Image (AOT — what Spring Boot 3 uses)

- Compiles the entire Spring Boot application to a standalone native binary at build time
- Uses a closed-world assumption: all classes, beans, and reflection must be known at build time
- Spring Boot 3 AOT processing generates the necessary metadata (reflection config, proxy classes) at build time so the native image compilation can succeed

**Tradeoffs for Spring Boot native:**

| Concern | JIT (HotSpot) | Native Image (GraalVM) |
|---|---|---|
| Startup time | Seconds | Milliseconds |
| Memory footprint | Higher | Lower |
| Peak throughput | Higher (after warmup) | Lower (no runtime profiling) |
| Build time | Fast | Slow (minutes) |
| Cold start (Kubernetes) | Problem | Solved |
| Dynamic features (reflection, proxies) | Works | Requires configuration |

**Spring Boot 3 native build:**
```bash
./mvnw -Pnative native:compile   # compile to native binary
./target/my-app                  # starts in ~50ms, no JVM needed
```

---

## Practical Tooling

### Observing JIT behavior

```bash
# See what the JIT is compiling in real time
java -XX:+PrintCompilation -jar app.jar

# Output format:
# timestamp  compile-id  flags  method-name                        size
#    1234        42        %    com/example/HotLoop::processAll @ 34  (127 bytes)
#
# Flags:
#   %  = OSR compilation (compiled mid-loop)
#   !  = has exception handler
#   s  = synchronized method
#   b  = blocking compile (happened synchronously)

# Print inlining decisions
java -XX:+PrintInlining -jar app.jar

# Disable JIT entirely (useful to isolate JIT vs logic bugs)
java -Xint -jar app.jar
```

### Benchmarking correctly — the warmup problem

> The single most common JVM benchmarking mistake is measuring performance before JIT warmup, which gives interpreter-speed numbers, not JIT-speed numbers.

Use **JMH (Java Microbenchmark Harness)**:

```java
@Warmup(iterations = 5, time = 1)        // 5 warmup iterations — not measured
@Measurement(iterations = 10, time = 1)  // 10 measured iterations
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.NANOSECONDS)
@State(Scope.Thread)
public class MyBenchmark {

    private int[] data = IntStream.range(0, 10_000).toArray();

    @Benchmark
    public int sumArray() {
        int sum = 0;
        for (int v : data) sum += v;
        return sum; // MUST return — prevents dead code elimination
    }
}
```

**What JMH handles:**
- Warmup isolation
- Fork separation — each benchmark in a fresh JVM to avoid profile pollution
- `Blackhole.consume()` to prevent C2 from eliminating computations whose results are never used
- Statistical analysis across iterations

Always return a value or pass it to `Blackhole` — C2 eliminates any computation whose result is provably unused.

### Cold start in production

Java services have a **cold start problem** — for the first seconds or minutes after startup, the JIT hasn't warmed up. Throughput is lower, latency is higher.

**In Kubernetes environments:**
- New pods receiving traffic before warmup will show degraded p99 latency
- Readiness probes should reflect actual readiness, not just "JVM process started"
- Some teams use **startup replay** — replaying recorded production traffic patterns immediately after pod startup to pre-heat the JIT before the pod enters the load balancer rotation
- Spring Boot Actuator's `/actuator/health` readiness probe can be customized to delay ready state until key endpoints have been warmed

---

## Quick Reference

```
┌──────────────────────────┬────────────────────────────────────────────────────────┐
│ Optimization             │ What it does                                           │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Method inlining          │ Pastes callee body into caller; eliminates call        │
│                          │ overhead; unlocks all further optimizations             │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Escape analysis          │ Proves object doesn't escape method →                  │
│ + scalar replacement     │ stack-allocates or eliminates the object entirely       │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Devirtualization         │ Replaces virtual dispatch with direct call based on    │
│                          │ type profile; enables inlining of virtual methods       │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Dead code elimination    │ Removes provably unreachable code; cascades from       │
│                          │ constant folding and inlining                           │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Loop unrolling           │ Replicates loop body to reduce counter/branch overhead │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Auto-vectorization       │ Maps array loops to SIMD instructions (AVX/SSE)        │
│                          │ for parallel arithmetic on multiple elements            │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Lock elision             │ Removes synchronized blocks on non-escaping objects    │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ OSR                      │ Compiles + switches to native code mid-loop,           │
│                          │ without waiting for the loop to finish                  │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Deoptimization           │ Reverts compiled code to interpreter when a            │
│                          │ speculation (type, null, branch) proves wrong           │
├──────────────────────────┼────────────────────────────────────────────────────────┤
│ Code Cache               │ Fixed native memory region storing compiled code;      │
│                          │ fills up → JIT stops, interpreter fallback             │
└──────────────────────────┴────────────────────────────────────────────────────────┘
```
