# 24 · Lombok

> Lombok is an annotation processor that generates boilerplate Java code at compile time.
> The generated code never appears in your source files — it goes directly into the
> compiled `.class` files.

---

## Why Lombok Exists

A plain Java class with proper encapsulation looks like this:

```java
public class Customer {
    private Long id;
    private String name;
    private String nicNumber;
    private LocalDate dateOfBirth;

    public Customer() {}

    public Customer(Long id, String name, String nicNumber, LocalDate dateOfBirth) {
        this.id = id;
        this.name = name;
        this.nicNumber = nicNumber;
        this.dateOfBirth = dateOfBirth;
    }

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getNicNumber() { return nicNumber; }
    public void setNicNumber(String nicNumber) { this.nicNumber = nicNumber; }
    public LocalDate getDateOfBirth() { return dateOfBirth; }
    public void setDateOfBirth(LocalDate dateOfBirth) { this.dateOfBirth = dateOfBirth; }

    @Override
    public boolean equals(Object o) { ... }

    @Override
    public int hashCode() { ... }

    @Override
    public String toString() { ... }
}
```

With Lombok:

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Customer {
    private Long id;
    private String name;
    private String nicNumber;
    private LocalDate dateOfBirth;
}
```

Same result. Lombok generates everything the verbose version has.

---

## Setup

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>provided</scope>   <!-- compile-time only, not included in final jar -->
</dependency>
```

In IntelliJ — install the Lombok plugin (Settings → Plugins → search Lombok).
Without the plugin, IntelliJ shows errors on generated methods even though
the code compiles fine.

---

## Annotations — What Each One Generates

### @Getter and @Setter

```java
@Getter
@Setter
public class Customer {
    private String name;
    private String email;
}

// Generates:
public String getName() { return name; }
public void setName(String name) { this.name = name; }
public String getEmail() { return email; }
public void setEmail(String email) { this.email = email; }
```

Can be placed on individual fields to generate only for that field:

```java
public class Customer {
    @Getter @Setter
    private String name;

    @Getter                  // getter only — no setter
    private String nicNumber;
}
```

---

### @NoArgsConstructor

Generates a constructor with no arguments.

```java
@NoArgsConstructor
public class Customer {
    private String name;
}

// Generates:
public Customer() {}
```

Required by JPA — Hibernate uses the no-arg constructor to create entity instances
when loading from the database. Always add this to `@Entity` classes.

---

### @AllArgsConstructor

Generates a constructor with all fields as parameters.

```java
@AllArgsConstructor
public class Customer {
    private Long id;
    private String name;
}

// Generates:
public Customer(Long id, String name) {
    this.id = id;
    this.name = name;
}
```

---

### @RequiredArgsConstructor

Generates a constructor for `final` fields and fields annotated with `@NonNull`.
This is what Spring uses for constructor injection — you do not need to write
the constructor yourself.

```java
@Service
@RequiredArgsConstructor
public class CustomerService {
    private final CustomerRepository customerRepository;
    private final CustomerMapper customerMapper;

    // Generates:
    // public CustomerService(CustomerRepository customerRepository,
    //                        CustomerMapper customerMapper) {
    //     this.customerRepository = customerRepository;
    //     this.customerMapper = customerMapper;
    // }
}
```

This is the cleanest way to write Spring services — declare `final` fields,
add `@RequiredArgsConstructor`, and you get constructor injection without
writing the constructor manually.

---

### @ToString

Generates a `toString()` method including all fields.

```java
@ToString
public class Customer {
    private Long id;
    private String name;
}

// Generates:
// Customer(id=1, name=John)
```

Exclude specific fields:

```java
@ToString(exclude = "passwordHash")   // do not include sensitive fields
public class Customer { ... }
```

Exclude on the field directly:

```java
@ToString.Exclude
private String passwordHash;
```

---

### @EqualsAndHashCode

Generates `equals()` and `hashCode()` based on all fields by default.

```java
@EqualsAndHashCode
public class Customer {
    private Long id;
    private String name;
}
```

Include only specific fields:

```java
@EqualsAndHashCode(of = "nicNumber")   // base equality on NIC only
public class Customer { ... }

// Or on the field:
@EqualsAndHashCode.Include
private String nicNumber;
```

---

### @Data

A shortcut that combines five annotations:

```
@Data = @Getter + @Setter + @ToString + @EqualsAndHashCode + @RequiredArgsConstructor
```

```java
@Data
public class CustomerResponseDTO {
    private Long id;
    private String name;
    private String nicNumber;
}
```

Clean and simple for DTOs. However, there are problems with using `@Data` on JPA
entities — covered in the gotchas section below.

---

### @Builder

Generates a builder pattern for constructing objects.

```java
@Builder
public class Customer {
    private Long id;
    private String name;
    private String nicNumber;
    private LocalDate dateOfBirth;
}

// Usage — set only the fields you need
Customer customer = Customer.builder()
    .name("John")
    .nicNumber("123456789V")
    .dateOfBirth(LocalDate.of(1990, 1, 1))
    .build();
```

