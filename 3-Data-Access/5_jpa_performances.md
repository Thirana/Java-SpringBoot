# 20 · JPA Performance & Common Pitfalls

---

## The N+1 Problem

This is the most common and most damaging JPA performance issue. It occurs when
loading a list of entities triggers one additional query per entity to load a
related collection.

```java
// Scenario: load all customers and print their addresses
List<Customer> customers = customerRepository.findAll();
// Query 1: SELECT * FROM customers  →  returns 100 customers

for (Customer customer : customers) {
    System.out.println(customer.getAddresses());
    // Query 2:  SELECT * FROM addresses WHERE customer_id = 1
    // Query 3:  SELECT * FROM addresses WHERE customer_id = 2
    // Query 4:  SELECT * FROM addresses WHERE customer_id = 3
    // ... 100 more queries — one per customer
}

// Total: 1 + 100 = 101 queries for what should be 1 or 2 queries
```

This gets silently worse as data grows. With 10,000 customers it becomes 10,001 queries.
You often do not notice it in development with small data sets — it only surfaces in
production.

Enable SQL logging to detect it:

```yaml
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
```

---

## Fix 1 — JOIN FETCH in JPQL

The most direct fix. Load the parent and its related collection in a single query
using a `JOIN FETCH`.

```java
// Without JOIN FETCH — N+1
@Query("SELECT c FROM Customer c")
List<Customer> findAll();

// With JOIN FETCH — single query loads customers AND addresses together
@Query("SELECT DISTINCT c FROM Customer c LEFT JOIN FETCH c.addresses")
List<Customer> findAllWithAddresses();
```

Generated SQL:

```sql
SELECT DISTINCT c.*, a.*
FROM customers c
LEFT JOIN addresses a ON a.customer_id = c.id
```

`DISTINCT` is needed because the join produces duplicate customer rows when a customer
has multiple addresses. Without `DISTINCT`, a customer with 3 addresses appears 3 times
in the result list.

### Fetching multiple collections

You cannot `JOIN FETCH` two collections in the same query — Hibernate throws a
`MultipleBagFetchException`.

```java
// This throws MultipleBagFetchException
@Query("""
    SELECT c FROM Customer c
    LEFT JOIN FETCH c.addresses
    LEFT JOIN FETCH c.mobileNumbers
    """)
List<Customer> findAllWithDetails();  // 💥
```

The solution is to use `Set` instead of `List` for at least one of the collections,
or to use `@EntityGraph` (covered below), or to load them in separate queries.

```java
// Change one collection to Set
@OneToMany(mappedBy = "customer", cascade = CascadeType.ALL)
private Set<Address> addresses = new HashSet<>();
```

---

## Fix 2 — @EntityGraph

`@EntityGraph` lets you specify which relationships to eagerly load for a specific
query without writing JPQL. Cleaner than `JOIN FETCH` for simple cases.

```java
// Define the graph on the entity
@Entity
@NamedEntityGraph(
    name = "Customer.withAddresses",
    attributeNodes = @NamedAttributeNode("addresses")
)
public class Customer { ... }

// Use it on a repository method
@EntityGraph(value = "Customer.withAddresses")
Optional<Customer> findById(Long id);
```

Or define it inline on the repository without touching the entity:

```java
@EntityGraph(attributePaths = { "addresses" })
Optional<Customer> findById(Long id);

// Multiple relationships
@EntityGraph(attributePaths = { "addresses", "mobileNumbers" })
Optional<Customer> findByIdWithDetails(Long id);
```

`@EntityGraph` generates a JOIN FETCH under the hood but is more readable and
does not require writing JPQL. Use it when you have a standard query (like `findById`)
that sometimes needs related data loaded and sometimes does not.

---

## Fix 3 — Separate Queries (Batch Loading)

For cases where you need multiple collections, running two separate queries is
often the cleanest solution — one for the main entity, one for the collection.
Hibernate can be configured to batch the second query automatically.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
```

With this setting, when Hibernate lazy-loads a collection, instead of running one
query per entity it batches them:

```sql
-- Without batch fetch size: N queries
SELECT * FROM addresses WHERE customer_id = 1
SELECT * FROM addresses WHERE customer_id = 2
...

