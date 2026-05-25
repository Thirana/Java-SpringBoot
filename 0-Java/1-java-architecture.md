# 02 · Java Architecture

> Quick-refresh notes — JDK, JRE, JVM, JIT, class loading, and how a Spring Boot project maps to these layers.

---

## The Big Picture — Nested Layers

Each layer wraps the one inside it. Understanding what each does stops you from confusing them.

```
┌─────────────────────────────────────────────┐
│  JDK  (Java Development Kit)                │
│  ┌───────────────────────────────────────┐  │
│  │  JRE  (Java Runtime Environment)     │  │
│  │  ┌─────────────────────────────────┐ │  │
│  │  │  JVM  (Java Virtual Machine)   │ │  │
│  │  │  ┌───────────────────────────┐ │ │  │
│  │  │  │  JIT  (Just-In-Time       │ │ │  │
│  │  │  │        Compiler)          │ │ │  │
│  │  │  └───────────────────────────┘ │ │  │
│  │  └─────────────────────────────────┘ │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

---

## JDK — Java Development Kit

The full toolkit for **writing and compiling** Java code. You install this on your dev machine.

### What it contains

- Everything in JRE (runtime to run programs)
- `javac` — the Java compiler (`.java` → `.class`)
- `javap` — bytecode disassembler (inspect `.class` files)
- `jdb` — Java debugger
- `jar` — tool to package `.class` files into a `.jar`
- `javadoc` — generates HTML docs from code comments
- Development headers and libraries

### Analogy to Node.js world

```
Node.js world          Java world
─────────────────────────────────
node (runtime)    →    JRE
npm               →    Maven / Gradle
nvm               →    SDKMAN (manages multiple JDK versions)
.js source        →    .java source
(no compile step) →    javac (.java → .class)
```

### In your Spring Boot project

```
Your machine needs JDK installed.
Maven (pom.xml) uses JDK to compile your .java files.
The output is a fat .jar file containing all .class files.
```

---

## JRE — Java Runtime Environment

Everything needed to **run** a compiled Java program. Does not include development tools. Production servers only need JRE, not the full JDK.

> **Note:** Since Java 11, JRE is no longer distributed separately. The JDK now includes everything. The distinction is still conceptually important though.

### What it contains

- JVM (the actual execution engine)
- Core class libraries (`java.lang`, `java.util`, `java.io`, etc.)
- Supporting files and configs

### Why it matters for Spring Boot

```
When you deploy your Spring Boot .jar to a server:
  Server needs JRE (or JDK) installed
  Your .jar + JRE = running application
  No source code needed on the server — only the compiled .jar
