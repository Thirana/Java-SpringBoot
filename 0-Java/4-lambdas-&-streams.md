# 05 · Java 8 — Lambdas, Method References & Streams

> These three features are used throughout Spring Boot code — service methods, repository
> calls, DTO mapping, and more. Every example in the Spring MVC and Data Access notes uses
> them. This note explains what they are and how to read and write them confidently.

---

## The Problem They Solve

Before Java 8, passing behaviour (logic) between methods required anonymous inner classes —
verbose boilerplate that obscured what the code was actually doing.

```java
// Pre-Java 8 — anonymous inner class to sort a list
List<Customer> customers = ...;
Collections.sort(customers, new Comparator<Customer>() {
    @Override
    public int compare(Customer a, Customer b) {
        return a.getName().compareTo(b.getName());
    }
});
```

Java 8 introduced lambdas to express the same idea in one line:

```java
// Java 8 — lambda
customers.sort((a, b) -> a.getName().compareTo(b.getName()));
```

Same logic, a fraction of the code.

---

## Lambdas — Anonymous Functions

A lambda is a short, anonymous function you can pass around like a value.

### Syntax

```java
// Full form
(parameters) -> { body; return value; }

// Single expression — braces and return keyword can be omitted
(parameters) -> expression

// No parameters
() -> expression

// Single parameter — parentheses optional
parameter -> expression
```

### Examples

```java
// No parameters
Runnable r = () -> System.out.println("Hello");

// One parameter — parentheses optional
names.forEach(name -> System.out.println(name));

// Two parameters
Comparator<String> comp = (a, b) -> a.compareTo(b);

// Multi-line body
Comparator<Customer> byAge = (a, b) -> {
    int result = a.getDateOfBirth().compareTo(b.getDateOfBirth());
    return result;
};
```

---

## Functional Interfaces — What Lambdas Implement

A lambda is always an implementation of a **functional interface** — an interface with
exactly one abstract method. Java provides several built-in ones in `java.util.function`.

### The four most common

```java
// Runnable — takes nothing, returns nothing
Runnable r = () -> System.out.println("Running");
r.run();

// Consumer<T> — takes one value, returns nothing
Consumer<String> print = name -> System.out.println(name);
print.accept("John");

// Supplier<T> — takes nothing, returns a value
Supplier<Customer> factory = () -> new Customer();

// Function<T, R> — takes T, returns R
Function<String, Integer> length = str -> str.length();
int len = length.apply("hello");  // 5

// Predicate<T> — takes T, returns boolean
Predicate<String> isLong = str -> str.length() > 10;
boolean result = isLong.test("Hello World");  // true
```

### BiFunction, BiConsumer — two input versions

```java
BiFunction<String, Integer, String> repeat = (str, n) -> str.repeat(n);
repeat.apply("ha", 3);  // "hahaha"
```

You rarely write functional interfaces yourself — you just pass lambdas wherever
a method expects one of these types.

---

## Where You See Lambdas in Spring Boot

```java
// Service — mapping a list of entities to DTOs
List<CustomerDTO> dtos = customers.stream()
        .map(customer -> customerMapper.toDTO(customer))
        .collect(Collectors.toList());

// Service — filtering
List<Customer> adults = customers.stream()
        .filter(c -> c.getAge() >= 18)
        .collect(Collectors.toList());

// Repository — orElseThrow
Customer customer = customerRepository.findById(id)
        .orElseThrow(() -> new CustomerNotFoundException(id));

// forEach on a collection
customers.forEach(c -> emailService.sendWelcome(c.getEmail()));
```

---

## Method References — Shorthand for Simple Lambdas

A method reference is a shorter way to write a lambda that just calls a single method.

```
lambda:            x -> someMethod(x)
method reference:  ClassName::someMethod
```

### Four forms

```java
// 1. Static method reference
// lambda:   str -> Integer.parseInt(str)
// shorthand:
Function<String, Integer> parse = Integer::parseInt;

// 2. Instance method on a specific object
String prefix = "Hello, ";
// lambda:   str -> prefix.concat(str)
// shorthand:
Function<String, String> greet = prefix::concat;

// 3. Instance method on an arbitrary instance of a type
// lambda:   str -> str.toUpperCase()
// shorthand:
Function<String, String> upper = String::toUpperCase;

// 4. Constructor reference
// lambda:   () -> new Customer()
// shorthand:
Supplier<Customer> factory = Customer::new;
```

