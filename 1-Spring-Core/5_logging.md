# 26 · Logging & SLF4J

> `@Slf4j` appears in the Lombok note but what's behind it — log levels, configuration,
> what to log and what not to — is never explained. This note covers all of it.

---

## Why Logging Matters

`System.out.println` has no level, no timestamp, no class context, and cannot be turned
off without changing code. In production you need to:

- Know **when** something happened (timestamp)
- Know **where** it came from (class name)
- Control **how much** to log without recompiling (levels)
- Write logs to a **file** alongside the console
- Turn off **debug noise** in production
- Keep **sensitive data** out of logs

A logging framework gives you all of this.

---

## The Stack — SLF4J + Logback

Spring Boot uses two components together:

```
Your code
    ↓
SLF4J (Simple Logging Facade for Java)   ← the API you code against
    ↓
Logback                                   ← the actual implementation
```

**SLF4J** is just an interface — a logging API. Your code only calls SLF4J methods.
**Logback** is the engine that does the actual writing. Spring Boot auto-configures it.

This separation means you can swap Logback for Log4j2 without changing any of your code —
just swap the implementation dependency.

---

## Getting a Logger — @Slf4j vs Manual

```java
// Option 1 — Lombok @Slf4j (preferred)
@Slf4j
@Service
public class CustomerService {
    // Lombok generates this field automatically:
    // private static final Logger log = LoggerFactory.getLogger(CustomerService.class);

    public void process() {
        log.info("Processing customer");
    }
}

// Option 2 — Manual declaration (no Lombok)
@Service
public class CustomerService {
    private static final Logger log = LoggerFactory.getLogger(CustomerService.class);
}
```

Always use `@Slf4j` — it is shorter and less error-prone (no chance of accidentally
putting the wrong class in `getLogger(...)`).

---

## Log Levels — Most to Least Verbose

```
TRACE  ←── most verbose, every detail
DEBUG  ←── development detail, method entry/exit, variable values
INFO   ←── significant events, application milestones
WARN   ←── something unexpected but recoverable
ERROR  ←── failure, something went wrong
OFF    ←── nothing logged
```

```java
log.trace("Entering findById with id={}", id);
log.debug("Query returned {} results", results.size());
log.info("Customer created successfully: id={}, nic={}", customer.getId(), customer.getNicNumber());
log.warn("Customer not found for id={}, returning empty", id);
log.error("Failed to send welcome email to {}", customer.getEmail(), exception);
```

When you set the log level to `INFO`, only `INFO`, `WARN`, and `ERROR` messages are written.
`DEBUG` and `TRACE` are silently discarded. This is how you suppress noise in production.

---

## Parameterised Logging — Always Use {} Placeholders

```java
// BAD — string concatenation happens even if this level is disabled
log.debug("Processing customer: " + customer.toString());  // toString() always called

// GOOD — {} placeholders are lazy — only evaluated if the level is active
log.debug("Processing customer: {}", customer);  // toString() only called if DEBUG is on
```

The `{}` syntax is the SLF4J placeholder. Pass values as additional arguments. SLF4J
substitutes them in order. This avoids unnecessary string building when the log level
would discard the message anyway.

```java
// Multiple placeholders
log.info("Import job {} completed — success: {}, failed: {}", jobId, successCount, errorCount);

// Exception — always pass the Throwable as the LAST argument (no placeholder needed)
log.error("Failed to process customer id={}", id, exception);
// This logs the message AND the full stack trace of the exception
```

---

## Configuration in application.yml

```yaml
logging:
  level:
    root: INFO                              # default level for everything

    # Per-package levels — override the root level for specific packages
    com.example.app: DEBUG                  # your entire application
    com.example.app.service: DEBUG          # just the service layer
    com.example.app.repository: DEBUG       # just the repository layer

    # Third-party package levels
    org.hibernate.SQL: DEBUG                # log all SQL statements Hibernate generates
    org.hibernate.type.descriptor.sql: TRACE # log SQL bind parameter values
    org.springframework.web: DEBUG          # log Spring MVC request mapping details
    org.springframework.security: DEBUG     # log Spring Security decisions

  # Log output format
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"

  # Write logs to a file (in addition to console)
  file:
    name: logs/application.log
```

### Profile-specific logging — the standard pattern

```yaml
# application.yml — shared base
logging:
  level:
    root: INFO
    com.example.app: INFO
```

```yaml
# application-dev.yml — verbose for local development
logging:
  level:
    root: INFO
    com.example.app: DEBUG
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql: TRACE
```

```yaml
# application-prod.yml — quiet in production
logging:
  level:
    root: WARN
    com.example.app: INFO
```

