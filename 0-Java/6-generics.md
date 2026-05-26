# 07 · Java — Generics

> Generics appear in every Spring Boot type signature: `JpaRepository<Customer, Long>`,
> `ResponseEntity<CustomerDTO>`, `Page<T>`, `Optional<T>`. This note explains what they
> mean, how to read them, and when to write your own.

---

## The Problem Generics Solve

Without generics, a list can hold any type of object — but you lose type safety.

```java
// Pre-generics (Java 1.4 and earlier)
List names = new ArrayList();
names.add("John");
names.add(42);          // no compile error — anything goes

String name = (String) names.get(0);  // cast required
String oops = (String) names.get(1);  // 💥 ClassCastException at runtime
```

With generics, the type is declared up front and enforced by the compiler:

```java
// With generics
List<String> names = new ArrayList<>();
names.add("John");
names.add(42);           // 💥 compile error — int is not a String

String name = names.get(0);  // no cast needed — compiler knows it is a String
```

Generics move type errors from **runtime** to **compile time** — bugs are caught before
the app runs.

---

## Reading Generic Type Declarations

The angle brackets `<T>` declare a **type parameter** — a placeholder for a real type
that is filled in when the class or method is used.

```java
// Declaration — T is the placeholder
public class Box<T> {
    private T value;

    public void set(T value) { this.value = value; }
    public T get()           { return value; }
}

// Usage — String fills in for T
Box<String> stringBox = new Box<>();
stringBox.set("Hello");
String result = stringBox.get();   // returns String — no cast

// Usage — Integer fills in for T
Box<Integer> intBox = new Box<>();
intBox.set(42);
Integer number = intBox.get();
```

`T` is just a convention. Any letter or word works, but conventions exist:

| Letter | Conventional meaning |
|--------|---------------------|
| `T` | Type (general purpose) |
| `E` | Element (collections) |
| `K` | Key (maps) |
| `V` | Value (maps) |
| `R` | Return type (functions) |
| `ID` | Identifier (Spring Data) |

---

## Generic Interfaces — How Spring Data Uses Them

`JpaRepository<T, ID>` is a generic interface. `T` is the entity type, `ID` is the
primary key type. When you extend it, you fill in the concrete types.

```java
// Spring Data's declaration (simplified)
public interface JpaRepository<T, ID> {
    Optional<T> findById(ID id);
    List<T> findAll();
    T save(T entity);
    void deleteById(ID id);
}

// Your usage — T=Customer, ID=Long
public interface CustomerRepository extends JpaRepository<Customer, Long> {
    // findById(Long id) → Optional<Customer>
    // findAll()         → List<Customer>
    // save(Customer c)  → Customer
}
```

When you write `extends JpaRepository<Customer, Long>`, Java substitutes every `T`
with `Customer` and every `ID` with `Long` throughout the entire interface.

```java
// Other familiar Spring generics
ResponseEntity<CustomerDTO>      // T = CustomerDTO — the response body type
Page<CustomerSummaryDTO>         // T = CustomerSummaryDTO — the page content type
Optional<Customer>               // T = Customer — the possibly-absent value
CompletableFuture<ImportResult>  // T = ImportResult — the async result type
```

---

## Generic Methods

A method can be generic independently of its class.

```java
public class ApiResponse<T> {
    private T data;

    // Generic static factory method — T is inferred from the argument
    public static <T> ApiResponse<T> success(T data) {
        ApiResponse<T> response = new ApiResponse<>();
        response.data = data;
        return response;
    }
}

// Usage — T is inferred as CustomerDTO
ApiResponse<CustomerDTO> r = ApiResponse.success(customerDTO);

// Usage — T is inferred as List<CustomerDTO>
ApiResponse<List<CustomerDTO>> r = ApiResponse.success(dtoList);
```

The `<T>` before the return type declares the method's own type parameter.
Java infers `T` from the argument you pass — you rarely need to specify it explicitly.

---

## Bounded Type Parameters — Adding Constraints

You can restrict what types are allowed using `extends`.

```java
// T must be a Number or a subclass of Number
public <T extends Number> double sum(List<T> numbers) {
    double total = 0;
    for (T n : numbers) {
        total += n.doubleValue();  // safe — T is guaranteed to be a Number
    }
    return total;
}

sum(List.of(1, 2, 3));       // T = Integer ✅
sum(List.of(1.5, 2.5));      // T = Double ✅
sum(List.of("a", "b"));      // 💥 compile error — String is not a Number
```

Multiple bounds with `&`:

```java
// T must implement both Comparable AND Serializable
public <T extends Comparable<T> & Serializable> T max(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;
}
```

In Spring Boot, you see bounded generics in:

