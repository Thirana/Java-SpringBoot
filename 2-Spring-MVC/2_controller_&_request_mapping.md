# 11 · REST Controllers & Request Mapping

---

## @Controller vs @RestController

Both mark a class as a Spring MVC controller. The difference is how the return value
is handled.

```java
@Controller
public class PageController {
    // Return value is treated as a VIEW NAME
    // Spring looks for a template file with that name (Thymeleaf, JSP etc.)
    @GetMapping("/home")
    public String home() {
        return "home";  // resolves to home.html template
    }
}
```

```java
@RestController
public class CustomerController {
    // Return value is written directly to the HTTP response body as JSON
    // Equivalent to @Controller + @ResponseBody on every method
    @GetMapping("/api/customers")
    public List<CustomerDTO> getAll() {
        return customers;  // serialised to JSON automatically
    }
}
```

`@RestController` = `@Controller` + `@ResponseBody` applied to every method.

For REST APIs you always use `@RestController`. `@Controller` is for server-side
rendered applications that return HTML views.

---

## @RequestMapping — The Base Annotation

`@RequestMapping` maps HTTP requests to controller classes or methods. It can be placed
at class level (sets a base path) and method level (sets the specific path and HTTP method).

```java
@RestController
@RequestMapping("/api/customers")   // base path for all methods in this class
public class CustomerController {

    @RequestMapping(method = RequestMethod.GET)          // GET /api/customers
    public List<CustomerDTO> getAll() { ... }

    @RequestMapping(value = "/{id}", method = RequestMethod.GET)  // GET /api/customers/{id}
    public CustomerDTO getById(@PathVariable Long id) { ... }
}
```

Writing `method = RequestMethod.GET` is verbose. Spring provides shorthand annotations
for each HTTP method.

---

## Shorthand Mapping Annotations

```java
@GetMapping("/api/customers")           // GET    — read / fetch
@PostMapping("/api/customers")          // POST   — create
@PutMapping("/api/customers/{id}")      // PUT    — full update (replace entire resource)
@PatchMapping("/api/customers/{id}")    // PATCH  — partial update (only changed fields)
@DeleteMapping("/api/customers/{id}")   // DELETE — remove
```

These are just shortcuts for `@RequestMapping` with the method pre-set.

```java
@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    @GetMapping                          // GET /api/customers
    public List<CustomerDTO> getAll() { ... }

    @GetMapping("/{id}")                 // GET /api/customers/{id}
    public CustomerDTO getById(@PathVariable Long id) { ... }

    @PostMapping                         // POST /api/customers
    public CustomerDTO create(@RequestBody CustomerCreateDTO dto) { ... }

    @PutMapping("/{id}")                 // PUT /api/customers/{id}
    public CustomerDTO update(@PathVariable Long id,
                              @RequestBody CustomerUpdateDTO dto) { ... }

    @DeleteMapping("/{id}")              // DELETE /api/customers/{id}
    public void delete(@PathVariable Long id) { ... }
}
```

---

## Extracting Data From a Request

### @PathVariable — from the URL path

```java
// URL: GET /api/customers/123
@GetMapping("/{id}")
public CustomerDTO getById(@PathVariable Long id) {
    // id = 123
}

// Multiple path variables
// URL: GET /api/customers/123/addresses/5
@GetMapping("/{customerId}/addresses/{addressId}")
public AddressDTO getAddress(@PathVariable Long customerId,
                             @PathVariable Long addressId) { ... }

// When variable name differs from parameter name
@GetMapping("/{customer-id}")
public CustomerDTO getById(@PathVariable("customer-id") Long customerId) { ... }
```

### @RequestParam — from the query string

```java
// URL: GET /api/customers?page=0&size=10&city=Colombo
@GetMapping
public List<CustomerDTO> getAll(
        @RequestParam int page,
        @RequestParam int size,
        @RequestParam String city) { ... }

// With default values — parameter becomes optional
@GetMapping
public List<CustomerDTO> getAll(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(required = false) String city) {  // city can be absent
    // if city is not in the URL, it will be null
}

// When parameter name differs from variable name
@GetMapping
public List<CustomerDTO> getAll(@RequestParam("sort-by") String sortBy) { ... }
```

### Pageable — pagination as a single parameter

Instead of declaring `page`, `size`, and `sort` as individual `@RequestParam`s, Spring MVC
can resolve a `Pageable` object directly from the request query string.

```java
// Instead of this — verbose and repetitive across every list endpoint
@GetMapping
public List<CustomerDTO> getAll(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size) { ... }

// Do this — Spring resolves Pageable from ?page=0&size=10&sort=name,asc
@GetMapping
public ResponseEntity<Page<CustomerSummaryDTO>> getAll(Pageable pageable) {
    return ResponseEntity.ok(customerService.findAll(pageable));
}
```

The client sends:
```
GET /api/customers?page=0&size=10&sort=name,asc
GET /api/customers?page=2&size=20&sort=createdAt,desc
```

Spring reads `page`, `size`, and `sort` automatically and builds the `Pageable`.
Pass it straight to your repository or service — no manual `PageRequest.of(...)` needed.