Builder is useful when:

- A class has many fields and you only want to set some of them
- You want to make object construction readable
- You are creating test data — only set the fields relevant to the test

### @Builder with @AllArgsConstructor

`@Builder` requires all-args constructor internally. If you also need `@NoArgsConstructor`
(required by JPA), you must explicitly add `@AllArgsConstructor` too — otherwise Lombok
removes the no-arg constructor.

```java
@Entity
@Builder
@NoArgsConstructor     // required by JPA
@AllArgsConstructor    // required by @Builder when @NoArgsConstructor is present
public class Customer { ... }
```

---

### @Value

The immutable version of `@Data`. All fields become `private final`, no setters generated.

```java
@Value
public class CustomerSummary {
    Long id;
    String name;
    String nicNumber;
}

// All fields are private final — object cannot be changed after construction
// Generates: all-args constructor, getters, equals, hashCode, toString
```

Good for value objects and read-only DTOs where immutability is desired.

---

### @Slf4j

Generates a static `log` field using SLF4J — the standard Java logging facade.
Saves writing the logger declaration manually.

```java
@Slf4j
@Service
public class BulkImportService {

    public void process() {
        log.info("Starting import");
        log.debug("Processing row {}", rowNumber);
        log.warn("Skipping invalid row {}: {}", rowNumber, errorMessage);
        log.error("Import failed", exception);
    }

    // Generates:
    // private static final Logger log = LoggerFactory.getLogger(BulkImportService.class);
}
```

Other logging annotations: `@Log4j2`, `@CommonsLog` — use `@Slf4j` for Spring Boot.

---

### @NonNull

Generates a null check at the start of a constructor or method.

```java
public Customer(@NonNull String name) {
    this.name = name;
    // Generates:
    // if (name == null) throw new NullPointerException("name is marked non-null but is null");
}
```

---

## The Gotchas — Important

### @Data on JPA Entities is Problematic

`@Data` generates `equals()` and `hashCode()` using **all fields** including `id`.
This causes two problems:

**Problem 1 — Entities in Sets before persisting**

Before an entity is persisted, its `id` is `null`. Two new Customer objects both
have `id = null`, so `hashCode()` returns the same value for both. If you put them
in a `HashSet`, only one survives — they are considered equal.

**Problem 2 — hashCode changes after persist**

After `save()`, Hibernate assigns an `id`. The `hashCode()` value changes because
it now includes the `id`. If the entity was already in a `HashSet`, it is now
in the wrong bucket and cannot be found.

**What to use instead on entities:**

```java
@Entity
@Getter
@Setter
@NoArgsConstructor
@ToString(exclude = {"addresses", "familyMembers"})  // exclude collections
@EqualsAndHashCode(of = "nicNumber")                 // use a natural business key
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private String nicNumber;   // stable natural key — good for equals/hashCode
}
```

Use `@Data` freely on DTOs — they have no JPA concerns.
On entities, be explicit about which annotations you add.

---

### @ToString and Lazy Collections

`@Data` and `@ToString` generate a `toString()` that accesses all fields.
If an entity has a `@OneToMany` lazy collection, calling `toString()` triggers
a DB query to load it — often outside a transaction, causing `LazyInitializationException`.

```java
// BAD on an entity with lazy collections
@Data   // toString() accesses addresses → LazyInitializationException
@Entity
public class Customer {
    @OneToMany(fetch = FetchType.LAZY)
    private List<Address> addresses;
}

// GOOD — exclude collections from toString
@ToString(exclude = {"addresses", "mobileNumbers", "familyMembers"})
@Entity
public class Customer { ... }
```

Always exclude lazy collections from `@ToString` on entities.

---

### @Builder and Default Field Values

When using `@Builder`, field default values set in the class are not used by the builder.

```java
@Builder
public class Customer {
    private List<Address> addresses = new ArrayList<>();  // ignored by builder
}

// This creates a Customer with addresses = null, not empty list
Customer c = Customer.builder().name("John").build();
c.getAddresses();  // null — not an empty list
```

Fix with `@Builder.Default`:

```java
@Builder
public class Customer {
    @Builder.Default
    private List<Address> addresses = new ArrayList<>();  // now respected by builder
}
```

---

## Recommended Combination Per Class Type

### DTOs (request and response)

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class CustomerResponseDTO { ... }
```

### JPA Entities

```java
@Entity
@Getter
@Setter
@NoArgsConstructor
@ToString(exclude = {"addresses", "mobileNumbers", "familyMembers"})
@EqualsAndHashCode(of = "nicNumber")
public class Customer { ... }
```

### Spring Services and Components

```java
@Service
@RequiredArgsConstructor   // generates constructor for final fields → constructor injection
@Slf4j                     // gives you log.info(), log.error() etc.
public class CustomerService {
    private final CustomerRepository customerRepository;
}
```

### Builder pattern (complex objects, test data)

```java
@Builder
@Getter
@NoArgsConstructor
@AllArgsConstructor
public class ImportResult { ... }
```
