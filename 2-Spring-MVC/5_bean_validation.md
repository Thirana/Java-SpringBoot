# 14 · Bean Validation

---

## What Bean Validation Is

Bean Validation is a Java standard (JSR-380) for declaring constraints on fields using
annotations. Spring Boot integrates with it via `spring-boot-starter-validation`.

Instead of writing manual if/else checks for every field, you declare rules on the DTO
and trigger validation with a single `@Valid` annotation on the controller parameter.

```java
// Without validation — manual checks everywhere
public CustomerDTO create(CustomerCreateDTO dto) {
    if (dto.getName() == null || dto.getName().isBlank()) {
        throw new IllegalArgumentException("Name is required");
    }
    if (dto.getNicNumber() == null) {
        throw new IllegalArgumentException("NIC is required");
    }
    // ... more checks
}

// With bean validation — declare once on the DTO, trigger with @Valid
public CustomerDTO create(@RequestBody @Valid CustomerCreateDTO dto) {
    // if any constraint fails, Spring throws MethodArgumentNotValidException
    // before your method even runs
}
```

---

## Setup

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

This brings in Hibernate Validator — the reference implementation of Bean Validation.

---

## Common Constraint Annotations

### Null / Empty checks

```java
@NotNull               // field must not be null (works on any type)
@NotEmpty              // must not be null AND must not be empty (String, Collection, array)
@NotBlank              // must not be null AND must contain at least one non-whitespace char
                       // String only — stricter than @NotEmpty
```

```java
// Difference between the three
@NotNull  → ""      passes   // empty string is not null
@NotEmpty → ""      fails    // empty string is empty
@NotBlank → "   "   fails    // whitespace-only string is considered blank
@NotBlank → "   "   fails
@NotEmpty → "   "   passes   // whitespace is not "empty"
```

For String fields you almost always want `@NotBlank` — it catches null, empty, and whitespace.

### Size and length

```java
@Size(min = 2, max = 100)        // String length or Collection size
@Size(min = 1)                   // Collection must have at least 1 element
@Min(0)                          // numeric minimum value
@Max(150)                        // numeric maximum value
@Positive                        // must be > 0
@PositiveOrZero                  // must be >= 0
@Negative                        // must be < 0
```

### Format

```java
@Email                           // valid email format
@Pattern(regexp = "^[0-9]{9}[VvXx]$")  // NIC format — custom regex
@URL                             // valid URL
```

### Dates

```java
@Past                            // date must be in the past
@PastOrPresent                   // date must be in the past or today
@Future                          // date must be in the future
@FutureOrPresent
```

---

## Annotating a DTO

```java
@Data
@NoArgsConstructor
public class CustomerCreateDTO {

    @NotBlank(message = "Name is mandatory")
    @Size(max = 100, message = "Name cannot exceed 100 characters")
    private String name;

    @NotNull(message = "Date of birth is mandatory")
    @Past(message = "Date of birth must be in the past")
    private LocalDate dateOfBirth;

    @NotBlank(message = "NIC number is mandatory")
    @Pattern(regexp = "^[0-9]{9}[VvXx]$", message = "Invalid NIC format")
    private String nicNumber;

    @Size(max = 5, message = "Cannot have more than 5 mobile numbers")
    private List<String> mobileNumbers;   // null is allowed — field is optional

    private List<AddressCreateDTO> addresses;
}
```

The `message` attribute overrides the default error message. Use it to give
meaningful, user-facing messages.

---

## Triggering Validation — @Valid vs @Validated

### @Valid — standard Bean Validation trigger

```java
@PostMapping
public ResponseEntity<CustomerDTO> create(@RequestBody @Valid CustomerCreateDTO dto) {
    // Spring validates dto before calling this method
    // If any constraint fails → MethodArgumentNotValidException is thrown
}
```

Place `@Valid` on the method parameter. Spring validates the object before the method runs.

### @Validated — Spring's extended version

`@Validated` does everything `@Valid` does, plus supports **validation groups**.
It can also be placed on a class to enable method-level validation.

```java
// Method-level validation on a service (not just controller params)
@Service
@Validated
public class CustomerService {

    public CustomerDTO create(@Valid CustomerCreateDTO dto) {
        // validates dto even though this is a service method, not a controller
    }
}
```

For controller `@RequestBody` validation, `@Valid` and `@Validated` behave the same.
Use `@Valid` for the common case. Use `@Validated` when you need validation groups
or method-level validation in service classes.

---

## Validating Nested Objects

