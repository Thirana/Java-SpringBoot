# 19 · Transactions

---

## What a Transaction Is

A transaction is a unit of work that is treated as a single operation — either
everything inside it succeeds and is committed to the database, or everything fails
and is rolled back as if nothing happened.

```
Without transactions:
  Step 1: Deduct $100 from account A  ✅
  Step 2: Add $100 to account B       💥 fails
  Result: $100 is lost — data is corrupted

With transactions:
  Step 1: Deduct $100 from account A  ✅
  Step 2: Add $100 to account B       💥 fails
  Rollback: Step 1 is undone
  Result: Both accounts unchanged — data is consistent
```

Transactions enforce the **ACID** properties:

| Property        | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| **Atomicity**   | All operations succeed or all are rolled back            |
| **Consistency** | DB moves from one valid state to another valid state     |
| **Isolation**   | Concurrent transactions do not interfere with each other |
| **Durability**  | Committed changes survive crashes and restarts           |

---

## @Transactional — The Core Annotation

Spring manages transactions through the `@Transactional` annotation using AOP
(Aspect-Oriented Programming). When you annotate a method, Spring wraps it in a proxy
that opens a transaction before the method runs and commits or rolls back when it finishes.

```java
@Service
public class CustomerService {

    @Transactional
    public CustomerDTO create(CustomerCreateDTO dto) {
        // Transaction opened here by Spring proxy

        Customer customer = new Customer();
        customer.setName(dto.getName());
        customerRepository.save(customer);

        // If an exception is thrown here, the save above is rolled back

        emailService.sendWelcome(customer.getEmail());

        // Transaction committed here — everything above is saved to DB
        return customerMapper.toDTO(customer);
    }
}
```

### How the proxy works

```
Caller calls customerService.create(dto)
          ↓
Spring AOP proxy intercepts the call
          ↓
Proxy opens a transaction (BEGIN)
          ↓
Proxy calls the real create() method
          ↓
Method runs — all DB operations join this transaction
          ↓
Method returns normally → Proxy commits (COMMIT)
Method throws RuntimeException → Proxy rolls back (ROLLBACK)
```

This is why `@Transactional` only works when the method is called from outside the bean.
Calling a `@Transactional` method from another method in the same class bypasses the proxy
and no transaction is started — a common mistake covered at the end of this note.

---

## Where to Put @Transactional

### On service methods — the correct place

```java
@Service
public class CustomerService {

    // Read operations — use readOnly for performance
    @Transactional(readOnly = true)
    public CustomerDTO findById(Long id) {
        return customerRepository.findById(id)
                .map(customerMapper::toDTO)
                .orElseThrow(() -> new CustomerNotFoundException(id));
    }

    // Write operations — full transaction
    @Transactional
    public CustomerDTO create(CustomerCreateDTO dto) { ... }

    @Transactional
    public CustomerDTO update(Long id, CustomerUpdateDTO dto) { ... }

    @Transactional
    public void delete(Long id) { ... }
}
```

### On the class — applies to all methods

```java
@Service
@Transactional(readOnly = true)   // default for all methods
public class CustomerService {

    public CustomerDTO findById(Long id) { ... }     // inherits readOnly = true

    @Transactional                // overrides class-level for write operations
    public CustomerDTO create(CustomerCreateDTO dto) { ... }
}
```

Annotating the class with `readOnly = true` and overriding individual write methods
is a clean pattern — it makes the intent explicit and ensures reads never accidentally
acquire write locks.

### Do not put @Transactional on controllers or repositories

Controllers should not manage transactions — that is the service layer's responsibility.
Spring Data repositories have their own `@Transactional` internally for individual
operations. When you call `save()` or `findById()`, they run in their own transaction
unless a transaction is already active (in which case they join it).

---

## readOnly = true — Performance Optimisation for Reads

```java
@Transactional(readOnly = true)
public List<CustomerSummaryDTO> findAll(Pageable pageable) { ... }
```

Setting `readOnly = true`:

- Tells Hibernate to skip dirty checking — no need to track entity changes
- Allows the database to optimise the query (read replicas, no row locking)
- Makes the intent of the method explicit — nothing should be written here
- Does not prevent reads from being executed, only signals intent to the framework

Use it on every method that only reads data. It is a cheap optimisation with no downside.

---

## Rollback Behaviour

By default, Spring only rolls back on **unchecked exceptions** (`RuntimeException` and
its subclasses). Checked exceptions do not trigger a rollback by default.

```java
@Transactional
public void process() throws IOException {
    customerRepository.save(customer);

    throw new IOException("file not found");
    // IOException is checked → transaction COMMITS even though exception was thrown
    // The save above is persisted — probably not what you want
}
```

### Forcing rollback on checked exceptions

```java
@Transactional(rollbackFor = Exception.class)   // rollback on any exception
public void process() throws IOException { ... }

@Transactional(rollbackFor = { IOException.class, SQLException.class })
public void process() throws IOException { ... }
```

### Preventing rollback on specific runtime exceptions

```java
@Transactional(noRollbackFor = CustomerNotFoundException.class)
public void process(Long id) {
    // CustomerNotFoundException thrown here — transaction still commits
}
```

In Spring Boot, since you use `RuntimeException` subclasses for everything (as
covered in the exception handling notes), the default behaviour is fine for most cases.

---

## Propagation — What Happens When Transactions Nest

Propagation defines how a transaction behaves when a transactional method is called
from within another transactional method.

```java
@Transactional
public void outer() {
    // transaction A is active
    inner();   // what happens to transaction A here?
}

@Transactional(propagation = Propagation.???)
public void inner() { ... }
```

### The important propagation types

**REQUIRED (default)**
Join the existing transaction if one exists. Create a new one if not.
This is the right default — most methods should just join whatever transaction is active.

```java
@Transactional(propagation = Propagation.REQUIRED)  // default — same as @Transactional
public void inner() {
    // joins outer()'s transaction
    // if inner() rolls back, the entire transaction rolls back
}
```

**REQUIRES_NEW**
Always create a new transaction. Suspend the existing one if there is one.
The new transaction commits or rolls back independently.

```java
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void logAuditEvent(AuditEvent event) {
    // runs in its own separate transaction
    // even if the outer transaction rolls back, this audit log is saved
    auditRepository.save(event);
}
```

Use `REQUIRES_NEW` when the inner operation must succeed regardless of what happens
in the outer transaction — audit logging, sending notifications.

**NOT_SUPPORTED**
Suspend the existing transaction and run without one.
Useful for operations that must not run inside a transaction (certain batch operations).

**NEVER**
Throw an exception if a transaction is already active.
Useful to assert that certain code never runs transactionally.

**SUPPORTS**
Join the transaction if one exists, run without one if not.

**MANDATORY**
Must run inside an existing transaction. Throw an exception if there is none.

In practice, you use `REQUIRED` (default) for almost everything and `REQUIRES_NEW`
for independent operations like audit logging.

---

## Isolation Levels — Handling Concurrent Transactions

Isolation defines how much one transaction can see of another concurrent transaction's
uncommitted changes.

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public CustomerDTO findById(Long id) { ... }
```

| Level              | Dirty Read | Non-Repeatable Read | Phantom Read |
| ------------------ | ---------- | ------------------- | ------------ |
| `READ_UNCOMMITTED` | possible   | possible            | possible     |
| `READ_COMMITTED`   | prevented  | possible            | possible     |
| `REPEATABLE_READ`  | prevented  | prevented           | possible     |
| `SERIALIZABLE`     | prevented  | prevented           | prevented    |

**Dirty read** — reading data another transaction wrote but not yet committed.
**Non-repeatable read** — reading the same row twice gets different values because
another transaction updated it between reads.
**Phantom read** — running the same query twice gets different rows because another
transaction inserted or deleted rows between reads.

`DEFAULT` — uses the database's default isolation level.
MariaDB's default is `REPEATABLE_READ` which prevents dirty reads and non-repeatable
reads and is sufficient for most applications.

In practice, you rarely set isolation level explicitly. Let the DB default handle it
and only change it for specific cases where you have a known concurrency problem.

---

## Optimistic Locking — @Version

Optimistic locking protects against **lost updates** when two transactions read and then
modify the same record concurrently.

```
Transaction A:  reads Customer id=1  (name="John",  version=1)
Transaction B:  reads Customer id=1  (name="John",  version=1)

