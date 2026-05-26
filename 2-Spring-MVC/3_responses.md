# 12 · Responses & ResponseEntity

---

## How Spring Returns a Response

When a controller method returns a value, Spring needs to turn it into an HTTP response.
There are two ways to do this.

### Returning a plain object

Spring serialises the object to JSON and uses 200 OK as the status code automatically.

```java
@GetMapping("/{id}")
public CustomerDTO getById(@PathVariable Long id) {
    return customerService.findById(id);
    // HTTP 200 OK
    // Body: { "id": 1, "name": "John", ... }
}
```

Simple and clean but you have no control over the status code or response headers.

### Returning ResponseEntity

`ResponseEntity` wraps the response body and lets you control the status code,
headers, and body explicitly.

```java
@GetMapping("/{id}")
public ResponseEntity<CustomerDTO> getById(@PathVariable Long id) {
    CustomerDTO dto = customerService.findById(id);
    return ResponseEntity.ok(dto);
    // HTTP 200 OK
    // Body: { "id": 1, "name": "John", ... }
}
```

`ResponseEntity<T>` is generic — `T` is the type of the response body.
Use `ResponseEntity<Void>` when there is no body (DELETE endpoints).

---

## Building a ResponseEntity

Spring provides a fluent builder API for constructing responses.

```java
// 200 OK with body
ResponseEntity.ok(dto)
ResponseEntity.ok().body(dto)

// 201 Created with body
ResponseEntity.status(HttpStatus.CREATED).body(dto)
ResponseEntity.created(URI.create("/api/customers/" + id)).body(dto)

// 204 No Content — no body
ResponseEntity.noContent().build()

// 400 Bad Request
ResponseEntity.badRequest().body(errorResponse)

// 404 Not Found
ResponseEntity.notFound().build()
ResponseEntity.status(HttpStatus.NOT_FOUND).body(errorResponse)

// Custom status code
ResponseEntity.status(422).body(errorResponse)
ResponseEntity.status(HttpStatus.UNPROCESSABLE_ENTITY).body(errorResponse)
```

---

## Adding Response Headers

```java
@PostMapping
public ResponseEntity<CustomerDTO> create(@RequestBody @Valid CustomerCreateDTO dto) {
    CustomerDTO created = customerService.create(dto);

    HttpHeaders headers = new HttpHeaders();
    headers.add("X-Customer-Id", created.getId().toString());
    headers.add("Location", "/api/customers/" + created.getId());

    return ResponseEntity
            .status(HttpStatus.CREATED)
            .headers(headers)
            .body(created);
}
```

---

## HTTP Status Codes — Which to Use When

### 2xx — Success

| Code | Name       | When to use                                       |
| ---- | ---------- | ------------------------------------------------- |
| 200  | OK         | Successful GET, PUT, PATCH                        |
| 201  | Created    | Successful POST that created a resource           |
| 204  | No Content | Successful DELETE or action with no response body |

### 4xx — Client Errors

| Code | Name                 | When to use                                              |
| ---- | -------------------- | -------------------------------------------------------- |
| 400  | Bad Request          | Malformed request, validation failure                    |
| 401  | Unauthorised         | Not authenticated — no or invalid credentials            |
| 403  | Forbidden            | Authenticated but not allowed to do this                 |
| 404  | Not Found            | Resource does not exist                                  |
| 409  | Conflict             | Resource already exists (duplicate NIC, duplicate email) |
| 422  | Unprocessable Entity | Request is well-formed but semantically invalid          |

### 5xx — Server Errors

| Code | Name                  | When to use                                  |
| ---- | --------------------- | -------------------------------------------- |
| 500  | Internal Server Error | Unexpected server-side failure               |
| 503  | Service Unavailable   | Server temporarily unable to handle requests |

The most important distinction:

- 4xx means the client did something wrong — they should fix the request
- 5xx means the server failed — the client can retry

---

## Consistent API Response Structure

Returning raw objects works but gives inconsistent shapes across endpoints.
A better practice is wrapping all responses in a consistent envelope.

```java
// Inconsistent — different shape per endpoint
GET /api/customers/1   → { "id": 1, "name": "John" }
GET /api/customers      → [ { "id": 1 }, { "id": 2 } ]
POST /api/customers    → { "id": 3, "name": "Jane" }
// Error case has a completely different shape
GET /api/customers/99  → { "timestamp": "...", "status": 404, "message": "..." }
```

```java
// Consistent — every response has the same envelope
{
    "success": true,
    "data": { "id": 1, "name": "John" },
    "message": null,
    "timestamp": "2024-01-15T10:30:00"
}

// Error response — same shape
{
    "success": false,
    "data": null,
    "message": "Customer not found with id: 99",
    "timestamp": "2024-01-15T10:30:00"
}
```

### Implementing an API response wrapper

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class ApiResponse<T> {

    private boolean success;
    private T data;
    private String message;
    private LocalDateTime timestamp;

    // Static factory methods for convenience
    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(true, data, null, LocalDateTime.now());
    }

    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, null, message, LocalDateTime.now());
    }

    // Used by validation error handlers — data holds the field error map
    public static <T> ApiResponse<T> error(String message, T data) {
        return new ApiResponse<>(false, data, message, LocalDateTime.now());
    }
}
```

```java
@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<CustomerDTO>> getById(@PathVariable Long id) {
        CustomerDTO dto = customerService.findById(id);
        return ResponseEntity.ok(ApiResponse.success(dto));
    }

    @PostMapping
    public ResponseEntity<ApiResponse<CustomerDTO>> create(
            @RequestBody @Valid CustomerCreateDTO dto) {
        CustomerDTO created = customerService.create(dto);
        return ResponseEntity
                .status(HttpStatus.CREATED)
                .body(ApiResponse.success(created));
    }
}
```

---

## Paginated Responses

For list endpoints returning large datasets, pagination is essential.
Spring Data provides `Page<T>` which contains the data plus pagination metadata.

```java
// Page response wrapper
@Data
@AllArgsConstructor
@NoArgsConstructor
public class PageResponse<T> {
    private List<T> content;
    private int page;
    private int size;
    private long totalElements;
    private int totalPages;
    private boolean last;

    // Build from Spring's Page object
    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(
            page.getContent(),
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isLast()
        );
    }
}
```

```java
@GetMapping
public ResponseEntity<ApiResponse<PageResponse<CustomerSummaryDTO>>> getAll(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size) {

    Page<CustomerSummaryDTO> result = customerService.findAll(page, size);
    return ResponseEntity.ok(ApiResponse.success(PageResponse.from(result)));
}
```

Response shape:

```json
{
    "success": true,
    "data": {
        "content": [ ... ],
        "page": 0,
        "size": 10,
        "totalElements": 150,
        "totalPages": 15,
        "last": false
    },
    "message": null,
    "timestamp": "2024-01-15T10:30:00"
}
```

---

## ResponseEntity vs Plain Return — When to Use Which

| Situation                                    | Use                     |
| -------------------------------------------- | ----------------------- |
| Simple read endpoint, always 200             | Plain return is fine    |
| Need to return 201 on create                 | `ResponseEntity`        |
| Need to return 204 on delete                 | `ResponseEntity`        |
| Need to add custom headers                   | `ResponseEntity`        |
| Error responses in `@RestControllerAdvice`   | `ResponseEntity`        |
| Want consistent control across all endpoints | `ResponseEntity` always |

In practice, most teams standardise on always using `ResponseEntity` in controllers
for consistency — even for simple reads. It makes the intent of every endpoint explicit.
