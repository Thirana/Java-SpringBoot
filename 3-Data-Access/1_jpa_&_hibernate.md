# 16 · JPA & Hibernate Fundamentals

---

## What JPA Is and What Hibernate Is

These two terms are often used interchangeably but they are different things.

**JPA (Jakarta Persistence API)** is a specification — a set of interfaces and rules
that define how Java objects should be mapped to relational database tables and how
they should be persisted. JPA itself has no implementation. It is just a contract.

**Hibernate** is an implementation of that contract. It is the actual library that
does the work — generates SQL, manages connections, tracks object state, and talks
to the database.

```
JPA          ← specification (interfaces, annotations, rules)
  ↑
Hibernate    ← implementation (the actual engine that runs)
EclipseLink  ← another implementation (less common)
OpenJPA      ← another implementation (rarely used)
```

**Spring Data JPA** is a layer on top of JPA/Hibernate that further reduces boilerplate.
It provides the repository pattern — you define an interface and Spring generates
the implementation at runtime.

```
Your Code
    ↓
Spring Data JPA     ← repository abstraction, query generation
    ↓
JPA (specification) ← standard API your code calls
    ↓
Hibernate           ← executes against the real database
    ↓
JDBC
    ↓
Database (MariaDB)
```

When you write `customerRepository.findById(id)`, Spring Data JPA calls the JPA API,
which Hibernate implements, which generates and runs SQL against your database.

---

## The Entity — Mapping a Class to a Table

An entity is a Java class that is mapped to a database table. Each instance of the
class represents one row in that table.

### Minimum required annotations

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
}
```

This is enough for Hibernate to create and manage a `customer` table with `id` and
`name` columns. Everything else is controlled through additional annotations.

---

## Core Mapping Annotations

### @Entity

Marks the class as a JPA entity. Hibernate registers it and manages its lifecycle.
Every entity must have this annotation and must have a no-argument constructor
(Hibernate uses it to create instances when loading from DB).

```java
@Entity
public class Customer {
    // Hibernate needs a no-arg constructor — Lombok's @NoArgsConstructor provides it
}
```

### @Table

Optional. Customises the table name and adds constraints at the table level.
If omitted, Hibernate uses the class name as the table name.

```java
@Entity
@Table(
    name = "customers",
    uniqueConstraints = {
        @UniqueConstraint(columnNames = "nic_number")
    }
)
public class Customer { ... }
```

### @Column

Optional on each field. Customises the column name, nullability, length, and uniqueness.
If omitted, Hibernate maps the field to a column with the same name.

```java
@Column(name = "full_name", nullable = false, length = 100)
private String name;

@Column(name = "nic_number", unique = true, nullable = false, length = 12)
private String nicNumber;

@Column(name = "date_of_birth", nullable = false)
private LocalDate dateOfBirth;

// If column name matches field name, @Column can be omitted
private String email;   // maps to "email" column automatically
```

### @Id

Marks the field as the primary key. Every entity must have exactly one `@Id` field.

```java
@Id
private Long id;
```

### @Transient

Marks a field that should **not** be persisted to the database. The field exists only in memory — Hibernate ignores it completely.

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String firstName;
    private String lastName;

    @Transient
    private String fullName;  // NOT stored in DB — calculated from firstName + lastName

    public String getFullName() {
        return firstName + " " + lastName;
    }
}
```

Common uses:
- Calculated/derived fields that are assembled from other persisted fields
- Temporary flags used only during request processing
- Fields populated from external sources (not the DB) after loading

> Note: `@Transient` is the JPA annotation (`jakarta.persistence.Transient`). Java also has a
> `transient` keyword — that is for Java serialisation, not JPA. They are different things.

---

### @GeneratedValue

Defines how the primary key value is generated.

```java
// IDENTITY — relies on the DB's auto-increment (most common for MySQL/MariaDB)
@GeneratedValue(strategy = GenerationType.IDENTITY)

// SEQUENCE — uses a DB sequence (common for PostgreSQL, Oracle)
@GeneratedValue(strategy = GenerationType.SEQUENCE)

// AUTO — Hibernate picks the strategy based on the DB dialect
@GeneratedValue(strategy = GenerationType.AUTO)

// TABLE — uses a separate table to generate IDs (rarely used, poor performance)
@GeneratedValue(strategy = GenerationType.TABLE)
```

For MariaDB, always use `GenerationType.IDENTITY`. It maps to `AUTO_INCREMENT` on the column.

---

## A Complete Entity Example

```java
@Entity
@Table(
    name = "customers",
    uniqueConstraints = @UniqueConstraint(columnNames = "nic_number")
)
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "full_name", nullable = false, length = 100)
    private String name;

    @Column(name = "nic_number", nullable = false, length = 12)
    private String nicNumber;

    @Column(name = "date_of_birth", nullable = false)
    private LocalDate dateOfBirth;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;
}
```

`@CreationTimestamp` and `@UpdateTimestamp` are Hibernate-specific annotations that
automatically set the timestamp when a record is created or updated.

---

## The Persistence Context

