# 15 · Global Exception Handling

---

## The Problem With Local Exception Handling

Without a global handler, you would need try-catch blocks in every controller method.

```java
@GetMapping("/{id}")
public ResponseEntity<CustomerDTO> getById(@PathVariable Long id) {
    try {
        CustomerDTO dto = customerService.findById(id);
        return ResponseEntity.ok(dto);
    } catch (CustomerNotFoundException e) {
        return ResponseEntity.status(404).body(...);
    } catch (Exception e) {
        return ResponseEntity.status(500).body(...);
    }
}
```

This is repetitive, inconsistent, and mixes error handling concerns into every controller.
The solution is to handle exceptions in one centralised place.

---

## @RestControllerAdvice — The Global Handler

`@RestControllerAdvice` is a specialised component that intercepts exceptions thrown
from any controller across the entire application. It handles them in one place and
returns a consistent response.

```
Controller throws exception
        ↓
Spring's HandlerExceptionResolver catches it
        ↓
@RestControllerAdvice @ExceptionHandler method handles it
        ↓
Error response returned to client
```

`@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`

Just like `@RestController` vs `@Controller` — the `Rest` variant automatically
serialises the return value to JSON.

---

## Basic Structure

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(CustomerNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleNotFound(CustomerNotFoundException ex) {
        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ApiResponse.error(ex.getMessage()));
    }
}
```

`@ExceptionHandler` declares which exception type this method handles.
When that exception is thrown anywhere in the application, Spring routes it here.

---

## Handling Validation Exceptions

Bean validation throws two different exceptions depending on where validation fails.
Both need separate handlers.

### MethodArgumentNotValidException — @RequestBody validation failure

Thrown when `@Valid` on a `@RequestBody` parameter fails.
Contains a list of field errors — one per failed constraint.

```java
@ExceptionHandler(MethodArgumentNotValidException.class)
public ResponseEntity<ApiResponse<Map<String, String>>> handleValidationErrors(
        MethodArgumentNotValidException ex) {

    Map<String, String> errors = new LinkedHashMap<>();

    ex.getBindingResult()
      .getFieldErrors()
      .forEach(error -> errors.put(error.getField(), error.getDefaultMessage()));

    return ResponseEntity
            .status(HttpStatus.BAD_REQUEST)
            .body(ApiResponse.error("Validation failed", errors));
}
```

Response body:

```json
{
  "success": false,
  "message": "Validation failed",
  "data": {
    "name": "Name is mandatory",
    "nicNumber": "Invalid NIC format",
    "dateOfBirth": "Date of birth must be in the past"
  },
  "timestamp": "2024-01-15T10:30:00"
}
```

### ConstraintViolationException — @PathVariable / @RequestParam validation failure

Thrown when constraints on `@PathVariable` or `@RequestParam` fail (requires
`@Validated` on the controller class).

```java
@ExceptionHandler(ConstraintViolationException.class)
public ResponseEntity<ApiResponse<Map<String, String>>> handleConstraintViolation(
        ConstraintViolationException ex) {

    Map<String, String> errors = new LinkedHashMap<>();

    ex.getConstraintViolations()
      .forEach(violation -> {
          String field = violation.getPropertyPath().toString();
          errors.put(field, violation.getMessage());
      });

    return ResponseEntity
            .status(HttpStatus.BAD_REQUEST)
            .body(ApiResponse.error("Validation failed", errors));
}
```

---

## Handling Common Exceptions

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    // 404 — resource not found
    @ExceptionHandler(CustomerNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleNotFound(CustomerNotFoundException ex) {
        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ApiResponse.error(ex.getMessage()));
    }

    // 409 — duplicate / conflict (e.g. NIC already exists)
    @ExceptionHandler(DuplicateResourceException.class)
    public ResponseEntity<ApiResponse<Void>> handleDuplicate(DuplicateResourceException ex) {
        return ResponseEntity
                .status(HttpStatus.CONFLICT)
                .body(ApiResponse.error(ex.getMessage()));
    }

    // 400 — invalid argument passed to a service method
    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ApiResponse<Void>> handleIllegalArgument(IllegalArgumentException ex) {
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error(ex.getMessage()));
    }

    // 400 — request body is malformed JSON (unparseable)
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ResponseEntity<ApiResponse<Void>> handleUnreadableMessage(
            HttpMessageNotReadableException ex) {
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error("Malformed request body"));
    }

    // 405 — wrong HTTP method (POST to a GET endpoint)
    @ExceptionHandler(HttpRequestMethodNotSupportedException.class)
    public ResponseEntity<ApiResponse<Void>> handleMethodNotAllowed(
            HttpRequestMethodNotSupportedException ex) {
        return ResponseEntity
                .status(HttpStatus.METHOD_NOT_ALLOWED)
                .body(ApiResponse.error("HTTP method not allowed"));
    }

    // 400 — @RequestBody validation failures
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiResponse<Map<String, String>>> handleValidation(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult()
          .getFieldErrors()
          .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error("Validation failed", errors));
    }

    // 400 — @PathVariable / @RequestParam validation failures
    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ApiResponse<Map<String, String>>> handleConstraintViolation(
            ConstraintViolationException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getConstraintViolations()
          .forEach(v -> errors.put(v.getPropertyPath().toString(), v.getMessage()));
        return ResponseEntity
                .status(HttpStatus.BAD_REQUEST)
                .body(ApiResponse.error("Validation failed", errors));
    }

    // 500 — catch-all for anything unhandled
    // Always have this — prevents Spring's default error response leaking stack traces
    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleGeneric(Exception ex) {
        // Log the full exception here — do not send stack trace to client
        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("An unexpected error occurred"));
    }
}
```

