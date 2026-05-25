# 18 · Spring Data Repositories

---

## What Spring Data Repositories Do

In plain JPA, you write an `EntityManager` and manual queries for every operation.
Spring Data eliminates that boilerplate — you define an interface, Spring generates
a full implementation at runtime using the JPA API under the hood.

```java
// Plain JPA — you write all of this
public class CustomerRepository {
    @PersistenceContext
    private EntityManager em;

    public Customer findById(Long id) {
        return em.find(Customer.class, id);
    }

    public List<Customer> findAll() {
        return em.createQuery("SELECT c FROM Customer c", Customer.class).getResultList();
    }

    public Customer save(Customer customer) {
        return em.merge(customer);
    }
}

// Spring Data — you write only this
public interface CustomerRepository extends JpaRepository<Customer, Long> {
    // findById, findAll, save, delete — all generated automatically
}
```

---

## Repository Hierarchy

Spring Data provides several repository interfaces. Each adds more functionality.

```
Repository                    ← marker interface, no methods
    ↓
CrudRepository<T, ID>         ← save, findById, findAll, delete, count, exists
    ↓
PagingAndSortingRepository    ← findAll(Pageable), findAll(Sort)
    ↓
JpaRepository<T, ID>          ← everything above + flush, saveAll, deleteAllInBatch
```

**Always extend `JpaRepository`** in Spring Boot projects — it gives you everything.

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {
    // T   = Customer  (the entity type)
    // ID  = Long      (the primary key type)
}
```

Methods you get for free from `JpaRepository`:

```java
// Save
customerRepository.save(customer)           // insert or update (merge)
customerRepository.saveAll(customers)       // batch insert/update

// Find
customerRepository.findById(id)             // Optional<Customer>
customerRepository.findAll()                // List<Customer>
customerRepository.findAll(pageable)        // Page<Customer>
customerRepository.findAllById(ids)         // List<Customer>
customerRepository.getReferenceById(id)     // lazy proxy — no DB hit until accessed

// Check
customerRepository.existsById(id)          // boolean
customerRepository.count()                 // long

// Delete
customerRepository.deleteById(id)
customerRepository.delete(customer)
customerRepository.deleteAll()
customerRepository.deleteAllById(ids)
```

---

## Derived Query Methods

Spring Data can generate SQL automatically from method names. It parses the method
name and builds a JPQL query from it. No implementation needed.

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {

    // SELECT * FROM customers WHERE nic_number = ?
    Optional<Customer> findByNicNumber(String nicNumber);

    // SELECT * FROM customers WHERE name = ?
    List<Customer> findByName(String name);

    // SELECT * FROM customers WHERE name LIKE %?%
    List<Customer> findByNameContainingIgnoreCase(String name);

    // SELECT * FROM customers WHERE date_of_birth BETWEEN ? AND ?
    List<Customer> findByDateOfBirthBetween(LocalDate from, LocalDate to);

    // SELECT * FROM customers WHERE name = ? AND nic_number = ?
    Optional<Customer> findByNameAndNicNumber(String name, String nicNumber);

    // SELECT * FROM customers WHERE city = ? OR country = ?
    List<Customer> findByCityOrCountry(String city, String country);

    // SELECT COUNT(*) FROM customers WHERE name = ?
    long countByName(String name);

    // SELECT 1 FROM customers WHERE nic_number = ? LIMIT 1
    boolean existsByNicNumber(String nicNumber);

    // DELETE FROM customers WHERE name = ?
    void deleteByName(String name);

    // SELECT * FROM customers ORDER BY name ASC
    List<Customer> findAllByOrderByNameAsc();
}
```

### Keyword reference

| Keyword        | Example                          | What it generates            |
| -------------- | -------------------------------- | ---------------------------- |
| `findBy`       | `findByName`                     | WHERE name = ?               |
| `findAllBy`    | `findAllByCity`                  | WHERE city = ?               |
| `Containing`   | `findByNameContaining`           | WHERE name LIKE %?%          |
| `StartingWith` | `findByNameStartingWith`         | WHERE name LIKE ?%           |
| `EndingWith`   | `findByNameEndingWith`           | WHERE name LIKE %?           |
| `IgnoreCase`   | `findByNameIgnoreCase`           | WHERE LOWER(name) = LOWER(?) |
| `Between`      | `findByAgeBetween`               | WHERE age BETWEEN ? AND ?    |
| `LessThan`     | `findByAgeLessThan`              | WHERE age < ?                |
| `GreaterThan`  | `findByAgeGreaterThan`           | WHERE age > ?                |
| `In`           | `findByIdIn`                     | WHERE id IN (?, ?, ?)        |
| `NotNull`      | `findByEmailNotNull`             | WHERE email IS NOT NULL      |
| `IsNull`       | `findByEmailIsNull`              | WHERE email IS NULL          |
| `OrderBy`      | `findByNameOrderByCreatedAtDesc` | ORDER BY created_at DESC     |
| `And`          | `findByNameAndCity`              | WHERE name = ? AND city = ?  |
| `Or`           | `findByNameOrEmail`              | WHERE name = ? OR email = ?  |

---

## @Query — Write Your Own JPQL or SQL

When derived method names become too long or the query is complex, write it explicitly.

### JPQL — object-oriented query language

JPQL queries reference entity class names and field names, not table/column names.
Hibernate translates them to SQL.

