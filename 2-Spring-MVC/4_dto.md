# 13 · DTOs — Why and How

---

## The Problem With Exposing Entities Directly

A JPA entity represents a database table. It is a persistence concern — it exists to
map data to and from the database. Returning it directly from a controller couples your
API contract to your database schema.

```java
@Entity
public class Customer {
    @Id
    private Long id;
    private String name;
    private String nicNumber;
    private String passwordHash;      // sensitive — should never leave the server
    private LocalDate dateOfBirth;

    @OneToMany(mappedBy = "customer")
    private List<Address> addresses;  // lazy loaded — may trigger N+1 queries

    @ManyToMany
    private List<Customer> familyMembers;  // circular reference — causes infinite JSON loop
}
```

Problems with returning this entity directly:

- `passwordHash` gets serialised and sent to the client
- Lazy-loaded collections trigger unexpected DB queries during serialisation
- Circular references (`Customer` → `familyMembers` → `Customer`) cause infinite loops and a stack overflow during JSON serialisation
- Changing the DB schema (renaming a column) breaks the API contract
- You cannot shape the response differently for different endpoints

---

## What a DTO Is

A DTO (Data Transfer Object) is a plain Java class with no behaviour — just fields,
getters, and setters. It carries data between layers or between the server and client.

DTOs have no annotations like `@Entity` or `@Table`. They are not managed by JPA.
They exist purely to define the shape of data going in or out of the API.

```java
// No @Entity, no JPA annotations — just data
@Data                    // Lombok — generates getters, setters, equals, hashCode
@NoArgsConstructor
@AllArgsConstructor
public class CustomerResponseDTO {
    private Long id;
    private String name;
    private LocalDate dateOfBirth;
    private List<String> mobileNumbers;
    private List<AddressDTO> addresses;
    // no passwordHash, no lazy collections, no circular refs
}
```

---

## Types of DTOs

### Request DTO — incoming data from the client

Used as `@RequestBody` in POST / PUT / PATCH endpoints. Contains validation annotations.

```java
@Data
@NoArgsConstructor
public class CustomerCreateDTO {

    @NotBlank(message = "Name is mandatory")
    private String name;

    @NotNull(message = "Date of birth is mandatory")
    private LocalDate dateOfBirth;

    @NotBlank(message = "NIC number is mandatory")
    private String nicNumber;

    private List<String> mobileNumbers;       // optional
    private List<AddressCreateDTO> addresses; // optional
    private List<Long> familyMemberIds;       // optional — IDs of existing customers
}
```

### Response DTO — outgoing data to the client

Returned from controller methods. Shaped specifically for what the client needs.
No validation annotations — this data is going out, not being validated.

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class CustomerResponseDTO {
    private Long id;
    private String name;
    private String nicNumber;
    private LocalDate dateOfBirth;
    private List<String> mobileNumbers;
    private List<AddressDTO> addresses;
    private List<FamilyMemberDTO> familyMembers;
}
```

### Update DTO — partial update data

For PUT (full update) you can reuse the create DTO or have a separate one.
For PATCH (partial update), fields are nullable — only provided fields are updated.

```java
@Data
@NoArgsConstructor
public class CustomerUpdateDTO {
    // All fields optional for partial update
    private String name;             // null means "don't update this field"
    private String nicNumber;
    private LocalDate dateOfBirth;
    private List<String> mobileNumbers;
}
```

---

## Mapping Between Entity and DTO

Mapping is the process of converting an entity to a DTO and vice versa.
This belongs in the **service layer** — not the controller, not the repository.

### Manual Mapping

Write the conversion logic yourself. Verbose but explicit and easy to debug.

```java
@Service
public class CustomerService {

    // Entity → Response DTO
    private CustomerResponseDTO toDTO(Customer customer) {
        CustomerResponseDTO dto = new CustomerResponseDTO();
        dto.setId(customer.getId());
        dto.setName(customer.getName());
        dto.setNicNumber(customer.getNicNumber());
        dto.setDateOfBirth(customer.getDateOfBirth());
        dto.setMobileNumbers(
            customer.getMobileNumbers()
                    .stream()
                    .map(MobileNumber::getNumber)
                    .collect(Collectors.toList())
        );
        dto.setAddresses(
            customer.getAddresses()
                    .stream()
                    .map(this::toAddressDTO)
                    .collect(Collectors.toList())
        );
        return dto;
    }