### Where you see method references in Spring Boot

```java
// Mapper method — toDTO is an instance method on customerMapper
customers.stream()
         .map(customerMapper::toDTO)      // instead of c -> customerMapper.toDTO(c)
         .collect(Collectors.toList());

// Getter as a key extractor
customers.sort(Comparator.comparing(Customer::getName));

// Constructor reference for mapping
List<String> names = ...;
List<CustomerDTO> dtos = names.stream()
                              .map(CustomerDTO::new)   // calls CustomerDTO(String name)
                              .collect(Collectors.toList());

// forEach
customers.forEach(emailService::sendWelcome);  // instead of c -> emailService.sendWelcome(c)
```

Method references are purely stylistic — they are exactly equivalent to their lambda form.
Use whichever is more readable. Method references shine when the lambda does nothing except
call one method with the input.

---

## Stream API — Processing Collections

A `Stream<T>` is a pipeline for processing sequences of data. You take a collection,
apply a series of operations, and produce a result — without modifying the original collection.

```
Source          Intermediate Operations          Terminal Operation
───────         ──────────────────────────       ──────────────────
list.stream() → .filter(…) → .map(…) → .sorted() → .collect(…)
                 lazy, chainable                    triggers execution
```

Key points:
- Streams are **lazy** — intermediate operations do nothing until a terminal operation is called
- Streams are **not reusable** — once consumed, you cannot iterate them again
- Streams do **not modify** the original collection

### Creating a stream

```java
List<Customer> customers = List.of(...);

// From a collection
Stream<Customer> stream = customers.stream();

// From individual values
Stream<String> stream = Stream.of("a", "b", "c");

// Empty stream
Stream<Customer> empty = Stream.empty();
```

---

## Intermediate Operations — Transform the Pipeline

These operations return a new `Stream`. Nothing executes until a terminal operation is called.

### filter — keep elements matching a condition

```java
// Keep only active customers
List<Customer> active = customers.stream()
        .filter(c -> c.isActive())
        .collect(Collectors.toList());

// Chained filters
List<Customer> result = customers.stream()
        .filter(c -> c.getCity().equals("Colombo"))
        .filter(c -> c.getAge() > 18)
        .collect(Collectors.toList());
```

### map — transform each element

```java
// Customer → CustomerDTO
List<CustomerDTO> dtos = customers.stream()
        .map(c -> customerMapper.toDTO(c))
        .collect(Collectors.toList());

// Extract a field from each object
List<String> names = customers.stream()
        .map(Customer::getName)
        .collect(Collectors.toList());

// Transform type — entity IDs to Long
List<Long> ids = customers.stream()
        .map(Customer::getId)
        .collect(Collectors.toList());
```

### flatMap — flatten nested collections

```java
// Each customer has a list of addresses. Get all addresses as a flat list.
List<Address> allAddresses = customers.stream()
        .flatMap(c -> c.getAddresses().stream())   // Stream<List<Address>> → Stream<Address>
        .collect(Collectors.toList());
```

### sorted — sort elements

```java
// Sort by name alphabetically
List<Customer> sorted = customers.stream()
        .sorted(Comparator.comparing(Customer::getName))
        .collect(Collectors.toList());

// Reverse order
List<Customer> sorted = customers.stream()
        .sorted(Comparator.comparing(Customer::getName).reversed())
        .collect(Collectors.toList());
```

### distinct — remove duplicates

```java
List<String> cities = customers.stream()
        .map(Customer::getCity)
        .distinct()
        .collect(Collectors.toList());
```

### limit / skip — pagination-like operations

```java
List<Customer> first10 = customers.stream()
        .limit(10)
        .collect(Collectors.toList());

List<Customer> skip5 = customers.stream()
        .skip(5)
        .collect(Collectors.toList());
```

---

## Terminal Operations — Produce a Result

Terminal operations trigger execution of the pipeline and produce a result.

### collect — gather into a collection