```java
// Spring Data — T must be an entity, ID must be Serializable
public interface CrudRepository<T, ID extends Serializable> { ... }

// Comparator.comparing — key extractor must return a Comparable
Comparator.comparing(Customer::getName)
// Customer::getName returns String, which implements Comparable<String> ✅
```

---

## Wildcards — When You Don't Know the Exact Type

### ? — unknown type

```java
// Accepts a list of anything
public void printAll(List<?> items) {
    for (Object item : items) {
        System.out.println(item);
    }
}

printAll(List.of("a", "b"));    // ✅
printAll(List.of(1, 2, 3));     // ✅
```

### ? extends T — upper-bounded wildcard (read)

```java
// Accepts List<Number>, List<Integer>, List<Double> — anything that IS-A Number
public double sumAll(List<? extends Number> numbers) {
    return numbers.stream()
                  .mapToDouble(Number::doubleValue)
                  .sum();
}
```

Use `? extends T` when you only need to **read** from the collection.

### ? super T — lower-bounded wildcard (write)

```java
// Accepts List<Number>, List<Object> — anything that is a supertype of Integer
public void addNumbers(List<? super Integer> list) {
    list.add(1);
    list.add(2);
}
```

Use `? super T` when you only need to **write** to the collection.

> **Simple rule:** Producer Extends, Consumer Super (PECS).
> Reading from a collection → `? extends`.
> Writing to a collection → `? super`.
> In Spring Boot code you mostly encounter `? extends` in framework signatures.

---

## Writing Your Own Generic Classes

### Generic response wrapper (you already use this)

```java
// The ApiResponse class from your codebase
@Data
@AllArgsConstructor
@NoArgsConstructor
public class ApiResponse<T> {     // T = the type of the data field

    private boolean success;
    private T data;               // could be CustomerDTO, List<CustomerDTO>, Map<String, String>
    private String message;
    private LocalDateTime timestamp;

    public static <T> ApiResponse<T> success(T data) {
        return new ApiResponse<>(true, data, null, LocalDateTime.now());
    }

    public static <T> ApiResponse<T> error(String message) {
        return new ApiResponse<>(false, null, message, LocalDateTime.now());
    }
}
```

Because `T` is declared on the class, the same class handles every response type:

```java
ApiResponse<CustomerDTO>              // single entity response
ApiResponse<List<CustomerDTO>>        // list response
ApiResponse<PageResponse<CustomerDTO>> // paginated response
ApiResponse<Map<String, String>>      // validation error response
ApiResponse<Void>                     // no-body response (delete)
```

### Generic page response wrapper

```java
@Data
@AllArgsConstructor
@NoArgsConstructor
public class PageResponse<T> {        // T = content type

    private List<T> content;
    private int page;
    private int size;
    private long totalElements;
    private int totalPages;
    private boolean last;

    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(
            page.getContent(),        // List<T>
            page.getNumber(),
            page.getSize(),
            page.getTotalElements(),
            page.getTotalPages(),
            page.isLast()
        );
    }
}
```

---

## Type Erasure — Why Generics Disappear at Runtime

Generic type information exists only at compile time. At runtime, all `List<Customer>`,
`List<String>`, `List<Integer>` are just `List`. The JVM erases the type parameter.

```java
List<String> strings = new ArrayList<>();
List<Integer> ints   = new ArrayList<>();

System.out.println(strings.getClass() == ints.getClass());  // true — both are ArrayList
```

**Practical implication:** you cannot do `instanceof` with a generic type:

```java
// 💥 compile error — cannot check generic type at runtime
if (obj instanceof List<String>) { ... }

// ✅ check the raw type instead
if (obj instanceof List<?>) { ... }
```

You also cannot create a generic array directly:

```java
T[] array = new T[10];       // 💥 compile error
Object[] array = new Object[10];  // workaround
```

You rarely hit type erasure in day-to-day Spring Boot code. It matters most when
writing framework-level utility code.

---

## Quick Reference — How to Read Generic Signatures

```java
// JpaRepository<T, ID>
// "This is a repository for entities of type T identified by ID"
CustomerRepository extends JpaRepository<Customer, Long>

// Optional<T>
// "This either contains a T or is empty"
Optional<Customer> maybeCustomer = customerRepository.findById(id);

// ResponseEntity<T>
// "An HTTP response whose body is of type T"
ResponseEntity<CustomerDTO> response = ResponseEntity.ok(dto);
ResponseEntity<Void> noBody = ResponseEntity.noContent().build();

// Page<T>
// "A page of results where each result is a T"
Page<CustomerSummaryDTO> page = customerRepository.findAll(pageable);

// List<? extends T>
// "A list of T or any subtype of T — read only"

// <T> ApiResponse<T> success(T data)
// "A generic method — T is inferred from the argument you pass"
ApiResponse<CustomerDTO> r = ApiResponse.success(dto);   // T = CustomerDTO
```