Transaction A:  updates name="Jane"  → version becomes 2  ✅ committed
Transaction B:  tries to update name="Bob" with version=1
                → Hibernate: version mismatch (DB has 2, you have 1)
                → throws OptimisticLockException                   ❌
```

Without locking, both updates would succeed and Transaction A's work would be silently overwritten.

### Adding @Version to an entity

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    @Version                          // Hibernate manages this automatically
    private Long version;             // incremented on every UPDATE
}
```

The `version` column must exist in the DB table. Hibernate reads it on load and
checks it before every UPDATE. You never set it manually — Hibernate owns it.

```sql
-- What Hibernate generates for an update
UPDATE customers
SET name = 'Jane', version = 2
WHERE id = 1 AND version = 1   ← version check is part of the WHERE clause
-- If 0 rows affected → version changed → OptimisticLockException
```

### Handling OptimisticLockException

```java
@ExceptionHandler(OptimisticLockException.class)
public ResponseEntity<ApiResponse<Void>> handleOptimisticLock(OptimisticLockException ex) {
    return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(ApiResponse.error("Record was modified by another request. Please retry."));
}
```

Return 409 Conflict — the client should re-fetch the resource and retry the operation.

### Optimistic vs Pessimistic Locking

| | Optimistic | Pessimistic |
|---|---|---|
| Mechanism | Version check on UPDATE | DB row lock on SELECT |
| Conflicts | Detected at commit time | Prevented at read time |
| Performance | Better (no DB locks held) | Worse (locks block other reads) |
| Use when | Conflicts are rare | Conflicts are frequent |
| Spring annotation | `@Version` | `@Lock(LockModeType.PESSIMISTIC_WRITE)` |

Optimistic locking is the right default for most web applications. Use pessimistic locking
only when you know concurrent modifications are frequent and retrying is expensive.

---

## Common Mistakes

### Self-invocation — calling @Transactional from the same class

```java
@Service
public class CustomerService {

    public void processAll() {
        // BAD — calling a @Transactional method on 'this' bypasses the Spring proxy
        // No transaction is started
        this.create(dto);

        // Also BAD — same problem
        create(dto);
    }

    @Transactional
    public void create(CustomerCreateDTO dto) { ... }
}
```

The proxy wraps the bean, not the internal object. Calling `this.create()` goes
directly to the method, skipping the proxy entirely.

Fix: move the called method to a separate service class and inject it.

```java
@Service
public class CustomerService {

    private final CustomerWriteService customerWriteService;

    public void processAll(List<CustomerCreateDTO> dtos) {
        dtos.forEach(customerWriteService::create);  // goes through the proxy ✅
    }
}
```

### @Transactional on private methods

Spring's AOP proxy cannot intercept private methods. `@Transactional` on a private
method is silently ignored.

```java
@Transactional          // ignored — this method is private
private void saveCustomer(Customer customer) { ... }
```

Always put `@Transactional` on public methods.

### Transaction not rolling back because exception is caught

```java
@Transactional
public void create(CustomerCreateDTO dto) {
    try {
        customerRepository.save(customer);
        riskyOperation();
    } catch (Exception e) {
        log.error("Failed", e);
        // Exception is swallowed — Spring never sees it
        // Transaction commits even though something went wrong
    }
}
```

If you catch an exception and do not rethrow it, Spring does not know a failure
occurred and commits the transaction. Either rethrow or mark for rollback manually.

```java
catch (Exception e) {
    TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
    log.error("Failed", e);
}
```

### Accessing lazy collections outside @Transactional

Covered in note 17 — accessing a lazy-loaded collection after the transaction ends
throws `LazyInitializationException`. Ensure all lazy access happens within the
transactional boundary.