---

## Exception Matching Order

When an exception is thrown, Spring picks the most specific matching handler.

```
CustomerNotFoundException thrown
        ↓
Spring checks: is there a handler for CustomerNotFoundException?  → yes → use it
                                                                   → no  ↓
Spring checks: is there a handler for RuntimeException?          → yes → use it
                                                                   → no  ↓
Spring checks: is there a handler for Exception?                 → yes → use it
```

Always have a generic `Exception` handler as the final fallback. Without it,
Spring falls back to its default error handling which returns a verbose response
with stack trace details — not something you want exposed to clients.

---

## Custom Exception Hierarchy

Define a base exception class for your application. All domain exceptions extend it.
This lets you add a fallback handler for all your custom exceptions in one place.

```java
// Base exception for all application-specific exceptions
public class ApplicationException extends RuntimeException {

    private final HttpStatus status;

    public ApplicationException(String message, HttpStatus status) {
        super(message);
        this.status = status;
    }

    public HttpStatus getStatus() {
        return status;
    }
}

// Domain exceptions extend the base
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

public class InvalidFileException extends ApplicationException {
    public InvalidFileException(String message) {
        super(message, HttpStatus.BAD_REQUEST);
    }
}
```

With a base exception, one handler covers all domain exceptions:

```java
@ExceptionHandler(ApplicationException.class)
public ResponseEntity<ApiResponse<Void>> handleApplicationException(ApplicationException ex) {
    return ResponseEntity
            .status(ex.getStatus())          // each exception carries its own status
            .body(ApiResponse.error(ex.getMessage()));
}
```

This removes the need for a separate `@ExceptionHandler` method per exception type.
You only add specific handlers when you need different response shapes (like the
validation error handler that returns a map of field errors).

---

## Logging Exceptions

Always log exceptions in the global handler — not in the service or controller.
Log at the right level: expected domain exceptions at WARN, unexpected ones at ERROR.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(ApplicationException.class)
    public ResponseEntity<ApiResponse<Void>> handleApplicationException(ApplicationException ex) {
        log.warn("Application exception: {}", ex.getMessage());
        return ResponseEntity
                .status(ex.getStatus())
                .body(ApiResponse.error(ex.getMessage()));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleGeneric(Exception ex) {
        log.error("Unexpected exception", ex);   // logs full stack trace to server log
        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("An unexpected error occurred"));
        // never expose ex.getMessage() here — internal details should not reach clients
    }
}
```

---

## Updating ApiResponse for Validation Errors

The `ApiResponse` from note 12 used a single `String` message. To support validation
error maps, add an overloaded factory method.

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class ApiResponse<T> {

    private boolean success;
    private T data;
    private String message;
    private LocalDateTime timestamp;

    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(true, data, null, LocalDateTime.now());
    }

    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, null, message, LocalDateTime.now());
    }

    // Overload for validation errors — data contains the field error map
    public static <T> ApiResponse<T> error(String message, T data) {
        return new ApiResponse<>(false, data, message, LocalDateTime.now());
    }
}
```

---

## Full Picture — How It All Connects

```
POST /api/customers
  { "name": "", "nicNumber": "INVALID" }
          ↓
DispatcherServlet receives request
          ↓
HandlerAdapter reads @RequestBody → MessageConverter deserialises JSON
          ↓
@Valid triggers Bean Validation
          ↓
Validation fails → MethodArgumentNotValidException thrown
          ↓
Controller method never runs
          ↓
GlobalExceptionHandler.handleValidation() is called
          ↓
Field errors extracted → Map built
          ↓
400 Bad Request returned with error map

Response:
{
    "success": false,
    "data": {
        "name": "Name is mandatory",
        "nicNumber": "Invalid NIC format"
    },
    "message": "Validation failed",
    "timestamp": "2024-01-15T10:30:00"
}
```