```

---

## JVM — Java Virtual Machine

The engine that **executes** bytecode. This is the core of Java's "write once, run anywhere" promise.

### What the JVM does

1. **Loads** `.class` files (bytecode) into memory
2. **Verifies** bytecode is safe and valid
3. **Interprets** bytecode into native machine instructions
4. **Optimises** hot code paths via JIT
5. **Manages memory** — allocates Stack and Heap, runs GC

### JVM is NOT Java-only

Any language that compiles to JVM bytecode can run on the JVM:

- **Kotlin** — modern Java alternative (Android, Spring Boot)
- **Scala** — functional + OOP language
- **Groovy** — dynamic scripting on JVM
- **Clojure** — Lisp dialect on JVM

> This is why Kotlin works seamlessly with Java libraries — they both compile to the same `.class` bytecode.

### JVM Memory Areas

```
┌──────────────────────────────────────────────────┐
│  JVM Runtime Data Areas                          │
│                                                  │
│  ┌─────────────┐  ┌────────────────────────────┐ │
│  │   Heap      │  │  Method Area (Metaspace)   │ │
│  │             │  │  Class definitions,        │ │
│  │  All objects│  │  static fields,            │ │
│  │  and arrays │  │  method bytecode           │ │
│  └─────────────┘  └────────────────────────────┘ │
│                                                  │
│  Per-thread:                                     │
│  ┌──────────┐  ┌────────────┐  ┌──────────────┐  │
│  │  Stack   │  │  PC Reg.   │  │ Native Stack │  │
│  │  frames  │  │  (current  │  │              │  │
│  │  locals  │  │  instruction│ │              │  │
│  └──────────┘  └────────────┘  └──────────────┘  │
└──────────────────────────────────────────────────┘
```

- **Heap** — all objects and arrays. Shared across threads. GC managed.
- **Method Area / Metaspace** — class metadata, static variables, method bytecode. Loaded once per class.
- **Stack** — one per thread. Holds method call frames (local vars, partial results).
- **PC Register** — tracks which bytecode instruction the current thread is executing.

---

## JIT — Just-In-Time Compiler

The JVM starts by **interpreting** bytecode (slow). JIT watches which code runs frequently ("hot paths") and **compiles those to native machine code** at runtime.

### Interpretation vs JIT compilation

```
Cold start (first run):
  bytecode  →  JVM interprets line by line  →  slow

After JIT kicks in:
  bytecode  →  JIT compiles hot method to native code  →  cached
            →  next call executes native code directly  →  fast
```

### Why this matters practically

```
Spring Boot startup feels slow → JVM is interpreting + JIT warming up
After a few minutes of traffic → JIT has compiled hot paths → fast

This is why Java services get faster after they "warm up"
Cold starts (serverless, auto-scaling) are slower for this reason
```

### JIT optimisations it does automatically

- **Inlining** — replaces a method call with the method's body directly
- **Dead code elimination** — removes code that never runs
- **Loop optimisation** — unrolls or vectorises tight loops
- **Escape analysis** — can allocate objects on Stack instead of Heap if they don't escape the method

> You don't write JIT code. You just benefit from it. Understanding it explains why Java's long-running performance rivals C++.

---

## Full Lifecycle — From .java File to Running App

```
1. You write:        CustomerService.java

2. javac compiles:   CustomerService.java  →  CustomerService.class
                     (bytecode — not machine code, not human readable)

3. Maven packages:   All .class files + dependencies  →  app.jar

4. You run:          java -jar app.jar
                          ↓
5. JVM starts:       Class Loader loads .class files from the .jar
                          ↓
6. JVM verifies:     Bytecode is safe and valid
                          ↓
7. JVM interprets:   Starts executing bytecode
                          ↓
8. JIT compiles:     Hot paths get compiled to native machine code
                          ↓
9. Running:          Your Spring Boot app is handling requests
```

---

## Class Loader — How .class Files Enter the JVM

The Class Loader is the part of the JVM that finds and loads `.class` files into memory. It follows a hierarchy.

```
Bootstrap ClassLoader       (loads core Java — java.lang.String, etc.)
       ↓
Extension ClassLoader        (loads JDK extensions)
       ↓
Application ClassLoader      (loads YOUR .class files and dependencies)
```

### Key behaviour — lazy loading

Classes are loaded **on first use**, not all at startup. Spring Boot's startup time is partly because it triggers loading of many classes eagerly.

### In Spring Boot

```
When Spring Boot starts:
  → App ClassLoader loads your @Service, @Controller, @Entity classes
  → Spring scans them via reflection (reads annotations)
  → Spring builds its IoC container (wires dependencies)
  → All this happens before the first request is served
```

---

## How Your Spring Boot Project Maps to Java Architecture

```
spring-boot-project/
│
├── src/main/java/                   ← .java source files (JDK compiles these)
│   └── com/example/
│       ├── CustomerApplication.java ← entry point — JVM starts here (main method)
│       ├── controller/
│       │   └── CustomerController.java
│       ├── service/
│       │   └── CustomerService.java
│       ├── repository/
│       │   └── CustomerRepository.java
│       └── entity/
│           └── Customer.java        ← becomes a .class — loaded by Class Loader
│                                       metadata stored in Metaspace
│                                       instances live on the Heap
│
├── src/main/resources/
│   └── application.yml              ← NOT compiled — read by JVM at runtime
│                                       plain text, loaded via ClassLoader resource stream
│
├── src/test/java/                   ← compiled separately by JDK for testing only
│   └── CustomerServiceTest.java        not included in final .jar
│
├── pom.xml                          ← Maven config — tells JDK how to compile,
│                                       which dependencies to include in the .jar
│
└── target/                          ← created by Maven after compilation
    ├── classes/                     ← all your compiled .class files live here
    │   └── com/example/
    │       ├── CustomerApplication.class
    │       └── ...
    └── app.jar                      ← fat jar: your .class files + all dependency
                                        .class files zipped together
                                        this is what runs on the server
```

### What lives where in memory when the app runs

```
JVM Memory
├── Metaspace
│   ├── Customer class definition (fields, method signatures)
│   ├── CustomerService class definition
│   ├── Spring's own class definitions
│   └── All @Entity, @Service, @Controller metadata
│
├── Heap
│   ├── Customer instances (new Customer() calls)
│   ├── Spring's singleton beans (one CustomerService object)
│   ├── HTTP request/response objects
│   └── JPA entity objects fetched from DB
│
└── Stack (per thread — one thread per HTTP request in Spring MVC)
    ├── Local variables inside controller methods
    ├── Local variables inside service methods
    └── Method call chain frames
```

---

## Key Versions to Know

| Version | Key feature                                               |
| ------- | --------------------------------------------------------- |
| Java 8  | Lambdas, Stream API, Optional — your assignment uses this |
| Java 11 | LTS, JRE merged into JDK, `var` for local variables       |
| Java 17 | LTS, Records, Sealed classes — most common today          |
| Java 21 | LTS, Virtual threads (huge concurrency improvement)       |

> Your assignment specifies **Java 8**. This means no `var`, no records. You must use full type declarations and traditional syntax. Lambdas and Streams are fine — they were added in Java 8.

---

## Quick Reference — The Four Terms

| Term    | Full name                | Role                            | Who uses it           |
| ------- | ------------------------ | ------------------------------- | --------------------- |
| **JDK** | Java Development Kit     | Compile + run                   | Developers            |
| **JRE** | Java Runtime Environment | Run only                        | Servers (pre-Java 11) |
| **JVM** | Java Virtual Machine     | Execute bytecode, manage memory | Everyone (invisible)  |
| **JIT** | Just-In-Time Compiler    | Optimise hot code at runtime    | Everyone (invisible)  |