-- With batch_fetch_size = 100: 1 query for up to 100 customers
SELECT * FROM addresses WHERE customer_id IN (1, 2, 3, ... 100)
```

This is a global setting that reduces N+1 queries without changing any query code.
It is a good default to set in any Spring Boot project.

---

## Projections — Only Select What You Need

Loading full entities when you only need a few fields wastes memory and DB resources.
Use projections for list views and search results.

```java
// Full entity — loads everything including lazy relationships
List<Customer> findAll();   // loads name, nic, dob, createdAt, updatedAt...

// Interface projection — only selected fields fetched
public interface CustomerSummary {
    Long getId();
    String getName();
    String getNicNumber();
}

List<CustomerSummary> findAllProjectedBy();

// DTO projection with JPQL constructor expression
@Query("SELECT new com.example.dto.CustomerSummaryDTO(c.id, c.name, c.nicNumber) FROM Customer c")
List<CustomerSummaryDTO> findAllSummaries();
```

Projections are especially important for table/list views where you display many
records — fetching 10 fields instead of 50 for 1000 rows makes a real difference.

---

## Pagination — Never Load All Records

Never call `findAll()` without pagination on a table that can grow large.

```java
// BAD — loads every row in the table into memory
List<Customer> all = customerRepository.findAll();

// GOOD — loads one page at a time
Page<Customer> page = customerRepository.findAll(PageRequest.of(0, 20));
```

Combine pagination with projections for maximum efficiency on list endpoints:

```java
@Query("SELECT new com.example.dto.CustomerSummaryDTO(c.id, c.name, c.nicNumber) FROM Customer c")
Page<CustomerSummaryDTO> findAllSummaries(Pageable pageable);
```

---

## The Persistence Context Memory Pressure

In long-running operations (like bulk import), the Persistence Context accumulates
every entity you save. If you save 1,000,000 records without clearing it, all 1M
objects stay in memory.

```java
// BAD — Persistence Context grows to hold all 1M entities
for (Customer customer : importedCustomers) {
    customerRepository.save(customer);
}
```

Fix: save in batches and clear the Persistence Context periodically.

```java
@PersistenceContext
private EntityManager entityManager;

@Transactional
public void bulkImport(List<Customer> customers) {
    int batchSize = 500;

    for (int i = 0; i < customers.size(); i++) {
        customerRepository.save(customers.get(i));

        if (i % batchSize == 0) {
            entityManager.flush();   // force pending SQL to execute
            entityManager.clear();   // clear Persistence Context — release memory
        }
    }
}
```

`flush()` executes pending SQL without committing the transaction.
`clear()` detaches all entities from the Persistence Context, releasing memory.
After `clear()`, the already-flushed entities are saved in the DB even though
the transaction has not committed yet.

---

## Database Indexes — Making Queries Fast at the DB Level

JPA and Hibernate optimisations (JOIN FETCH, projections, pagination) reduce how much
data you pull from the database. But if the DB itself has to scan every row to find
matching records, those queries are still slow regardless. That is what indexes solve.

An index is a sorted data structure the database maintains alongside the table.
It lets the DB find rows by a column value in O(log n) instead of scanning the full table.

```
Without index on nic_number:
  SELECT * FROM customers WHERE nic_number = '123456789V'
  → DB reads every row and checks — full table scan
  → 1,000,000 rows = 1,000,000 comparisons

With index on nic_number:
  → DB binary-searches the index
  → 1,000,000 rows ≈ 20 comparisons