In dev you see every SQL query. In prod you only see warnings and errors.

---

## What to Log — and When

### INFO — application milestones

```java
// Application startup events
log.info("Bulk import started — jobId={}", jobId);
log.info("Import completed — jobId={}, success={}, failed={}", jobId, successCount, failCount);

// Significant business events
log.info("Customer created — id={}, nic={}", customer.getId(), customer.getNicNumber());
log.info("File received — name={}, size={}KB", filename, sizeKb);
```

### WARN — unexpected but handled situations

```java
// Expected failures — the domain exception is thrown but processing continues
log.warn("Customer not found — id={}", id);
log.warn("Duplicate NIC rejected — nic={}", nic);
log.warn("Import row skipped — row={}, reason={}", rowNumber, reason);
```

### ERROR — failures that should not happen

```java
// Always include the exception object as the last argument
log.error("Unexpected error processing import job={}", jobId, exception);
log.error("Database connection failed", exception);
```

### DEBUG — development-time detail

```java
log.debug("findById called with id={}", id);
log.debug("Mapping entity to DTO: {}", customer);
```

---

## What NOT to Log

```java
// NEVER log sensitive data — even at DEBUG level
log.debug("Creating customer with NIC: {}", dto.getNicNumber());   // BAD
log.info("User authenticated: password={}", password);              // BAD — never
log.debug("Request headers: {}", request.getHeaders());             // BAD — may contain tokens

// SAFE alternatives
log.debug("Creating customer — name={}", dto.getName());            // name is fine
log.info("User authenticated: username={}", username);              // no password
log.debug("Incoming {} request to {}", method, uri);                // no headers
```

Sensitive fields to never log:
- Passwords, PINs, security questions
- NIC numbers, passport numbers (in high-security contexts)
- Full credit card numbers
- JWT tokens, API keys, session IDs
- Personal email addresses (depending on privacy requirements)

---

## Logging in Different Layers

```java
// Controller — log incoming requests at DEBUG, do not log business data
@Slf4j
@RestController
public class CustomerController {

    @PostMapping
    public ResponseEntity<ApiResponse<CustomerDTO>> create(@RequestBody @Valid CustomerCreateDTO dto) {
        log.debug("POST /api/customers received");
        CustomerDTO result = customerService.create(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(ApiResponse.success(result));
    }
}

// Service — log significant business events at INFO, failures at WARN/ERROR
@Slf4j
@Service
public class CustomerService {

    @Transactional
    public CustomerDTO create(CustomerCreateDTO dto) {
        if (customerRepository.existsByNicNumber(dto.getNicNumber())) {
            log.warn("Duplicate NIC rejected — nic={}", dto.getNicNumber());
            throw new DuplicateNicException(dto.getNicNumber());
        }
        Customer customer = toEntity(dto);
        customerRepository.save(customer);
        log.info("Customer created — id={}", customer.getId());
        return customerMapper.toDTO(customer);
    }
}

// Global exception handler — the right place to log exceptions
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ApplicationException.class)
    public ResponseEntity<ApiResponse<Void>> handleApplicationException(ApplicationException ex) {
        log.warn("Application exception: {}", ex.getMessage());
        return ResponseEntity.status(ex.getStatus()).body(ApiResponse.error(ex.getMessage()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleGeneric(Exception ex) {
        log.error("Unexpected exception", ex);  // full stack trace goes to log
        return ResponseEntity.status(500).body(ApiResponse.error("An unexpected error occurred"));
    }
}
```

Log exceptions in the global handler — not in services or controllers. If you log at
every layer, the same error appears multiple times in the log.

---

## Reading Log Output

```
2024-01-15 10:30:45.123  INFO 12345 --- [nio-8080-exec-1] c.e.a.service.CustomerService : Customer created — id=42
│                        │    │     │    │                               │
│                        │    │     │    └─ logger name (class)          └─ message
│                        │    │     └─ thread name
│                        │    └─ process ID
│                        └─ log level
└─ timestamp
```

`[nio-8080-exec-1]` is Tomcat's thread pool naming pattern — `exec-1` means the first
HTTP request thread. This tells you which request produced the log line.

---

## Quick Reference

| Level | Use for | Visible at |
|---|---|---|
| `TRACE` | Method-level detail, loop iterations | TRACE only |
| `DEBUG` | Dev-time variable values, flow tracing | DEBUG, TRACE |
| `INFO` | Business events, job start/end | INFO, WARN, ERROR |
| `WARN` | Handled failures, skipped rows, not-found | WARN, ERROR |
| `ERROR` | Unexpected failures — always include exception | ERROR only |
