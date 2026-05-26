# 25 · Java — Exception Hierarchy

> The exception handling pattern in your Spring Boot code (custom RuntimeExceptions,
> @RestControllerAdvice) is built on Java's exception model. This note explains the
> full hierarchy so that model makes complete sense.

---

## The Hierarchy

Every exception and error in Java is a subclass of `Throwable`.

```
Throwable
├── Error                          ← serious JVM problems — do not catch
│   ├── OutOfMemoryError
│   ├── StackOverflowError
│   └── AssertionError
│
└── Exception                      ← problems your code should handle
    ├── IOException                 ← checked
    ├── SQLException                ← checked
    ├── ParseException              ← checked
    │
    └── RuntimeException            ← unchecked
        ├── NullPointerException
        ├── IllegalArgumentException
        ├── IllegalStateException
        ├── IndexOutOfBoundsException
        ├── ClassCastException
        ├── ArithmeticException
        └── (your custom exceptions extend here)
```

**What is an Exception?**
An exception is something that went wrong in your code that your program can potentially recover from — like a file not being found, a database connection failing, or invalid input from the user. The idea is that you can catch it, handle it, and keep the app running.

**What is an Error?**
An error is a serious problem at the JVM level that your application generally cannot recover from — like running out of memory or the call stack overflowing. These are not bugs in your logic; they mean the environment itself is broken. You should not try to catch and recover from these.

The most important split is **checked vs unchecked**.

---

## Checked Exceptions

Checked exceptions are **enforced by the compiler**. If a method throws one, every caller must either catch it or declare it with `throws`.

**What does "enforced by the compiler" mean?**
It means the Java compiler will refuse to build your project if you call a method that can throw a checked exception without handling it. This check happens before the program even runs — at compile time. The compiler is essentially forcing you to say "I know this can fail, and here is what I'll do about it."

**What does "catching" mean?**
Catching means you wrap the risky code in a `try-catch` block and handle the problem right there — you decide what to do when it goes wrong (log it, return a default, retry, etc.). The exception stops there and your code continues.

**What does "declaring with `throws`" mean?**
Declaring means you're saying "I'm not going to handle this here — I'm passing the responsibility up to whoever called me." You add `throws IOException` to your method signature. The caller then has to deal with it instead. You're forwarding the problem up the call chain.

---

**Example — reading a file from disk:**

Imagine you have a method that reads a file. Opening a file can fail — the file might not exist, you might not have permission, the disk might be broken. Java marks this as a checked exception (`IOException`) because it's a realistic failure you should think about.

```java
// Step 1 — this is what the Java library method looks like internally.
// It declares "throws IOException" to warn you that this can fail.
public FileInputStream(String filePath) throws IOException { ... }
```

```java
// Step 2 — if you just call it without handling, the code won't compile.
public void readFile(String path) {
    FileInputStream fis = new FileInputStream(path);
    //                    ^^^^^^^^^^^^^^^^^^^^^^^^^^
    // COMPILE ERROR: Unhandled exception: java.io.IOException
    // The compiler stops you here and says: "you need to deal with this"
}
```

```java
// Step 3a — Option 1: catch it here and handle it yourself.
// You decide what to do when the file can't be opened.
public void readFile(String path) {
    try {
        FileInputStream fis = new FileInputStream(path);
        // read the file...
    } catch (IOException e) {
        // you handle it — log it, show an error message, use a default file, etc.
        log.error("Could not open file: " + path, e);
    }
}
```

```java
// Step 3b — Option 2: declare throws and pass the problem to your caller.
// You're saying "I won't handle this — whoever calls me must deal with it."
public void readFile(String path) throws IOException {
    FileInputStream fis = new FileInputStream(path);  // compiles fine now
    // read the file...
}

// Now the CALLER of readFile() must handle it:
public void processReport() {
    try {
        readFile("report.csv");
    } catch (IOException e) {
        log.error("Report processing failed", e);
    }
}
```

Checked exceptions signal conditions that a **reasonable caller can recover from** — file not found, network timeout, malformed input.

---

## Unchecked Exceptions (RuntimeException)

Unchecked exceptions are **not enforced by the compiler**. You can throw and catch them
without any `throws` declaration. They represent programming errors or unrecoverable
conditions.