```

### Declaring indexes with @Table

```java
@Entity
@Table(
    name = "customers",
    indexes = {
        @Index(name = "idx_nic_number",   columnList = "nic_number"),
        @Index(name = "idx_name",         columnList = "full_name"),
        @Index(name = "idx_created_at",   columnList = "created_at")
    },
    uniqueConstraints = {
        @UniqueConstraint(name = "uq_nic_number", columnNames = "nic_number")
    }
)
public class Customer { ... }
```

`@Index` is a hint to Hibernate — when `ddl-auto` is `create` or `update`, Hibernate
generates the `CREATE INDEX` statements. In production with Flyway migrations, you
manage indexes in your migration SQL files directly.

### When to add an index

Add an index on a column when you:

- **Filter by it** — `WHERE nic_number = ?` (used in `findByNicNumber`)
- **Join on it** — foreign keys (`customer_id` in `addresses`) should always be indexed
- **Sort by it** — `ORDER BY created_at DESC` benefits from an index on `created_at`
- **Check uniqueness** — `existsByNicNumber()` scans without an index

```java
// Each of these derived methods benefits from an index on the column used
customerRepository.findByNicNumber(nic);          // needs index on nic_number
customerRepository.findByCity(city);              // needs index on city
customerRepository.existsByNicNumber(nic);        // needs index on nic_number
customerRepository.findAllByOrderByCreatedAtDesc(); // needs index on created_at
```

### Foreign key columns are not automatically indexed

JPA creates the foreign key constraint but **does not create an index** on the
foreign key column by default (this is database-dependent). Always add one manually.

```java
@Entity
@Table(
    name = "addresses",
    indexes = {
        @Index(name = "idx_addresses_customer_id", columnList = "customer_id")
    }
)
public class Address {

    @ManyToOne
    @JoinColumn(name = "customer_id", nullable = false)
    private Customer customer;
}
```

Without this index, loading addresses for a customer via `customer.getAddresses()`
requires a full scan of the `addresses` table.

### Cost of indexes

Indexes are not free — every index you add slows down INSERT, UPDATE, and DELETE
because the DB must update the index alongside the table.

```
Read performance:   indexes help significantly
Write performance:  each index adds overhead per write

Rule: index columns you query by, not every column.
A table with 20 indexes on a write-heavy table is worse than no indexes.
```

---

## Detecting Performance Issues — show-sql

Always enable SQL logging in development to see exactly what Hibernate is doing.

```yaml
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE # logs bind parameters
```

Patterns that signal a problem:

- The same SELECT query repeated many times with different IDs → N+1 problem
- SELECT loading columns you never use → use projections
- No pagination on queries that return many rows → add `Pageable`
- UPDATE statements on objects you never intentionally modified → unintended dirty checking

---

## Common Mistakes Summary

### Using EAGER fetch type to fix LazyInitializationException

```java
// BAD fix — loads addresses for EVERY customer query even when not needed
@OneToMany(fetch = FetchType.EAGER)
private List<Address> addresses;

// GOOD fix — use JOIN FETCH or @EntityGraph on the specific query that needs it
@Query("SELECT c FROM Customer c LEFT JOIN FETCH c.addresses WHERE c.id = :id")
Optional<Customer> findByIdWithAddresses(@Param("id") Long id);
```

### Using entity classes as API response directly

Returning entities from controllers exposes DB structure, can trigger lazy loading
during serialisation, and creates circular reference issues. Always map to DTOs
before returning.

### Calling save() unnecessarily inside @Transactional

```java
@Transactional
public CustomerDTO update(Long id, String name) {
    Customer customer = customerRepository.findById(id).orElseThrow();
    customer.setName(name);

    customerRepository.save(customer);  // unnecessary — dirty checking handles this
    return customerMapper.toDTO(customer);
}
```

Calling `save()` on a managed entity inside `@Transactional` is harmless but redundant.
Hibernate will detect the change and generate the UPDATE anyway. It adds an extra merge
operation for no benefit.

### Forgetting @Transactional on bulk operations

```java
// BAD — each save() runs in its own tiny transaction (Spring Data's internal @Transactional)
// 1000 records = 1000 separate transactions = very slow
public void bulkImport(List<Customer> customers) {
    customerRepository.saveAll(customers);
}

// GOOD — all saves share one transaction
@Transactional
public void bulkImport(List<Customer> customers) {
    customerRepository.saveAll(customers);
}
```

### Ignoring the equals() and hashCode() contract on entities

Hibernate requires consistent `equals()` and `hashCode()` implementations for
entities used in Sets or as Map keys. Using Lombok's `@Data` on entities is
problematic because it includes all fields in `equals()` — including `id` which
is null before the entity is persisted.

```java
// Safe pattern for entities — base equals/hashCode on business key, not id
@Entity
@EqualsAndHashCode(of = "nicNumber")   // use a natural unique key
public class Customer {
    @Id
    private Long id;

    @Column(unique = true)
    private String nicNumber;
}
```

Or use `@NaturalId` from Hibernate to mark the business key:

```java
@NaturalId
@Column(unique = true, nullable = false)
private String nicNumber;
```
