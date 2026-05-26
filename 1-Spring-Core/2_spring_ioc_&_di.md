# 04 · Spring Core — IoC & Dependency Injection

---

## The Problem These Concepts Solve

In any application, objects need other objects to do their work.

```java
// CustomerService needs a repository to fetch data
public class CustomerService {
    private CustomerRepository repository = new CustomerRepository(); // hardcoded
}
```

This creates tight coupling — `CustomerService` is directly responsible for creating its
own dependency. This means:

- You cannot swap `CustomerRepository` for a different implementation without changing `CustomerService`
- You cannot test `CustomerService` in isolation — it always brings a real `CustomerRepository` with it
- As the app grows, managing these relationships manually becomes a tangled mess

IoC and Dependency Injection solve this by inverting who is responsible for creating and
connecting objects.

---

## Inversion of Control (IoC) — The Principle

IoC is a **design principle**, not a Spring concept. It simply means:

**Traditional control:** Your code creates and manages its dependencies.
**Inverted control:** Something external creates and manages them for you.

```
Traditional:
  CustomerService  →  creates  →  CustomerRepository

Inverted (IoC):
  IoC Container    →  creates both, then hands CustomerRepository to CustomerService
```

The "something external" in Spring is called the **IoC Container** (also called the
ApplicationContext). It takes over the job of creating objects and wiring them together.

Your code just declares what it needs. The container figures out how to provide it.

---

## Dependency Injection (DI) — The Implementation

DI is how IoC is actually implemented. Instead of an object creating its dependencies,
the dependencies are **injected into it** from outside.

Spring supports three ways to inject dependencies.

---

### 1. Constructor Injection — Recommended

Dependencies are provided through the constructor. This is the preferred approach.

```java
@Service
public class CustomerService {

    private final CustomerRepository repository;
    private final EmailService emailService;

    // Spring sees this constructor and injects matching beans automatically
    public CustomerService(CustomerRepository repository, EmailService emailService) {
        this.repository = repository;
        this.emailService = emailService;
    }
}
```

Why constructor injection is preferred:

- Dependencies are `final` — they cannot change after the object is created (immutable)
- If a required dependency is missing, the application fails at startup — not at runtime
- Easy to test — just pass mock objects through the constructor directly
- No Spring annotations needed on the constructor itself (Spring auto-detects single constructors)

---

### 2. Field Injection — Common but Not Recommended

Dependencies are injected directly into fields using `@Autowired`.

```java
@Service
public class CustomerService {

    @Autowired
    private CustomerRepository repository;  // Spring injects this directly

    @Autowired
    private EmailService emailService;
}
```

It looks cleaner but has real problems:

- Fields cannot be `final` — dependencies can theoretically be changed or null
- You cannot inject mocks in tests without a Spring context or reflection hacks
- Hidden dependencies — looking at the constructor doesn't tell you what this class needs

Field injection is very commonly seen in tutorials but constructor injection is the
correct choice for production code.

---

### 3. Setter Injection — For Optional Dependencies

Dependencies are injected through setter methods. Used when a dependency is optional
or can change after construction.

```java
@Service
public class CustomerService {

    private NotificationService notificationService;

    @Autowired(required = false)  // won't fail if no bean is found
    public void setNotificationService(NotificationService notificationService) {
        this.notificationService = notificationService;
    }
}
```

Setter injection is rare in practice. Use constructor injection by default, and setter
injection only for genuinely optional dependencies.

---

## @Autowired — How Spring Resolves Dependencies

When Spring sees `@Autowired` (or a constructor with dependencies), it looks in its
container for a matching bean and injects it.

Matching is done **by type first**, then by name if there are multiple matches.

```java
@Autowired
private CustomerRepository repository;
// Spring looks for a bean of type CustomerRepository in its container
// Finds CustomerRepository (registered via @Repository) → injects it
```

### When there are multiple beans of the same type

```java
// Two implementations of the same interface
@Repository
public class MySQLCustomerRepository implements CustomerRepository { ... }

@Repository
public class InMemoryCustomerRepository implements CustomerRepository { ... }

// Spring doesn't know which one to inject — throws NoUniqueBeanDefinitionException

// Fix 1: @Qualifier — specify exactly which bean you want
@Autowired
@Qualifier("mySQLCustomerRepository")
private CustomerRepository repository;

// Fix 2: @Primary — mark one bean as the default choice
@Primary
@Repository
public class MySQLCustomerRepository implements CustomerRepository { ... }
```

---

## @Component and Its Specialisations

For Spring to manage a class, it needs to know about it. You mark classes with stereotype
annotations, and Spring's component scan picks them up automatically at startup.

```
@Component          ← generic — Spring manages this class
    ├── @Service    ← business logic layer (semantic meaning only)
    ├── @Repository ← data access layer (also adds DB exception translation)
    └── @Controller / @RestController ← web layer
```

All four work the same way for DI purposes — they all register the class as a bean.
The different names are for **semantic clarity** so you can tell what role a class plays
just by looking at its annotation.

```java
@Repository
public class CustomerRepository { ... }   // data layer

@Service
public class CustomerService { ... }      // business layer

@RestController
public class CustomerController { ... }   // web layer
```

---

## Component Scan — How Spring Finds Your Classes

Spring doesn't scan the entire classpath. It only scans the package of your main class
and all sub-packages below it.

```java
@SpringBootApplication  // includes @ComponentScan internally
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

```
com.example.app/
├── Application.java            ← @SpringBootApplication here
├── controller/
│   └── CustomerController.java ← found ✅ (sub-package)
├── service/
│   └── CustomerService.java    ← found ✅ (sub-package)
└── repository/
    └── CustomerRepository.java ← found ✅ (sub-package)

com.other/
└── SomeClass.java              ← NOT found ❌ (different package tree)
```

This is why all your classes must live under the same root package as `Application.java`.

---

## The Full DI Flow — What Happens at Startup

```
1. Spring Boot starts
        ↓
2. @SpringBootApplication triggers component scan
        ↓
3. Spring finds all @Component / @Service / @Repository / @RestController classes
        ↓
4. Spring creates instances of all these classes (beans)
        ↓
5. Spring inspects each class for dependencies (constructor params / @Autowired)
        ↓
6. Spring injects the right beans into each other
        ↓
7. All objects are wired up — application is ready to handle requests
```

The container holds all these wired-up objects for the lifetime of the application.
When a controller receives a request, it uses the already-created, already-injected
service — Spring doesn't create new objects per request (by default).

---

## Why This Matters in Practice

```java
// Without DI — tightly coupled, untestable
public class CustomerService {
    private CustomerRepository repo = new CustomerRepository(
        new DataSource("jdbc:mariadb://...", "root", "pass")
    );
}

// With DI — loosely coupled, testable
@Service
public class CustomerService {
    private final CustomerRepository repo;

    public CustomerService(CustomerRepository repo) {
        this.repo = repo;
    }
}

// In tests — inject a mock, no real DB needed
CustomerRepository mockRepo = mock(CustomerRepository.class);
CustomerService service = new CustomerService(mockRepo);
```

The second version doesn't know or care how `CustomerRepository` is created or what DB
it connects to. That's the container's problem, not `CustomerService`'s problem.