```java
// No compile error — unchecked exceptions can be thrown anywhere
public Customer findById(Long id) {
    if (id == null) {
        throw new IllegalArgumentException("ID must not be null");  // unchecked
    }
    // ...
}

// Caller does not need to catch it — but can if needed
customerService.findById(null);  // throws IllegalArgumentException at runtime
```

Common unchecked exceptions:

```java
NullPointerException       // accessing a method/field on null
IllegalArgumentException   // bad input to a method — your code throwing this explicitly
IllegalStateException      // method called at wrong time / object in wrong state
IndexOutOfBoundsException  // list.get(100) when list has 5 elements
ClassCastException         // (String) someObject when it is not a String
ArithmeticException        // dividing by zero
UnsupportedOperationException // operation not supported (e.g. unmodifiable list)
```

---

## Why Spring Boot Uses Unchecked Exceptions

Spring Boot's exception model (as covered in note 15) uses `RuntimeException` subclasses
exclusively. Here is why:

**Checked exceptions are infectious** — every method in the call chain must either catch
or declare them. In a multi-layer app (controller → service → repository), a checked
exception from the repository forces every layer above to declare `throws`, polluting
every method signature with exception declarations that belong to a lower layer.

```java
// With checked exceptions — propagates through every layer
public CustomerDTO findById(Long id) throws CustomerNotFoundException {  // pollutes service
    ...
}
public ResponseEntity<CustomerDTO> getById(Long id) throws CustomerNotFoundException { // pollutes controller
    return ResponseEntity.ok(customerService.findById(id));
}
```

```java
// With unchecked exceptions — clean method signatures
public CustomerDTO findById(Long id) {            // no throws needed
    ...
    throw new CustomerNotFoundException(id);       // unchecked — propagates freely
}
public ResponseEntity<CustomerDTO> getById(Long id) {   // no throws needed
    return ResponseEntity.ok(customerService.findById(id));
}
// @RestControllerAdvice catches it centrally
```

Unchecked exceptions propagate up the call stack naturally until the
`@RestControllerAdvice` catches them and returns an appropriate HTTP response.

---

## Error — Do Not Catch

`Error` represents serious JVM-level failures. You should almost never catch these —
the JVM is in an unrecoverable state and any attempt to continue is dangerous.

```java
// BAD — do not do this
try {
    // ...
} catch (OutOfMemoryError e) {
    // heap is exhausted — cannot safely run any more code
}

// Only catch Exception or specific subclasses
try {
    // ...
} catch (Exception e) {
    // handles all exceptions but NOT Errors — correct
}
```

---

## try-catch-finally

```java
try {
    // code that might throw
    Customer customer = customerRepository.findById(id).orElseThrow();
    emailService.send(customer.getEmail());

} catch (CustomerNotFoundException e) {
    // handle specific exception
    log.warn("Customer not found: {}", id);
    throw e;   // rethrow — let the global handler deal with it

} catch (MailException e) {
    // handle another specific exception
    log.error("Email delivery failed", e);

} catch (Exception e) {
    // fallback for anything unexpected
    log.error("Unexpected error", e);
    throw new RuntimeException("Processing failed", e);  // wrap and rethrow

} finally {
    // always runs — even if exception was thrown or caught
    // use for cleanup: closing connections, releasing resources
    log.info("Processing attempt completed for customer {}", id);
}
```

`finally` always runs. Use it for cleanup that must happen regardless of success or failure.
For resource management, `try-with-resources` is cleaner.

---

## try-with-resources — Automatic Cleanup

When a resource implements `AutoCloseable` (InputStream, Connection, Workbook, etc.),
`try-with-resources` closes it automatically when the block exits — even if an exception
is thrown.

```java
// Without try-with-resources — manual cleanup, easy to forget
InputStream is = null;
try {
    is = file.getInputStream();
    // process stream
} catch (IOException e) {
    throw new InvalidFileException("Cannot read file");
} finally {
    if (is != null) {
        try { is.close(); } catch (IOException ignored) {}
    }
}
```

```java
// With try-with-resources — clean, automatic, correct
try (InputStream is = file.getInputStream()) {
    // process stream
    // is.close() is called automatically when this block exits
} catch (IOException e) {
    throw new InvalidFileException("Cannot read file");
}
```

Multiple resources — closed in reverse order:

