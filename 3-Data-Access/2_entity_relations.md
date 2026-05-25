# 17 · Entity Relationships

---

## The Four Relationship Types

JPA provides four annotations to map relationships between entities.
Each maps to a standard relational database pattern.

```
@OneToOne    — one record relates to exactly one other record
@OneToMany   — one record relates to many records
@ManyToOne   — many records relate to one record
@ManyToMany  — many records relate to many records
```

---

## Owning Side vs Inverse Side

This is the most important concept to understand before looking at each relationship type.

In a relational database, a relationship is defined by a foreign key column. That column
lives in exactly one table. JPA needs to know which entity is responsible for managing
that foreign key — this is the **owning side**.

The other entity is the **inverse side**. It uses `mappedBy` to point back to the field
on the owning side. `mappedBy` tells JPA "the relationship is already defined over there,
do not create another foreign key column here".

```
Owning side   → has the foreign key column → no mappedBy
Inverse side  → references the owning side → has mappedBy
```

Getting this wrong causes Hibernate to create duplicate foreign key columns or
a redundant join table.

---

## @OneToMany and @ManyToOne

The most common relationship. A Customer has many Addresses. An Address belongs to
one Customer.

The foreign key (`customer_id`) lives in the `addresses` table — so `Address` is the
owning side and `Customer` is the inverse side.

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Inverse side — mappedBy points to the field in Address that owns the relationship
    @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Address> addresses = new ArrayList<>();
}

@Entity
public class Address {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String addressLine1;
    private String city;

    // Owning side — this field controls the foreign key column
    @ManyToOne
    @JoinColumn(name = "customer_id", nullable = false)
    private Customer customer;
}
```

`@JoinColumn` customises the foreign key column name. If omitted, Hibernate generates
a name automatically.

---

## @OneToOne

One entity relates to exactly one other entity. The foreign key can live on either side.
Whichever side has `@JoinColumn` is the owning side.

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Owning side — foreign key (passport_id) lives in the customers table
    @OneToOne(cascade = CascadeType.ALL)
    @JoinColumn(name = "passport_id")
    private Passport passport;
}

@Entity
public class Passport {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String passportNumber;

    // Inverse side
    @OneToOne(mappedBy = "passport")
    private Customer customer;
}
```

---

## @ManyToMany

Many customers can have many family members (who are also customers).
JPA handles this with a join table — a separate table that holds pairs of IDs.

```java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    // Owning side — defines the join table
    @ManyToMany
    @JoinTable(
        name = "customer_family",
        joinColumns = @JoinColumn(name = "customer_id"),
        inverseJoinColumns = @JoinColumn(name = "family_member_id")
    )
    private List<Customer> familyMembers = new ArrayList<>();

    // Inverse side — mappedBy points to the field above
    @ManyToMany(mappedBy = "familyMembers")
    private List<Customer> memberOf = new ArrayList<>();
}
```

The `customer_family` join table will have two columns: `customer_id` and
`family_member_id`. No entity class is needed for this table — JPA manages it.

---

## CascadeType — Propagating Operations

Cascade defines what happens to related entities when you perform an operation
on the parent entity.

```java
@OneToMany(mappedBy = "customer", cascade = CascadeType.ALL)
private List<Address> addresses;
```

| CascadeType | What it does                                  |
| ----------- | --------------------------------------------- |
| `PERSIST`   | Saving the parent also saves new children     |
| `MERGE`     | Updating the parent also updates children     |
| `REMOVE`    | Deleting the parent also deletes children     |
| `REFRESH`   | Refreshing the parent also refreshes children |
| `DETACH`    | Detaching the parent also detaches children   |
| `ALL`       | All of the above                              |

```java
// With CascadeType.ALL
Customer customer = new Customer();
customer.setName("John");

Address address = new Address();
address.setCity("Colombo");
address.setCustomer(customer);

customer.getAddresses().add(address);

customerRepository.save(customer);
// Saves the Customer AND the Address in one call
// Without cascade, you would need to save Address separately
```

Use `CascadeType.ALL` for collections that belong exclusively to the parent
and have no meaning without it (addresses, phone numbers).

Do not use cascade on `@ManyToMany` — it can cause unintended deletions.
If you delete a Customer, you do not want to delete their family members
since those are independent customers.

---

## orphanRemoval — Deleting Children With No Parent

When `orphanRemoval = true`, if a child entity is removed from the parent's collection,
Hibernate automatically deletes it from the database.

```java
@OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, orphanRemoval = true)
private List<Address> addresses;
```

