# 06 · Java 8 — Optional

> `Optional<T>` is used throughout Spring Boot — every `findById()` call returns one.
> Understanding it properly prevents `NullPointerException` and makes intent explicit.

---

## The Problem Optional Solves

Before `Optional`, a method that might not find a result returned `null`.
The caller had to remember to check for null — and often forgot.

```java
// Pre-Java 8 — returns null if not found
public Customer findById(Long id) {
    Customer customer = database.get(id);
    return customer;  // might be null
}

// Caller forgets to check — NullPointerException at runtime
Customer customer = findById(999L);
System.out.println(customer.getName());  // 💥 NullPointerException
```

`Optional<T>` makes the possibility of absence **explicit in the type**.
A method returning `Optional<Customer>` is telling you: "this may or may not exist —
you must handle both cases."

```java
// With Optional — the type signals that the result might be absent
public Optional<Customer> findById(Long id) {
    Customer customer = database.get(id);
    return Optional.ofNullable(customer);  // wraps null safely
}

// Caller is forced to deal with the empty case
Optional<Customer> result = findById(999L);
// You cannot just call result.getName() — Optional has no getName() method
// You must unwrap it first
```

---

## Creating an Optional

```java
// Of a known non-null value
Optional<String> name = Optional.of("John");
// Optional.of(null) throws NullPointerException — use ofNullable if value might be null

// Of a value that might be null
Optional<String> name = Optional.ofNullable(possiblyNullValue);
// If null → Optional.empty()
// If not null → Optional.of(value)

// Empty — represents absence
Optional<Customer> notFound = Optional.empty();
```

In practice, you rarely create `Optional` yourself except in repository return types
or utility methods. You mostly **receive** and **consume** them.

---

## Unwrapping — Getting the Value Out

There are several ways to get the value out of an `Optional`. They differ in what
they do when the `Optional` is empty.

### orElseThrow — throw an exception if absent (most common in services)

```java
// Throws NoSuchElementException if empty
Customer customer = optionalCustomer.orElseThrow();

// Throws your custom exception — this is the standard pattern in Spring Boot services
Customer customer = customerRepository.findById(id)
        .orElseThrow(() -> new CustomerNotFoundException(id));
```

This is the most common pattern. If the entity does not exist, throw a custom exception
that the global exception handler maps to a 404 response.

### orElse — return a default value if absent

```java
// Returns the default if empty
String city = optionalCity.orElse("Unknown");

// Watch out: orElse always evaluates the default expression, even if not needed
// If the default is expensive to create, use orElseGet instead
Customer customer = optionalCustomer.orElse(new Customer());   // new Customer() always called
```

### orElseGet — call a supplier for the default (lazy evaluation)

```java
// The supplier is only called if the Optional is empty
Customer customer = optionalCustomer.orElseGet(() -> createDefaultCustomer());

// Equivalent — method reference form
Customer customer = optionalCustomer.orElseGet(CustomerService::createDefault);
```

Use `orElseGet` instead of `orElse` when the default value is expensive to produce
(DB call, complex object construction).

### get — unsafe, avoid in production code

```java
// Throws NoSuchElementException if empty — equivalent to calling .get() on null
Customer customer = optionalCustomer.get();  // dangerous — do not use this
```

Never call `.get()` directly. It defeats the purpose of `Optional` — you still get
a runtime exception, just a different one. Always use `orElseThrow`, `orElse`, or `orElseGet`.

---

## Checking Presence

```java
Optional<Customer> result = customerRepository.findById(id);

// Check if a value is present
if (result.isPresent()) {
    Customer customer = result.get();  // safe here — you just checked
}

// Check if empty
if (result.isEmpty()) {
    // Java 11+ — equivalent to !isPresent()
}

// ifPresent — run an action only if value exists
result.ifPresent(customer -> emailService.sendWelcome(customer.getEmail()));

// ifPresentOrElse — Java 9+
result.ifPresentOrElse(
    customer -> emailService.sendWelcome(customer.getEmail()),
    () -> log.warn("Customer not found")
);
```

> Prefer the transformation methods (`map`, `orElseThrow`) over explicit `isPresent()` checks.
> They lead to more concise and readable code.

---

## Transforming — map and flatMap

### map — transform the value inside if present

