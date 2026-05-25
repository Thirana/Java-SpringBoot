# 08 · Spring Core — ApplicationContext & Bean Lifecycle

---

## ApplicationContext — The IoC Container

The `ApplicationContext` is Spring's IoC container. It is the central object that:

- Holds all beans (the objects Spring manages)
- Wires dependencies between beans
- Manages bean lifecycles (creation → initialisation → use → destruction)
- Provides access to beans by type or name

When a Spring Boot application starts, one `ApplicationContext` is created and lives
for the entire lifetime of the application.

```java
// Spring Boot creates and manages the context automatically
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(Application.class, args);

        // You can pull beans out manually — but you rarely do this in practice
        CustomerService service = context.getBean(CustomerService.class);
    }
}
```

In practice, you never interact with `ApplicationContext` directly. Spring injects
dependencies automatically. The above is just to show what's happening under the hood.

---

## What Is a Bean?

A bean is simply **any object that Spring creates and manages**. That's all it is.

If Spring created the object and registered it in the container, it is a bean.
If you created it with `new`, it is not a bean — Spring knows nothing about it
and cannot inject it anywhere.

```java
// Bean — Spring created it, manages it, can inject it
@Service
public class CustomerService { ... }

// Not a bean — you created it, Spring doesn't know about it
CustomerService service = new CustomerService();
```

---

## Bean Scope — How Many Instances?

Scope defines how many instances of a bean Spring creates and when.

### Singleton — default scope

One instance is created and shared everywhere. Every class that injects this bean
gets the exact same object.

```java
@Service  // singleton by default
public class CustomerService { ... }
```

```
First injection:   CustomerController → gets  instance #1
Second injection:  OrderController   → gets  instance #1  ← same object
```

Singleton is the right choice for stateless beans (services, repositories).
Since they hold no per-request state, sharing one instance is safe and efficient.

### Prototype

A new instance is created every time the bean is requested.

```java
@Component
@Scope("prototype")
public class ReportGenerator { ... }
// Every injection gets a fresh ReportGenerator object
```

### Web-aware scopes (Spring MVC only)

```java
@Scope("request")   // new instance per HTTP request
@Scope("session")   // new instance per HTTP session
```

In most Spring Boot applications, the vast majority of beans are singleton.
Prototype and web scopes are used in specific situations.

---

## Bean Lifecycle — From Birth to Destruction

Spring manages the complete lifecycle of every bean it creates.

```
1. Instantiation       Spring calls the constructor — object is created
        ↓
2. Dependency Injection Spring injects all required dependencies
        ↓
3. Post-Initialisation @PostConstruct method runs — custom setup logic
        ↓
4. In Use               Bean is ready — handles requests, processes data
        ↓
5. Pre-Destruction     @PreDestroy method runs — cleanup logic
        ↓
6. Destruction         Bean is removed from container — object is garbage collected
```

### @PostConstruct — run logic after the bean is fully wired

```java
@Service
public class CacheService {

    private final ProductRepository productRepository;
    private Map<Long, Product> cache;

    public CacheService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    @PostConstruct
    public void init() {
        // Called AFTER constructor AND after dependency injection
        // productRepository is guaranteed to be injected here
        // Safe to use dependencies here — they are available
        this.cache = productRepository.findAll()
            .stream()
            .collect(Collectors.toMap(Product::getId, p -> p));
    }
}
```

This is the correct place to run initialisation logic that depends on injected beans.
If you tried to do this in the constructor, the injected fields might not be set yet
(in field injection scenarios).

### @PreDestroy — run cleanup before the bean is destroyed

```java
@Service
public class ConnectionPoolService {

    private ConnectionPool pool;

    @PostConstruct
    public void init() {
        this.pool = new ConnectionPool();
    }

    @PreDestroy
    public void cleanup() {
        // Called before Spring shuts down
        // Close connections, flush buffers, release resources
        pool.closeAll();
    }
}
```

`@PreDestroy` runs when:

- The application is shut down gracefully
- The `ApplicationContext` is closed programmatically

It does NOT run if the JVM is killed forcefully (e.g. `kill -9`).

---

## BeanFactory vs ApplicationContext

`BeanFactory` is the most basic container — it creates and manages beans.
`ApplicationContext` extends `BeanFactory` and adds more features.

| Feature                              | BeanFactory | ApplicationContext |
| ------------------------------------ | ----------- | ------------------ |
| Bean creation & DI                   | ✅          | ✅                 |
| Lifecycle callbacks (@PostConstruct) | ❌          | ✅                 |
| Event publishing                     | ❌          | ✅                 |
| Internationalisation (i18n)          | ❌          | ✅                 |
| AOP integration                      | ❌          | ✅                 |
| Auto-configuration                   | ❌          | ✅                 |

In Spring Boot, you always use `ApplicationContext`. `BeanFactory` exists for very
constrained environments (embedded devices etc.) where memory is extremely limited.

---

## ApplicationContext Implementations

Spring has different `ApplicationContext` implementations for different scenarios.
Spring Boot auto-selects the right one.

```
AnnotationConfigApplicationContext      ← standalone apps (no web server)
AnnotationConfigServletWebServerApplicationContext  ← web apps (default in Spring Boot MVC)
AnnotationConfigReactiveWebServerApplicationContext ← reactive apps (Spring WebFlux)
```

When you run a Spring Boot web application, it automatically uses the servlet web
server variant, which also starts an embedded Tomcat server. You never have to choose
or configure this — Boot handles it.

---

## ApplicationContext Events

The context publishes events at key moments during the application lifecycle.
You can listen to these events to run logic at specific startup/shutdown phases.

```java
@Component
public class StartupListener {

    @EventListener(ApplicationReadyEvent.class)
    public void onApplicationReady() {
        // Fires after the context is fully started and ready to serve requests
        // Good place for: loading master data, warming up caches, logging startup info
        System.out.println("Application is ready!");
    }

    @EventListener(ContextClosedEvent.class)
    public void onShutdown() {
        // Fires when the context is closing
        System.out.println("Application is shutting down...");
    }
}
```

Common lifecycle events in order:

```
ApplicationStartingEvent       → very early, context not created yet
ApplicationEnvironmentPreparedEvent → environment/properties are loaded
ApplicationContextInitializedEvent  → context created, beans not loaded yet
ApplicationPreparedEvent       → beans loaded, context not refreshed
ApplicationStartedEvent        → context refreshed, app started, runners not called
ApplicationReadyEvent          → fully started, ready to handle requests ← most useful
ApplicationFailedEvent         → startup failed
```

---

## Lazy Initialisation — Defer Bean Creation

By default, all singleton beans are created at startup. Lazy initialisation delays
creation until the bean is first needed.

```java
// On a single bean
@Service
@Lazy
public class HeavyReportService { ... }  // not created until first use

// Globally in application.yml — delay ALL beans
spring:
  main:
    lazy-initialization: true
```

Trade-offs of lazy initialisation:

- Faster startup time — beans are not all created upfront
- First request that needs a lazy bean is slower — it triggers creation
- Wiring errors are discovered at runtime, not at startup (config mistakes surface later)

Generally not recommended for production unless startup time is a serious constraint.