```java
@Transactional
public void removeAddress(Long customerId, Long addressId) {
    Customer customer = customerRepository.findById(customerId).orElseThrow();

    // Remove from the collection
    customer.getAddresses().removeIf(a -> a.getId().equals(addressId));

    // orphanRemoval = true → Hibernate detects the address is no longer in the collection
    // → generates DELETE for that address when transaction commits
    // No need to call addressRepository.delete()
}
```

Without `orphanRemoval`, removing from the collection would just set the foreign key to
null (or throw an error if nullable = false) but would not delete the row.

---

## FetchType — LAZY vs EAGER

FetchType controls when Hibernate loads related entities from the database.

```
EAGER  →  load immediately when the parent is loaded (one query or a join)
LAZY   →  load only when the collection/field is actually accessed (separate query)
```

### Default fetch types

```
@OneToOne   →  EAGER by default
@ManyToOne  →  EAGER by default
@OneToMany  →  LAZY by default
@ManyToMany →  LAZY by default
```

### Why EAGER is problematic

```java
// If addresses is EAGER
Customer customer = customerRepository.findById(1L).orElseThrow();
// Hibernate runs: SELECT * FROM customers WHERE id = 1
// AND immediately: SELECT * FROM addresses WHERE customer_id = 1
// Even if you never use customer.getAddresses()
```

Loading everything eagerly means every query loads the entire object graph —
including data you may not need. This is wasteful and becomes a serious
performance issue as relationships grow.

### LAZY — the preferred default

```java
@OneToMany(mappedBy = "customer", fetch = FetchType.LAZY, cascade = CascadeType.ALL)
private List<Address> addresses;
```

```java
Customer customer = customerRepository.findById(1L).orElseThrow();
// Only runs: SELECT * FROM customers WHERE id = 1
// addresses are NOT loaded yet

customer.getAddresses();
// NOW Hibernate runs: SELECT * FROM addresses WHERE customer_id = 1
// Only fetched when actually needed
```

### The LazyInitializationException trap

LAZY loading only works inside an open Persistence Context (inside a transaction).
If you try to access a lazy collection outside a transaction, Hibernate has no
session to load from and throws `LazyInitializationException`.

```java
// This will throw LazyInitializationException
Customer customer = customerRepository.findById(1L).orElseThrow();
// Transaction ends here (no @Transactional on this method)

customer.getAddresses().size();  // 💥 LazyInitializationException
// Persistence context is closed — Hibernate cannot load the addresses
```

Solutions:

1. Keep the access inside a `@Transactional` method
2. Use `JOIN FETCH` in the query to load everything in one go (covered in note 18)
3. Use `@EntityGraph` to specify what to load eagerly per query (covered in note 20)

Always use `FetchType.LAZY` and load what you need explicitly. Never switch to EAGER
to fix a `LazyInitializationException` — that is a symptom, not the fix.

---

## Bidirectional Relationships — Keeping Both Sides in Sync

In a bidirectional relationship, both sides have a reference to each other.
You are responsible for keeping both sides in sync — JPA does not do this automatically.

```java
// If you only set one side, the in-memory state is inconsistent
customer.getAddresses().add(address);
// address.getCustomer() is still null in memory
// The DB will be correct (Hibernate uses the owning side for the FK)
// But if you read customer.getAddresses() in the same transaction,
// the in-memory list has the address but address.getCustomer() is null

// Always set both sides
customer.getAddresses().add(address);
address.setCustomer(customer);  // set the owning side too
```

A clean pattern is to use a helper method on the entity:

```java
@Entity
public class Customer {

    @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Address> addresses = new ArrayList<>();

    // Helper method — always use this instead of manipulating the list directly
    public void addAddress(Address address) {
        addresses.add(address);
        address.setCustomer(this);  // keeps both sides in sync
    }

    public void removeAddress(Address address) {
        addresses.remove(address);
        address.setCustomer(null);
    }
}
```

---

## Relationship Summary

```
Relationship     FK location          Owning side      Use case
─────────────────────────────────────────────────────────────────────────
@ManyToOne       child table          child            Address → Customer
@OneToMany       child table          child            Customer → Addresses
@OneToOne        configurable         side with @Join  Customer → Passport
@ManyToMany      join table           side with @JoinTable  Customer ↔ Family
```

Rules of thumb:

- Always define `mappedBy` on the inverse side
- Always initialise collection fields (`= new ArrayList<>()`) to avoid NullPointerException
- Use `CascadeType.ALL` + `orphanRemoval = true` for exclusive parent-child relationships
- Always use `FetchType.LAZY` on collections
- Always set both sides of a bidirectional relationship
