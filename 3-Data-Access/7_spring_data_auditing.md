# 29 · Spring Data Auditing

> The existing entity examples use Hibernate's `@CreationTimestamp` and `@UpdateTimestamp`.
> Spring Data Auditing is the idiomatic Spring way to do the same thing — and it also
> handles **who** created or modified a record, not just **when**.

---

## What Auditing Tracks

Most production entities need to record:

- `created_at` — when the record was first inserted
- `updated_at` — when the record was last modified
- `created_by` — which user created it (optional, requires security context)
- `updated_by` — which user last modified it (optional)

Without auditing, you set these fields manually in every service method.
With Spring Data Auditing, they are set automatically before every save.

---

## Setup — @EnableJpaAuditing

Enable auditing once, on your main application class or a `@Configuration` class:

```java
@SpringBootApplication
@EnableJpaAuditing
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

Or in a dedicated config class (cleaner separation):

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig {
}
```

---

## Auditing Annotations on Fields

```java
@Entity
@EntityListeners(AuditingEntityListener.class)   // required — wires auditing to this entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;     // set once on INSERT, never updated

    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;     // updated on every UPDATE

    @CreatedBy
    @Column(name = "created_by", updatable = false)
    private String createdBy;            // set once — requires AuditorAware bean

    @LastModifiedBy
    @Column(name = "updated_by")
    private String updatedBy;            // updated on every UPDATE — requires AuditorAware
}
```

`@EntityListeners(AuditingEntityListener.class)` is the key — it hooks the entity
into Spring's auditing lifecycle. Without it, none of the `@Created*` / `@LastModified*`
annotations will fire.

---

## The Base Entity Pattern — Avoid Repeating Yourself

Instead of adding the same four fields to every entity, define a base class:

```java
@MappedSuperclass                              // not an entity itself — just a field source
@EntityListeners(AuditingEntityListener.class) // auditing applies to all subclasses
@Getter
public abstract class BaseEntity {

    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;
}
```

Every entity extends it and gets the audit fields automatically:

```java
@Entity
@Table(name = "customers")
@Getter
@Setter
@NoArgsConstructor
public class Customer extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "full_name", nullable = false, length = 100)
    private String name;

    @Column(name = "nic_number", nullable = false, length = 12, unique = true)
    private String nicNumber;
}
```

```java
@Entity
@Table(name = "addresses")
@Getter
@Setter
@NoArgsConstructor
public class Address extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "address_line1", nullable = false)
    private String addressLine1;

    private String city;

    @ManyToOne
    @JoinColumn(name = "customer_id", nullable = false)
    private Customer customer;
}
```

`@MappedSuperclass` tells JPA: "do not create a table for this class, but include its
fields in every entity table that extends it." Every entity table now has `created_at`
and `updated_at` columns without writing them explicitly.

---

## Adding @CreatedBy and @LastModifiedBy

These fields require a Spring bean that implements `AuditorAware<T>` — it tells Spring
Data who the current user is.

### Simple implementation — from a static value or request header

```java
@Component
public class AuditorAwareImpl implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {
        // In a real app, this would read from the security context
        // For now — return a placeholder
        return Optional.of("system");
    }
}
```

### With Spring Security — read the authenticated user

```java
@Component
public class AuditorAwareImpl implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {
        return Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
                .filter(auth -> auth.isAuthenticated())
                .map(Authentication::getName);   // returns the username
    }
}
```

Wire the `AuditorAware` bean into `@EnableJpaAuditing`:

```java
@Configuration
@EnableJpaAuditing(auditorAwareRef = "auditorAwareImpl")
public class JpaConfig {
}
```

The `auditorAwareRef` value must match the bean name (Spring uses the class name in
camelCase by default: `AuditorAwareImpl` → `"auditorAwareImpl"`).

---

## Extended Base Entity With User Tracking

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
@Getter
public abstract class BaseEntity {

    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    @CreatedBy
    @Column(name = "created_by", updatable = false, length = 100)
    private String createdBy;