When a DTO contains another DTO as a field, you must add `@Valid` on that field
to trigger cascaded validation.

```java
@Data
public class CustomerCreateDTO {

    @NotBlank
    private String name;

    @Valid                            // triggers validation of AddressCreateDTO fields
    private AddressCreateDTO address;

    @Valid                            // triggers validation of each element in the list
    private List<@Valid AddressCreateDTO> addresses;
}

@Data
public class AddressCreateDTO {

    @NotBlank(message = "Address line 1 is required")
    private String addressLine1;

    @NotBlank(message = "City is required")
    private String city;

    @NotBlank(message = "Country is required")
    private String country;
}
```

Without `@Valid` on the nested field, Spring only validates the top-level DTO.
The nested object's constraints are ignored.

---

## Validation Groups — Validate Differently in Different Contexts

Sometimes the same field has different rules depending on the operation.
For example, `id` must be null on create but must be present on update.

```java
// Define marker interfaces as groups
public interface OnCreate {}
public interface OnUpdate {}

@Data
public class CustomerDTO {

    @Null(groups = OnCreate.class)       // must be null on create
    @NotNull(groups = OnUpdate.class)    // must be present on update
    private Long id;

    @NotBlank(groups = { OnCreate.class, OnUpdate.class })
    private String name;
}

// Use @Validated with the group in the controller
@PostMapping
public ResponseEntity<CustomerDTO> create(
        @RequestBody @Validated(OnCreate.class) CustomerDTO dto) { ... }

@PutMapping("/{id}")
public ResponseEntity<CustomerDTO> update(
        @PathVariable Long id,
        @RequestBody @Validated(OnUpdate.class) CustomerDTO dto) { ... }
```

Validation groups are useful but add complexity. A simpler alternative is separate
`CustomerCreateDTO` and `CustomerUpdateDTO` classes with their own constraints.
Separate DTOs are generally preferred over groups for clarity.

---

## Custom Validator

When built-in annotations are not enough, you can create a custom constraint.

**Step 1 — create the annotation:**

```java
@Documented
@Constraint(validatedBy = NicNumberValidator.class)
@Target({ ElementType.FIELD })
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidNic {
    String message() default "Invalid NIC number";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

**Step 2 — implement the validator:**

```java
public class NicNumberValidator implements ConstraintValidator<ValidNic, String> {

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) return true;  // null handling — let @NotNull handle null
        return value.matches("^[0-9]{9}[VvXx]$")
            || value.matches("^[0-9]{12}$");  // old and new NIC formats
    }
}
```

**Step 3 — use it like any built-in annotation:**

```java
@ValidNic
private String nicNumber;
```

Custom validators can also inject Spring beans if needed — for example, to check
uniqueness against the database.

```java
public class UniqueNicValidator implements ConstraintValidator<UniqueNic, String> {

    @Autowired
    private CustomerRepository customerRepository;

    @Override
    public boolean isValid(String nic, ConstraintValidatorContext context) {
        if (nic == null) return true;
        return !customerRepository.existsByNicNumber(nic);
    }
}
```

---

## What Happens When Validation Fails

When a constraint fails, Spring throws `MethodArgumentNotValidException` before
your controller method runs. This exception contains all the field errors.

Without a global exception handler, Spring returns a default 400 response with a
verbose body. You handle this properly in `@RestControllerAdvice` — covered in note 15.

```java
// What MethodArgumentNotValidException contains
exception.getBindingResult().getFieldErrors()
// returns List<FieldError> — one per failed constraint

// Each FieldError has:
fieldError.getField()           // "nicNumber"
fieldError.getDefaultMessage()  // "Invalid NIC format"
fieldError.getRejectedValue()   // "INVALID123"
```

---

## Validating @PathVariable and @RequestParam

`@Valid` on `@RequestBody` validates the whole object. For path variables and query
params, add constraint annotations directly on the parameter.

Requires `@Validated` on the controller class to activate method-level validation.

```java
@RestController
@RequestMapping("/api/customers")
@Validated                               // enables method-level validation
public class CustomerController {

    @GetMapping("/{id}")
    public CustomerDTO getById(
            @PathVariable @Positive(message = "ID must be positive") Long id) { ... }

    @GetMapping
    public List<CustomerDTO> getAll(
            @RequestParam @Min(0) int page,
            @RequestParam @Max(100) int size) { ... }
}
```

When these constraints fail, Spring throws `ConstraintViolationException`
(not `MethodArgumentNotValidException` — a different exception to handle in your
`@RestControllerAdvice`).