    // Request DTO → Entity
    private Customer toEntity(CustomerCreateDTO dto) {
        Customer customer = new Customer();
        customer.setName(dto.getName());
        customer.setNicNumber(dto.getNicNumber());
        customer.setDateOfBirth(dto.getDateOfBirth());
        return customer;
    }
}
```

### MapStruct — Code Generation Based Mapping

MapStruct is an annotation processor that generates mapping code at compile time.
No reflection, no runtime overhead — the generated code is plain Java method calls.

Add the dependency:

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version>
</dependency>
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct-processor</artifactId>
    <version>1.5.5.Final</version>
    <scope>provided</scope>
</dependency>
```

Define a mapper interface — MapStruct generates the implementation:

```java
@Mapper(componentModel = "spring")  // generated class becomes a Spring bean
public interface CustomerMapper {

    // Simple field-to-field mapping — MapStruct figures it out by name
    CustomerResponseDTO toDTO(Customer customer);

    // If field names differ between entity and DTO
    @Mapping(source = "nicNumber", target = "nic")
    @Mapping(source = "dateOfBirth", target = "dob")
    CustomerResponseDTO toDTO(Customer customer);

    // Ignore a field
    @Mapping(target = "passwordHash", ignore = true)
    Customer toEntity(CustomerCreateDTO dto);

    // Map a list
    List<CustomerResponseDTO> toDTOList(List<Customer> customers);
}
```

```java
// Inject and use like any other Spring bean
@Service
public class CustomerService {

    private final CustomerMapper customerMapper;
    private final CustomerRepository customerRepository;

    public CustomerService(CustomerMapper customerMapper,
                           CustomerRepository customerRepository) {
        this.customerMapper = customerMapper;
        this.customerRepository = customerRepository;
    }

    public CustomerResponseDTO findById(Long id) {
        Customer customer = customerRepository.findById(id)
                .orElseThrow(() -> new CustomerNotFoundException(id));
        return customerMapper.toDTO(customer);
    }
}
```

### Manual vs MapStruct — When to Use Which

|               | Manual                          | MapStruct                                |
| ------------- | ------------------------------- | ---------------------------------------- |
| Setup         | None                            | Dependency + annotation processor        |
| Boilerplate   | High                            | Minimal                                  |
| Debugging     | Easy — plain code               | Harder — look at generated code          |
| Complex logic | Full control                    | Can use `@AfterMapping` for custom logic |
| Performance   | Same                            | Same (both generate plain method calls)  |
| Best for      | Small projects, simple mappings | Larger projects, many entities           |

For your project either works. Manual mapping is simpler to set up and debug.
MapStruct becomes worth it when you have many entities and the mapping code gets repetitive.

---

## Nested DTOs

When an entity has relationships, the related data also needs DTOs.

```java
// Address DTO — used inside CustomerResponseDTO
@Data
@NoArgsConstructor
@AllArgsConstructor
public class AddressDTO {
    private String addressLine1;
    private String addressLine2;
    private String city;
    private String country;
}

// Family member DTO — a simplified view of a Customer
// Not a full CustomerResponseDTO — just what's needed in this context
@Data
@NoArgsConstructor
@AllArgsConstructor
public class FamilyMemberDTO {
    private Long id;
    private String name;
    private String nicNumber;
}
```

The key point with nested DTOs: a `CustomerResponseDTO` contains `FamilyMemberDTO`,
not another `CustomerResponseDTO`. This breaks the circular reference and keeps the
response payload intentionally limited.

---

## Different DTOs for Different Endpoints

The same entity can have multiple DTOs shaped for different use cases.

```java
CustomerResponseDTO      // full details — GET /api/customers/{id}
CustomerSummaryDTO       // id + name only — GET /api/customers (table view / list)
CustomerCreateDTO        // incoming data — POST /api/customers
CustomerUpdateDTO        // incoming data — PUT /api/customers/{id}
CustomerBulkCreateDTO    // single row from Excel — bulk import
```

This flexibility is one of the main reasons DTOs exist. One entity can serve many
different API shapes without changing the underlying data model.

---

## DTO Placement in the Project Structure

```
src/main/java/com/example/app/
└── dto/
    ├── request/
    │   ├── CustomerCreateDTO.java
    │   ├── CustomerUpdateDTO.java
    │   └── AddressCreateDTO.java
    ├── response/
    │   ├── CustomerResponseDTO.java
    │   ├── CustomerSummaryDTO.java
    │   ├── AddressDTO.java
    │   └── FamilyMemberDTO.java
    └── mapper/
        └── CustomerMapper.java     // if using MapStruct
```

Separating request and response DTOs in sub-packages keeps things clear as the
number of DTOs grows.