```java
try (InputStream is = file.getInputStream();
     Workbook workbook = StreamingReader.builder().open(is)) {
    // both are closed automatically when block exits
    // workbook is closed first, then is
}
```

You saw this in the bulk import note. Now you know why it is written that way.

---

## Multi-catch — One Handler for Multiple Types

```java
// Instead of separate catch blocks for the same handling logic
try {
    process();
} catch (IOException | SQLException e) {
    // handles either IOException or SQLException
    log.error("Data access error", e);
    throw new ApplicationException("Data processing failed", e);
}
```

Use multi-catch when the exception types are unrelated (no shared parent except
`Exception`) but the handling logic is identical.

---

## Creating Custom Exceptions

### Simple unchecked exception

```java
public class CustomerNotFoundException extends RuntimeException {

    public CustomerNotFoundException(Long id) {
        super("Customer not found with id: " + id);
    }
}
```

### Exception with an HTTP status (your pattern from note 15)

```java
public class ApplicationException extends RuntimeException {

    private final HttpStatus status;

    public ApplicationException(String message, HttpStatus status) {
        super(message);
        this.status = status;
    }

    // Wrapping an existing cause
    public ApplicationException(String message, HttpStatus status, Throwable cause) {
        super(message, cause);
        this.status = status;
    }

    public HttpStatus getStatus() {
        return status;
    }
}

public class CustomerNotFoundException extends ApplicationException {
    public CustomerNotFoundException(Long id) {
        super("Customer not found with id: " + id, HttpStatus.NOT_FOUND);
    }
}

public class DuplicateNicException extends ApplicationException {
    public DuplicateNicException(String nic) {
        super("Customer with NIC " + nic + " already exists", HttpStatus.CONFLICT);
    }
}
```

### Always include the cause when wrapping

```java
try {
    // some operation
} catch (IOException e) {
    // BAD — original cause is lost, hard to debug
    throw new ApplicationException("File processing failed", HttpStatus.BAD_REQUEST);

    // GOOD — original cause is preserved in the stack trace
    throw new ApplicationException("File processing failed", HttpStatus.BAD_REQUEST, e);
}
```

The cause (`e`) is stored and will appear in the stack trace when the exception is logged.
Without it, you lose the original context for why the failure occurred.

---

## Exception Handling Rules

```
Rule 1: Throw specific, catch specific
  throw CustomerNotFoundException (not RuntimeException)
  catch CustomerNotFoundException (not Exception, unless it is the fallback)

Rule 2: Do not swallow exceptions silently
  catch (Exception e) { }          // BAD — exception disappears
  catch (Exception e) { log.error("...", e); throw e; }  // GOOD

Rule 3: Preserve the cause when wrapping
  throw new AppException("msg", status, originalException)

Rule 4: Log at the right level
  Expected domain exceptions (not found, duplicate) → log.warn
  Unexpected failures                               → log.error with full stack trace

Rule 5: Do not catch Error
  Catching OutOfMemoryError, StackOverflowError is almost always wrong

Rule 6: Use RuntimeException in Spring Boot services
  Checked exceptions pollute every method signature in the call chain
  Let @RestControllerAdvice handle them centrally
```

---

## Common Exceptions You Will Encounter

| Exception | When it occurs | Typical fix |
|---|---|---|
| `NullPointerException` | Calling a method on a null reference | Check for null before use or use `Optional` |
| `LazyInitializationException` | Accessing a lazy collection outside a transaction | Access within `@Transactional`, use JOIN FETCH |
| `OptimisticLockException` | Two transactions modified the same record | Return 409 Conflict, ask client to retry |
| `DataIntegrityViolationException` | DB constraint violated (duplicate unique key) | Catch and throw domain exception (DuplicateNicException) |
| `EntityNotFoundException` | `getReferenceById()` returns proxy and entity does not exist | Use `findById().orElseThrow()` instead |
| `MethodArgumentNotValidException` | Bean validation fails on `@RequestBody` | Handled by GlobalExceptionHandler |
| `HttpMessageNotReadableException` | Request body JSON is malformed | Handled by GlobalExceptionHandler |
| `ConstraintViolationException` | Bean validation fails on `@PathVariable`/`@RequestParam` | Handled by GlobalExceptionHandler |