    @LastModifiedBy
    @Column(name = "updated_by", length = 100)
    private String updatedBy;
}
```

The corresponding Flyway migration must include these columns:

```sql
-- Add to the CREATE TABLE statement in your migration
created_at  DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
updated_at  DATETIME(6)  NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
created_by  VARCHAR(100),
updated_by  VARCHAR(100)
```

---

## Hibernate @CreationTimestamp vs Spring @CreatedDate

Both achieve the same result but they work differently:

| | Hibernate `@CreationTimestamp` | Spring `@CreatedDate` |
|---|---|---|
| Source | Hibernate annotation | Spring Data annotation |
| Requires `@EnableJpaAuditing` | No | Yes |
| Requires `@EntityListeners` | No | Yes |
| Supports `@CreatedBy` | No | Yes (with `AuditorAware`) |
| Works outside Spring | Yes | No |
| Idiomatic with Spring Boot | Less so | Yes |

Use **Spring Data Auditing** (`@CreatedDate`, `@LastModifiedDate`) in Spring Boot projects.
It is more consistent with the rest of the Spring Data ecosystem and supports user tracking.
Use Hibernate's `@CreationTimestamp` only if you need auditing without a Spring context.

---

## What Gets Created in the Database

For an entity extending `BaseEntity` with a `V1` migration like:

```sql
CREATE TABLE customers (
    id            BIGINT          NOT NULL AUTO_INCREMENT,
    full_name     VARCHAR(100)    NOT NULL,
    nic_number    VARCHAR(12)     NOT NULL,
    date_of_birth DATE            NOT NULL,
    created_at    DATETIME(6)     NOT NULL,
    updated_at    DATETIME(6)     NOT NULL,
    created_by    VARCHAR(100),
    updated_by    VARCHAR(100),
    PRIMARY KEY (id)
);
```

When you call `customerRepository.save(newCustomer)`:

```sql
INSERT INTO customers (full_name, nic_number, date_of_birth, created_at, updated_at, created_by, updated_by)
VALUES ('John', '123456789V', '1990-01-01', '2024-01-15 10:30:00', '2024-01-15 10:30:00', 'admin', 'admin')
```

When you modify the entity and save again:

```sql
UPDATE customers
SET full_name = 'Jane', updated_at = '2024-01-16 09:00:00', updated_by = 'admin'
WHERE id = 1
-- created_at and created_by are NOT updated — updatable = false
```

---

## Excluding Audit Fields From DTOs

Audit fields are usually internal metadata. Decide which ones the API client needs:

```java
// Response DTO — usually include timestamps, omit user tracking
@Data
@NoArgsConstructor
@AllArgsConstructor
public class CustomerResponseDTO {
    private Long id;
    private String name;
    private String nicNumber;
    private LocalDateTime createdAt;    // useful for "joined on" display
    private LocalDateTime updatedAt;    // useful for "last updated" display
    // createdBy and updatedBy — omit unless specifically needed
}
```

In your mapper, map them explicitly or let MapStruct handle them by name matching.

---

## Quick Reference

| Annotation | What it does | Requires |
|---|---|---|
| `@EnableJpaAuditing` | Activates the auditing mechanism | On `@Configuration` class |
| `@EntityListeners(AuditingEntityListener.class)` | Wires an entity into auditing | On the entity or `@MappedSuperclass` |
| `@CreatedDate` | Set to current time on INSERT, never updated | `@EnableJpaAuditing` |
| `@LastModifiedDate` | Set to current time on INSERT and every UPDATE | `@EnableJpaAuditing` |
| `@CreatedBy` | Set to current user on INSERT, never updated | `AuditorAware` bean |
| `@LastModifiedBy` | Set to current user on INSERT and every UPDATE | `AuditorAware` bean |
| `@MappedSuperclass` | Share fields across entities without a shared table | On the base class |