This is the most important concept in JPA. Understanding it explains a lot of
Hibernate's behaviour that otherwise seems strange.

The Persistence Context is Hibernate's **first-level cache and change tracker**.
It is a temporary workspace that lives for the duration of a transaction.

Think of it as a map of all entities Hibernate currently knows about:

```
Persistence Context (lives for one transaction)
┌─────────────────────────────────────────────┐
│  id=1  →  Customer { name="John" }          │
│  id=2  →  Customer { name="Jane" }          │
│  id=3  →  Customer { name="Bob"  }          │
└─────────────────────────────────────────────┘
```

When you load an entity, Hibernate puts it in the Persistence Context.
When the transaction ends, Hibernate checks which entities have changed
and automatically generates UPDATE statements for them. This is called **dirty checking**.

---

## Entity States

Every entity instance is always in one of four states relative to the Persistence Context.

### Transient

The object exists in memory but Hibernate knows nothing about it. It has no `id` and
is not tracked. Simply calling `new` creates a transient entity.

```java
Customer customer = new Customer();
customer.setName("John");
// Transient — not in persistence context, not in DB
```

### Persistent (Managed)

The entity is associated with the Persistence Context. Hibernate is tracking it.
Any changes you make to the object will be automatically detected and saved
when the transaction commits — you do not need to call `save()` again.

```java
// Loading makes the entity persistent/managed
Customer customer = customerRepository.findById(1L).orElseThrow();
// customer is now in the persistence context — Hibernate is watching it

customer.setName("Jane");
// No save() call needed — dirty checking detects the change
// Hibernate generates UPDATE when the transaction commits
```

### Detached

The entity was previously managed but its Persistence Context has closed
(the transaction ended). Hibernate is no longer tracking it. Changes will not be saved.

```java
// After the transaction ends, the entity becomes detached
Customer customer = customerRepository.findById(1L).orElseThrow();
// ... transaction ends here (method annotated with @Transactional returns)

customer.setName("Jane");
// This change will NOT be saved — entity is detached, no transaction active
```

To save changes to a detached entity, you must re-attach it by calling `save()`.

### Removed

The entity is marked for deletion. Hibernate will generate a DELETE statement
when the transaction commits.

```java
customerRepository.delete(customer);
// customer is now in "removed" state
// DELETE SQL runs when transaction commits
```

---

## State Transitions

```
new Customer()          →  Transient
        ↓ save() / persist()
   Persistent           ←→  Hibernate tracks all changes
        ↓ transaction ends
    Detached               changes are NOT saved
        ↓ save() / merge()
   Persistent           ←  re-attached, tracking resumes
        ↓ delete()
    Removed                DELETE on commit
```

---

## Dirty Checking — How Auto-Save Works

Dirty checking is what makes the Persistent state so powerful. When a transaction
commits, Hibernate compares the current state of every managed entity against
a snapshot it took when the entity was first loaded. If anything changed, it
generates an UPDATE automatically.

```java
@Transactional
public CustomerDTO update(Long id, CustomerUpdateDTO dto) {

    // 1. Load entity — now in Persistent state, snapshot taken
    Customer customer = customerRepository.findById(id)
            .orElseThrow(() -> new CustomerNotFoundException(id));

    // 2. Modify the entity
    customer.setName(dto.getName());
    customer.setDateOfBirth(dto.getDateOfBirth());

    // 3. No save() call needed
    // When this method returns, the transaction commits
    // Hibernate compares current state to snapshot → detects changes → runs UPDATE

    return customerMapper.toDTO(customer);
}
```

This only works inside a `@Transactional` method. Outside a transaction the entity
is detached and dirty checking does not happen.

---

## First-Level Cache — Why Hibernate Does Not Hit the DB Twice

The Persistence Context also acts as a cache within a transaction. If you load the
same entity twice by ID in the same transaction, Hibernate only hits the database once.

```java
@Transactional
public void process(Long id) {
    Customer a = customerRepository.findById(id).orElseThrow();  // DB query runs
    Customer b = customerRepository.findById(id).orElseThrow();  // NO DB query — from cache

    System.out.println(a == b);  // true — same object reference
}
```

This is automatic and always active. It prevents redundant DB queries within a
single transaction without any extra configuration.

---

## @Embeddable — Value Objects Inside Entities

Sometimes a concept is not an entity itself (no identity, no own table) but is a
group of related fields. `@Embeddable` lets you define such a class and embed it
inside an entity — the fields are stored in the same table.

```java
@Embeddable
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Address {
    private String addressLine1;
    private String addressLine2;
    private String city;
    private String country;
}

@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Embedded
    @AttributeOverrides({
        @AttributeOverride(name = "addressLine1", column = @Column(name = "addr_line1")),
        @AttributeOverride(name = "city",         column = @Column(name = "addr_city"))
    })
    private Address address;  // stored in the customers table, not a separate table
}
```

Use `@Embeddable` when the concept has no identity of its own and always belongs to
a parent entity. Use a separate `@Entity` with a relationship when the concept can
exist independently or needs its own identity.