```java
// → List
List<CustomerDTO> list = stream.collect(Collectors.toList());

// → Set (removes duplicates)
Set<String> cities = stream.collect(Collectors.toSet());

// → Map (key → value)
Map<Long, Customer> byId = customers.stream()
        .collect(Collectors.toMap(Customer::getId, c -> c));

// → Map with DTO value
Map<Long, CustomerDTO> byId = customers.stream()
        .collect(Collectors.toMap(
            Customer::getId,
            customerMapper::toDTO
        ));

// → Group by a field
Map<String, List<Customer>> byCity = customers.stream()
        .collect(Collectors.groupingBy(Customer::getCity));

// → Joined string
String names = customers.stream()
        .map(Customer::getName)
        .collect(Collectors.joining(", "));   // "John, Jane, Bob"
```

### forEach — run an action on each element

```java
customers.stream()
         .forEach(c -> emailService.sendWelcome(c.getEmail()));

// For simple cases, use the collection's own forEach — no .stream() needed
customers.forEach(c -> emailService.sendWelcome(c.getEmail()));
```

### findFirst / findAny — get one element

```java
// Returns Optional<T> — the element may not exist
Optional<Customer> first = customers.stream()
        .filter(c -> c.getName().startsWith("J"))
        .findFirst();
```

### count — how many elements match

```java
long count = customers.stream()
        .filter(c -> c.getCity().equals("Colombo"))
        .count();
```

### anyMatch / allMatch / noneMatch — test conditions

```java
// Is there at least one customer in Colombo?
boolean hasColombo = customers.stream()
        .anyMatch(c -> c.getCity().equals("Colombo"));

// Are all customers active?
boolean allActive = customers.stream()
        .allMatch(Customer::isActive);

// Are no customers under 18?
boolean noMinors = customers.stream()
        .noneMatch(c -> c.getAge() < 18);
```

### min / max — find extreme values

```java
Optional<Customer> youngest = customers.stream()
        .min(Comparator.comparing(Customer::getDateOfBirth));

Optional<Customer> oldest = customers.stream()
        .max(Comparator.comparing(Customer::getDateOfBirth));
```

### reduce — combine elements into one value

```java
// Sum of all ages
int totalAge = customers.stream()
        .map(Customer::getAge)
        .reduce(0, Integer::sum);
```

---

## Putting It All Together — Real Spring Boot Examples

### Service method — find all customers in a city, return DTOs

```java
public List<CustomerDTO> findByCity(String city) {
    return customerRepository.findAll()
            .stream()
            .filter(c -> c.getCity().equalsIgnoreCase(city))
            .map(customerMapper::toDTO)
            .collect(Collectors.toList());
}
```

### Service method — build a map of ID to DTO for lookup

```java
public Map<Long, CustomerDTO> findAllAsMap() {
    return customerRepository.findAll()
            .stream()
            .collect(Collectors.toMap(
                Customer::getId,
                customerMapper::toDTO
            ));
}
```

### Service method — collect all mobile numbers from a customer

```java
private List<String> extractMobileNumbers(Customer customer) {
    return customer.getMobileNumbers()
            .stream()
            .map(MobileNumber::getNumber)
            .collect(Collectors.toList());
}
```

### Check if NIC exists before saving

```java
boolean exists = customerRepository.findAll()
        .stream()
        .anyMatch(c -> c.getNicNumber().equals(dto.getNicNumber()));

if (exists) throw new DuplicateNicException(dto.getNicNumber());
```

> In practice, use `customerRepository.existsByNicNumber()` instead of streaming all records.
> The stream example above is for illustration — always push filtering to the DB via the repository.

---

## Quick Reference

| Operation | What it does | Returns |
|---|---|---|
| `filter(predicate)` | Keep matching elements | `Stream<T>` |
| `map(function)` | Transform each element | `Stream<R>` |
| `flatMap(function)` | Flatten nested streams | `Stream<R>` |
| `sorted(comparator)` | Sort elements | `Stream<T>` |
| `distinct()` | Remove duplicates | `Stream<T>` |
| `limit(n)` | Keep first n elements | `Stream<T>` |
| `skip(n)` | Skip first n elements | `Stream<T>` |
| `collect(collector)` | Gather into collection | `List`, `Set`, `Map` |
| `forEach(consumer)` | Run action on each | `void` |
| `findFirst()` | First matching element | `Optional<T>` |
| `count()` | Number of elements | `long` |
| `anyMatch(predicate)` | At least one matches | `boolean` |
| `allMatch(predicate)` | All match | `boolean` |
| `noneMatch(predicate)` | None match | `boolean` |
| `min/max(comparator)` | Extreme value | `Optional<T>` |