Set defaults in `application.yml` to avoid requiring the client to always pass them:

```yaml
spring:
  data:
    web:
      pageable:
        default-page-size: 10   # default if ?size= is not provided
        max-page-size: 100      # cap — client cannot request more than this
```

---

### @RequestBody — from the HTTP request body

```java
// POST /api/customers
// Request body: { "name": "John", "nicNumber": "123456V" }
@PostMapping
public CustomerDTO create(@RequestBody CustomerCreateDTO dto) {
    // Spring calls MessageConverter to deserialise JSON → CustomerCreateDTO
    // dto.getName() = "John"
    // dto.getNicNumber() = "123456V"
}
```

`@RequestBody` reads the entire request body and deserialises it.
Only one `@RequestBody` is allowed per method — there is only one request body.

Used with: POST, PUT, PATCH — not with GET or DELETE (those have no body).

### @RequestHeader — from HTTP headers

```java
@GetMapping
public List<CustomerDTO> getAll(
        @RequestHeader("Authorization") String authToken,
        @RequestHeader(value = "X-Request-ID", required = false) String requestId) {
    // read specific headers
}

// Read all headers as a Map
@GetMapping
public void inspect(@RequestHeader Map<String, String> headers) { ... }
```

### @CookieValue — from cookies

```java
@GetMapping
public String check(@CookieValue(value = "session-id", required = false) String sessionId) {
    // read a specific cookie value
}
```

---

## Combining Them Together

A method can use multiple parameter annotations at the same time.

```java
// PUT /api/customers/123?notify=true
// Request body: { "name": "Jane" }
// Header: Authorization: Bearer token123
@PutMapping("/{id}")
public CustomerDTO update(
        @PathVariable Long id,
        @RequestBody CustomerUpdateDTO dto,
        @RequestParam(defaultValue = "false") boolean notify,
        @RequestHeader("Authorization") String authToken) {

    // id      = 123
    // dto     = CustomerUpdateDTO from request body
    // notify  = true
    // authToken = "Bearer token123"
}
```

---

## Producing and Consuming Media Types

You can restrict a mapping to only handle requests with specific Content-Type
or only respond with a specific format.

```java
// Only handles requests with Content-Type: application/json
// Only returns application/json
@PostMapping(
    consumes = MediaType.APPLICATION_JSON_VALUE,
    produces = MediaType.APPLICATION_JSON_VALUE
)
public CustomerDTO create(@RequestBody CustomerCreateDTO dto) { ... }

// Accept both JSON and XML request bodies
@PostMapping(consumes = { "application/json", "application/xml" })
public CustomerDTO create(@RequestBody CustomerCreateDTO dto) { ... }
```

In practice, most Spring Boot REST APIs work with JSON only and omit these
unless there is a specific reason to restrict or support multiple formats.
Spring Boot's auto-configuration already sets JSON as the default.

---

## Mapping to HttpServletRequest / HttpServletResponse

You can access the raw HTTP request and response objects directly as method parameters.
Spring injects them automatically — no annotation needed.

```java
@GetMapping("/download")
public void download(HttpServletRequest request,
                     HttpServletResponse response) throws IOException {
    // Direct access to raw request/response
    String userAgent = request.getHeader("User-Agent");

    response.setContentType("application/octet-stream");
    response.setHeader("Content-Disposition", "attachment; filename=file.xlsx");

    // write directly to the response output stream
    OutputStream out = response.getOutputStream();
    // write bytes to out...
}
```

Useful for file downloads or when you need low-level control over the response.
For most endpoints, return a Java object and let Spring handle serialisation.

---

## Controller Structure Best Practices

```java
@RestController
@RequestMapping("/api/v1/customers")
public class CustomerController {

    private final CustomerService customerService;

    // Constructor injection — always
    public CustomerController(CustomerService customerService) {
        this.customerService = customerService;
    }

    @GetMapping
    public ResponseEntity<List<CustomerDTO>> getAll() {
        return ResponseEntity.ok(customerService.findAll());
    }

    @GetMapping("/{id}")
    public ResponseEntity<CustomerDTO> getById(@PathVariable Long id) {
        return ResponseEntity.ok(customerService.findById(id));
    }

    @PostMapping
    public ResponseEntity<CustomerDTO> create(@RequestBody @Valid CustomerCreateDTO dto) {
        CustomerDTO created = customerService.create(dto);
        return ResponseEntity.status(HttpStatus.CREATED).body(created);
    }

    @PutMapping("/{id}")
    public ResponseEntity<CustomerDTO> update(@PathVariable Long id,
                                              @RequestBody @Valid CustomerUpdateDTO dto) {
        return ResponseEntity.ok(customerService.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        customerService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

Controllers should:

- Have no business logic — only receive the request, call service, return response
- Use constructor injection for dependencies
- Return `ResponseEntity` for full control over status codes and headers
- Delegate all logic to the service layer

Controllers should not:

- Call repositories directly
- Contain if/else business rules
- Handle transactions
- Map entities to DTOs (that belongs in the service layer)