```java
public interface CustomerRepository extends JpaRepository<Customer, Long> {

    // Simple JPQL
    @Query("SELECT c FROM Customer c WHERE c.nicNumber = :nic")
    Optional<Customer> findByNic(@Param("nic") String nic);

    // With JOIN — load addresses in the same query (avoids LazyInitializationException)
    @Query("SELECT c FROM Customer c LEFT JOIN FETCH c.addresses WHERE c.id = :id")
    Optional<Customer> findByIdWithAddresses(@Param("id") Long id);

    // With multiple joins
    @Query("""
        SELECT DISTINCT c FROM Customer c
        LEFT JOIN FETCH c.addresses
        LEFT JOIN FETCH c.mobileNumbers
        WHERE c.id = :id
        """)
    Optional<Customer> findByIdWithDetails(@Param("id") Long id);

    // Search with LIKE
    @Query("SELECT c FROM Customer c WHERE LOWER(c.name) LIKE LOWER(CONCAT('%', :name, '%'))")
    List<Customer> searchByName(@Param("name") String name);

    // Counting
    @Query("SELECT COUNT(c) FROM Customer c WHERE c.dateOfBirth < :date")
    long countBornBefore(@Param("date") LocalDate date);
}
```

### Native SQL — when you need DB-specific features

```java
// nativeQuery = true tells Spring to send the SQL directly to the DB
@Query(value = "SELECT * FROM customers WHERE nic_number = :nic", nativeQuery = true)
Optional<Customer> findByNicNative(@Param("nic") String nic);

// Native query with pagination
@Query(
    value = "SELECT * FROM customers WHERE city = :city",
    countQuery = "SELECT COUNT(*) FROM customers WHERE city = :city",
    nativeQuery = true
)
Page<Customer> findByCity(@Param("city") String city, Pageable pageable);
```

Use native queries sparingly — they bypass JPQL's database independence and
are harder to maintain. Prefer JPQL unless you need a DB-specific feature.

---

## @Modifying — Update and Delete Queries

By default, `@Query` is for SELECT. For UPDATE or DELETE, add `@Modifying`.

```java
// Bulk update — much faster than loading entities and updating one by one
@Modifying
@Query("UPDATE Customer c SET c.name = :name WHERE c.id = :id")
int updateNameById(@Param("id") Long id, @Param("name") String name);
// Returns int — number of rows affected

// Bulk delete
@Modifying
@Query("DELETE FROM Customer c WHERE c.dateOfBirth < :date")
int deleteInactiveBefore(@Param("date") LocalDate date);
```

`@Modifying` queries must run inside a `@Transactional` method.

### Clearing the Persistence Context after modification

`@Modifying` queries execute directly against the DB and bypass the Persistence Context.
If you load entities after a bulk update in the same transaction, the Persistence Context
may return stale data. Use `clearAutomatically = true` to clear it after the query runs.

```java
@Modifying(clearAutomatically = true)
@Query("UPDATE Customer c SET c.name = :name WHERE c.id = :id")
int updateNameById(@Param("id") Long id, @Param("name") String name);
```

---

## Pagination and Sorting

### Pageable — passing pagination parameters

```java
// Repository method — accepts Pageable, returns Page
Page<Customer> findAll(Pageable pageable);
Page<Customer> findByCity(String city, Pageable pageable);
```

```java
// Service — build a Pageable and call the repository
public Page<CustomerSummaryDTO> findAll(int page, int size, String sortBy) {

    Pageable pageable = PageRequest.of(
        page,                              // page number (zero-based)
        size,                              // page size
        Sort.by(sortBy).ascending()        // sort field and direction
    );

    return customerRepository.findAll(pageable)
            .map(customerMapper::toSummaryDTO);  // map each element
}
```

### Page — the result

`Page<T>` contains the data and pagination metadata.

```java
Page<Customer> result = customerRepository.findAll(pageable);

result.getContent()        // List<Customer> — the actual data
result.getTotalElements()  // total records matching the query
result.getTotalPages()     // total pages
result.getNumber()         // current page (zero-based)
result.getSize()           // page size
result.isFirst()           // is this the first page?
result.isLast()            // is this the last page?
result.hasNext()           // is there a next page?
```

### Sort — standalone sorting without pagination

```java
// Sort only, no pagination
List<Customer> findAll(Sort sort);

// Usage
Sort sort = Sort.by("name").ascending()
                .and(Sort.by("dateOfBirth").descending());

List<Customer> customers = customerRepository.findAll(sort);
```

---

## Projections — Selecting Specific Fields

By default, `findAll()` loads entire entities. For list views you often only need
a subset of fields. Projections let you select only what you need.

### Interface-based projection

```java
// Define an interface with getter methods for the fields you want
public interface CustomerSummary {
    Long getId();
    String getName();
    String getNicNumber();
}

// Repository returns the projection directly
List<CustomerSummary> findAllBy();

// Or with a derived query
List<CustomerSummary> findByCity(String city);
```

Spring generates a proxy that implements this interface and maps the query result to it.
Only the declared fields are fetched from the DB — no full entity is loaded.

### Class-based projection (DTO projection)

```java
// A record or class with a constructor matching the fields
public record CustomerSummaryDTO(Long id, String name, String nicNumber) {}

// JPQL constructor expression
@Query("SELECT new com.example.dto.CustomerSummaryDTO(c.id, c.name, c.nicNumber) FROM Customer c")
List<CustomerSummaryDTO> findAllSummaries();
```

Projections are important for list/table view endpoints where loading full entities
with all their relationships would be expensive.

---

## saveAll() for Batch Operations

When saving multiple entities at once, `saveAll()` is more efficient than looping
over `save()` — Spring Data batches them together.

```java
// Instead of this
for (Customer customer : customers) {
    customerRepository.save(customer);  // one query per customer
}

// Do this
customerRepository.saveAll(customers);  // batched — fewer round trips to DB
```

For true bulk inserts (thousands of records), configure Hibernate batch size in
`application.yml` to control how many inserts are batched per DB round trip.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50 # insert 50 rows per DB round trip
        order_inserts: true # group inserts by entity type for better batching
        order_updates: true
```