```java
// Get the name from an Optional<Customer>
Optional<String> name = optionalCustomer.map(Customer::getName);
// If optionalCustomer is empty → name is also empty
// If optionalCustomer has a value → name has the customer's name

// Chained transformations
Optional<String> upperName = customerRepository.findById(id)
        .map(Customer::getName)
        .map(String::toUpperCase);

// Extract and use a nested value
String city = customerRepository.findById(id)
        .map(Customer::getCity)
        .orElse("Unknown");
```

### filter — keep the value only if it matches a condition

```java
// Return the customer only if they are active
Optional<Customer> activeCustomer = optionalCustomer
        .filter(c -> c.isActive());
// If customer is present but not active → returns empty Optional
// If customer is present and active → returns the same Optional
```

### flatMap — use when the transformation itself returns an Optional

```java
// map would give Optional<Optional<Address>>
// flatMap flattens it to Optional<Address>
Optional<Address> primaryAddress = optionalCustomer
        .flatMap(Customer::getPrimaryAddress);
// getPrimaryAddress() returns Optional<Address>
```

---

## Common Patterns in Spring Boot

### Pattern 1 — Find or throw (service layer)

```java
@Service
public class CustomerService {

    public CustomerDTO findById(Long id) {
        return customerRepository.findById(id)
                .map(customerMapper::toDTO)                           // transform if present
                .orElseThrow(() -> new CustomerNotFoundException(id)); // throw if absent
    }
}
```

This is the most common pattern in service methods. One fluent chain:
load → transform → or throw.

### Pattern 2 — Find or create default

```java
public CustomerDTO findByNicOrDefault(String nic) {
    return customerRepository.findByNicNumber(nic)
            .map(customerMapper::toDTO)
            .orElse(CustomerDTO.empty());
}
```

### Pattern 3 — Conditional action

```java
// Send welcome email only if customer has an email address
customerRepository.findById(id)
        .map(Customer::getEmail)
        .filter(email -> !email.isBlank())
        .ifPresent(emailService::sendWelcome);
```

### Pattern 4 — Existence check

```java
// Check if NIC exists before creating a new customer
if (customerRepository.findByNicNumber(dto.getNicNumber()).isPresent()) {
    throw new DuplicateNicException(dto.getNicNumber());
}

// Cleaner — use the derived method directly
if (customerRepository.existsByNicNumber(dto.getNicNumber())) {
    throw new DuplicateNicException(dto.getNicNumber());
}
```

---

## What NOT to Do With Optional

### Do not use Optional as a field in an entity or DTO

`Optional` is designed for return types only. Using it as a field causes issues with
serialisation (Jackson) and JPA.

```java
// BAD
@Entity
public class Customer {
    private Optional<String> email;  // do not do this
}

// GOOD — nullable field, handle null at the call site
@Entity
public class Customer {
    private String email;  // nullable — just return an Optional<String> from a method if needed
}
```

### Do not pass Optional as a method parameter

```java
// BAD — forces callers to wrap values unnecessarily
public void process(Optional<Customer> customer) { ... }

// GOOD — use overloads or nullable params
public void process(Customer customer) { ... }
```

### Do not use Optional.isPresent() followed by .get()

```java
// BAD — verbose, defeats the purpose
if (result.isPresent()) {
    Customer c = result.get();
    return customerMapper.toDTO(c);
}
return null;

// GOOD — use map + orElse
return result.map(customerMapper::toDTO).orElse(null);
```

---

## Quick Reference

| Method | Empty Optional | Non-empty Optional |
|---|---|---|
| `orElseThrow()` | throws `NoSuchElementException` | returns value |
| `orElseThrow(supplier)` | throws supplied exception | returns value |
| `orElse(default)` | returns default | returns value |
| `orElseGet(supplier)` | calls supplier, returns result | returns value |
| `get()` | throws `NoSuchElementException` | returns value |
| `isPresent()` | `false` | `true` |
| `isEmpty()` | `true` | `false` |
| `ifPresent(consumer)` | does nothing | runs consumer |
| `map(function)` | returns empty | returns `Optional` of result |
| `flatMap(function)` | returns empty | returns result (already an `Optional`) |
| `filter(predicate)` | returns empty | returns empty or same, based on predicate |
