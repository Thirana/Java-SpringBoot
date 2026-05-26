# 21 · JUnit & Testing in Spring Boot

---

## Jest vs JUnit — The Mental Map

You already know the concepts. The syntax is just different.

| Jest                              | JUnit / Mockito         | Purpose                     |
| --------------------------------- | ----------------------- | --------------------------- |
| `describe` / `it` / `test`        | `@Test` method          | Define a test               |
| `beforeEach`                      | `@BeforeEach`           | Setup before each test      |
| `afterEach`                       | `@AfterEach`            | Cleanup after each test     |
| `beforeAll`                       | `@BeforeAll`            | Setup once before all tests |
| `expect(x).toBe(y)`               | `assertEquals(y, x)`    | Assert equality             |
| `expect(x).toBeTruthy()`          | `assertTrue(x)`         | Assert true                 |
| `expect(x).toBeNull()`            | `assertNull(x)`         | Assert null                 |
| `expect(fn).toThrow()`            | `assertThrows()`        | Assert exception thrown     |
| `jest.fn()`                       | `mock(Class.class)`     | Create a mock               |
| `jest.spyOn()`                    | `@Spy`                  | Partial mock                |
| `mockFn.mockReturnValue()`        | `when().thenReturn()`   | Stub a method               |
| `expect(mock).toHaveBeenCalled()` | `verify(mock).method()` | Verify interaction          |

---

## The Testing Pyramid

```
        /\
       /  \
      / E2E\          ← few, slow, tests full system
     /──────\
    /        \
   / Integration\     ← some, moderate speed, tests layers together
  /──────────────\
 /                \
/   Unit Tests     \  ← many, fast, tests one class in isolation
/────────────────────\
```

**Unit tests** — test a single class (usually a service) with all dependencies mocked.
Fast, isolated, no Spring context, no DB.

**Integration tests** — test multiple layers working together. Loads Spring context,
may use a real or in-memory DB.

**Slice tests** — test one layer in isolation with minimal context. `@WebMvcTest` for
controllers, `@DataJpaTest` for repositories.

Write many unit tests, some slice tests, few full integration tests.

---

## Project Structure for Tests

```
src/test/java/com/example/app/
├── service/
│   └── CustomerServiceTest.java        ← unit test
├── controller/
│   └── CustomerControllerTest.java     ← slice test (@WebMvcTest)
├── repository/
│   └── CustomerRepositoryTest.java     ← slice test (@DataJpaTest)
└── integration/
    └── CustomerIntegrationTest.java    ← full integration test (@SpringBootTest)
```

---

## JUnit 5 Basics

```java
class CustomerServiceTest {

    @BeforeAll
    static void initAll() {
        // runs once before all tests in this class
        // must be static
    }

    @BeforeEach
    void init() {
        // runs before each test method
        // good place to reset mocks or set up test data
    }

    @AfterEach
    void cleanup() {
        // runs after each test method
    }

    @AfterAll
    static void tearDownAll() {
        // runs once after all tests in this class
        // must be static
    }

    @Test
    void shouldCreateCustomer() {
        // test logic here
    }

    @Test
    @DisplayName("Should throw exception when NIC already exists")
    void shouldThrowWhenDuplicateNic() {
        // @DisplayName gives a readable test name in the report
    }

    @Test
    @Disabled("Not implemented yet")
    void pendingTest() {
        // skipped — like Jest's test.skip()
    }
}
```

---

## Assertions

```java
import static org.junit.jupiter.api.Assertions.*;

// Equality
assertEquals(expected, actual)
assertEquals("John", customer.getName())
assertNotEquals("Jane", customer.getName())

// Null
assertNull(customer.getEmail())
assertNotNull(customer.getId())

// Boolean
assertTrue(customer.isActive())
assertFalse(customer.isDeleted())

// Collections
assertEquals(3, customers.size())

// Exception — assertThrows returns the exception for further inspection
CustomerNotFoundException ex = assertThrows(
    CustomerNotFoundException.class,
    () -> customerService.findById(999L)
);
assertEquals("Customer not found with id: 999", ex.getMessage());

// Multiple assertions — all run even if one fails
assertAll(
    () -> assertEquals("John", customer.getName()),
    () -> assertNotNull(customer.getId()),
    () -> assertEquals("123456V", customer.getNicNumber())
);
```

AssertJ is a popular alternative that provides a more fluent API:

```java
import static org.assertj.core.api.Assertions.*;

assertThat(customer.getName()).isEqualTo("John");
assertThat(customers).hasSize(3);
assertThat(customers).extracting(Customer::getName).contains("John", "Jane");
assertThat(customer.getEmail()).isNull();
assertThatThrownBy(() -> customerService.findById(999L))
    .isInstanceOf(CustomerNotFoundException.class)
    .hasMessageContaining("999");
```

AssertJ is included in `spring-boot-starter-test` — no extra dependency needed.

---

## Mockito — Mocking Dependencies

Mockito lets you replace real dependencies with controlled fakes so you can
test a class in complete isolation.

### Creating mocks

```java
// Option 1 — programmatic
CustomerRepository mockRepo = mock(CustomerRepository.class);

// Option 2 — annotations (requires MockitoExtension)
@ExtendWith(MockitoExtension.class)
class CustomerServiceTest {

    @Mock
    CustomerRepository customerRepository;  // mock — all methods return empty by default

    @Mock
    CustomerMapper customerMapper;

    @InjectMocks
    CustomerService customerService;  // real instance — mocks injected into it automatically
}
```

`@InjectMocks` creates a real instance of the class and injects all `@Mock` fields
into it via constructor, setter, or field injection — in that order of preference.

### Stubbing — defining what a mock returns

```java
// when(mock.method(args)).thenReturn(value)
when(customerRepository.findById(1L))
    .thenReturn(Optional.of(customer));

// Return different values on successive calls
when(customerRepository.findById(anyLong()))
    .thenReturn(Optional.of(customer))   // first call
    .thenReturn(Optional.empty());        // second call

// Stub to throw an exception
when(customerRepository.findById(999L))
    .thenThrow(new CustomerNotFoundException(999L));

// Stub void methods
doNothing().when(customerRepository).delete(any());
doThrow(new RuntimeException()).when(customerRepository).delete(any());

// Argument matchers — when you don't care about the exact value
when(customerRepository.findById(anyLong())).thenReturn(Optional.of(customer));
when(customerRepository.findByNicNumber(anyString())).thenReturn(Optional.empty());
when(customerRepository.save(any(Customer.class))).thenReturn(savedCustomer);
```

### Verifying — checking a mock was called

```java
// Verify a method was called
verify(customerRepository).save(any(Customer.class));

// Verify exact number of times
verify(customerRepository, times(1)).save(any());
verify(customerRepository, never()).delete(any());
verify(customerRepository, atLeastOnce()).findById(anyLong());

// Verify with exact arguments
verify(customerRepository).findById(1L);
verify(emailService).sendWelcome("john@example.com");
```

### ArgumentCaptor — inspect what was passed to a mock

```java
// Capture the argument that was passed to save()
ArgumentCaptor<Customer> captor = ArgumentCaptor.forClass(Customer.class);
verify(customerRepository).save(captor.capture());

Customer savedCustomer = captor.getValue();
assertEquals("John", savedCustomer.getName());
assertEquals("123456V", savedCustomer.getNicNumber());
```

Useful when the object passed to a mock is built inside the method you are testing
and you want to assert its state.

---

## Unit Testing a Service

The most common test you will write. No Spring context — just the class under test
and its mocked dependencies.

```java
@ExtendWith(MockitoExtension.class)
class CustomerServiceTest {

    @Mock
    private CustomerRepository customerRepository;

    @Mock
    private CustomerMapper customerMapper;

    @InjectMocks
    private CustomerService customerService;

    private Customer customer;
    private CustomerResponseDTO responseDTO;

    @BeforeEach
    void setUp() {
        customer = new Customer();
        customer.setId(1L);
        customer.setName("John");
        customer.setNicNumber("123456789V");
        customer.setDateOfBirth(LocalDate.of(1990, 1, 1));

        responseDTO = new CustomerResponseDTO();
        responseDTO.setId(1L);
        responseDTO.setName("John");
    }

    @Test
    @DisplayName("Should return customer when found by ID")
    void shouldReturnCustomerById() {
        // Arrange
        when(customerRepository.findById(1L)).thenReturn(Optional.of(customer));
        when(customerMapper.toDTO(customer)).thenReturn(responseDTO);

        // Act
        CustomerResponseDTO result = customerService.findById(1L);

        // Assert
        assertNotNull(result);
        assertEquals("John", result.getName());
        assertEquals(1L, result.getId());
        verify(customerRepository).findById(1L);
    }

    @Test
    @DisplayName("Should throw CustomerNotFoundException when customer not found")
    void shouldThrowWhenCustomerNotFound() {
        // Arrange
        when(customerRepository.findById(999L)).thenReturn(Optional.empty());

        // Act & Assert
        CustomerNotFoundException ex = assertThrows(
            CustomerNotFoundException.class,
            () -> customerService.findById(999L)
        );

        assertEquals("Customer not found with id: 999", ex.getMessage());
        verify(customerRepository).findById(999L);
        verify(customerMapper, never()).toDTO(any());  // mapper should not be called
    }

    @Test
    @DisplayName("Should save customer and return DTO on create")
    void shouldCreateCustomer() {
        // Arrange
        CustomerCreateDTO createDTO = new CustomerCreateDTO();
        createDTO.setName("John");
        createDTO.setNicNumber("123456789V");
        createDTO.setDateOfBirth(LocalDate.of(1990, 1, 1));

        when(customerRepository.existsByNicNumber("123456789V")).thenReturn(false);
        when(customerRepository.save(any(Customer.class))).thenReturn(customer);
        when(customerMapper.toDTO(customer)).thenReturn(responseDTO);

        // Act
        CustomerResponseDTO result = customerService.create(createDTO);

        // Assert
        assertNotNull(result);
        ArgumentCaptor<Customer> captor = ArgumentCaptor.forClass(Customer.class);
        verify(customerRepository).save(captor.capture());
        assertEquals("John", captor.getValue().getName());
    }

    @Test
    @DisplayName("Should throw when NIC already exists")
    void shouldThrowOnDuplicateNic() {
        // Arrange
        CustomerCreateDTO createDTO = new CustomerCreateDTO();
        createDTO.setNicNumber("123456789V");

        when(customerRepository.existsByNicNumber("123456789V")).thenReturn(true);

        // Act & Assert
        assertThrows(DuplicateNicException.class, () -> customerService.create(createDTO));
        verify(customerRepository, never()).save(any());
    }
}
```

---

## @WebMvcTest — Testing Controllers in Isolation

Loads only the web layer (controllers, filters, exception handlers). Does not load
services or repositories — you mock them with `@MockBean`.

```java
@WebMvcTest(CustomerController.class)
class CustomerControllerTest {

    @Autowired
    private MockMvc mockMvc;               // performs fake HTTP requests

    @MockBean
    private CustomerService customerService;  // replaces real bean in context

    @Autowired
    private ObjectMapper objectMapper;     // for serialising request bodies

    @Test
    void shouldReturnCustomerById() throws Exception {
        // Arrange
        CustomerResponseDTO dto = new CustomerResponseDTO();
        dto.setId(1L);
        dto.setName("John");

        when(customerService.findById(1L)).thenReturn(dto);

        // Act & Assert
        mockMvc.perform(get("/api/customers/1")
                    .contentType(MediaType.APPLICATION_JSON))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.data.id").value(1))
               .andExpect(jsonPath("$.data.name").value("John"));
    }

    @Test
    void shouldReturnBadRequestOnInvalidBody() throws Exception {
        CustomerCreateDTO dto = new CustomerCreateDTO();
        dto.setName("");   // blank — fails @NotBlank

        mockMvc.perform(post("/api/customers")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(dto)))
               .andExpect(status().isBadRequest());
    }

    @Test
    void shouldReturn404WhenCustomerNotFound() throws Exception {
        when(customerService.findById(999L))
            .thenThrow(new CustomerNotFoundException(999L));

        mockMvc.perform(get("/api/customers/999"))
               .andExpect(status().isNotFound())
               .andExpect(jsonPath("$.success").value(false));
    }
}
```

`jsonPath` uses JSONPath expressions to assert specific fields in the response body.
`$.data.name` means: root → data field → name field.

---

## @DataJpaTest — Testing Repositories

Loads only the JPA layer with an in-memory H2 database. No controllers, no services.
Tests that your queries and derived methods work correctly.

```java
@DataJpaTest
class CustomerRepositoryTest {

    @Autowired
    private CustomerRepository customerRepository;

    @BeforeEach
    void setUp() {
        Customer customer = new Customer();
        customer.setName("John");
        customer.setNicNumber("123456789V");
        customer.setDateOfBirth(LocalDate.of(1990, 1, 1));
        customerRepository.save(customer);
    }

    @Test
    void shouldFindByNicNumber() {
        Optional<Customer> result = customerRepository.findByNicNumber("123456789V");

        assertTrue(result.isPresent());
        assertEquals("John", result.get().getName());
    }

    @Test
    void shouldReturnEmptyWhenNicNotFound() {
        Optional<Customer> result = customerRepository.findByNicNumber("000000000X");
        assertTrue(result.isEmpty());
    }

    @Test
    void shouldReturnTrueWhenNicExists() {
        assertTrue(customerRepository.existsByNicNumber("123456789V"));
        assertFalse(customerRepository.existsByNicNumber("NOTEXIST"));
    }
}
```

Add H2 as a test dependency for `@DataJpaTest`:

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```

---

## @Transactional in Tests — Automatic Rollback

When you annotate a test class or method with `@Transactional`, Spring wraps each
test in a transaction and **rolls it back automatically** after the test finishes.
This keeps the database clean between tests without needing `deleteAll()` in `@BeforeEach`.

```java
@DataJpaTest
@Transactional   // each test rolls back — DB is clean for the next test
class CustomerRepositoryTest {

    @Autowired
    private CustomerRepository customerRepository;

    @Test
    void shouldSaveAndFindCustomer() {
        Customer customer = new Customer();
        customer.setName("John");
        customer.setNicNumber("123456789V");
        customerRepository.save(customer);

        Optional<Customer> found = customerRepository.findByNicNumber("123456789V");
        assertTrue(found.isPresent());

        // After this test completes, the INSERT is rolled back automatically
        // The next test starts with a clean table
    }
}
```

> `@DataJpaTest` already applies `@Transactional` by default — you do not need to add it
> manually for repository tests. It is shown here to make the behaviour explicit.

### When rollback does NOT happen

```java
@Test
@Transactional
@Commit    // override rollback — actually commit this test's data
void shouldPersistData() { ... }

@Test
@Transactional
@Rollback(false)   // same as @Commit
void shouldPersistData() { ... }
```

Use `@Commit` / `@Rollback(false)` only when you explicitly need to inspect data
in the DB after a test runs (e.g., verifying a migration).

### @Transactional in @SpringBootTest

In `@SpringBootTest`, `@Transactional` on a test method still auto-rolls back.
But `@Transactional` does **not** roll back HTTP requests made via `MockMvc` — those
go through the full servlet stack and commit their own transactions independently.

```java
@SpringBootTest
@AutoConfigureMockMvc
class CustomerIntegrationTest {

    @Autowired
    private CustomerRepository customerRepository;

    @BeforeEach
    void setUp() {
        // For @SpringBootTest with MockMvc — use explicit cleanup
        customerRepository.deleteAll();
    }
}
```

For `@SpringBootTest` with `MockMvc`, explicit `deleteAll()` in `@BeforeEach` is the
reliable approach. `@Transactional` on the test class does not cover MockMvc requests.

---

## @SpringBootTest — Full Integration Test

Loads the entire application context. Closest to a real running application.
Slowest of all test types — use sparingly.

```java
@SpringBootTest
@AutoConfigureMockMvc   // sets up MockMvc with full context
class CustomerIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private CustomerRepository customerRepository;

    @Autowired
    private ObjectMapper objectMapper;

    @BeforeEach
    void setUp() {
        customerRepository.deleteAll();  // clean state before each test
    }

    @Test
    void shouldCreateAndRetrieveCustomer() throws Exception {
        CustomerCreateDTO dto = new CustomerCreateDTO();
        dto.setName("John");
        dto.setNicNumber("123456789V");
        dto.setDateOfBirth(LocalDate.of(1990, 1, 1));

        // Create
        mockMvc.perform(post("/api/customers")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(dto)))
               .andExpect(status().isCreated())
               .andExpect(jsonPath("$.data.name").value("John"));

        // Verify in DB
        assertTrue(customerRepository.existsByNicNumber("123456789V"));
    }
}
```

---

## Test Naming Convention

```java
// Pattern: should[ExpectedBehaviour]When[Condition]
void shouldReturnCustomerWhenFoundById()
void shouldThrowExceptionWhenCustomerNotFound()
void shouldReturnBadRequestWhenNameIsBlank()
void shouldSaveCustomerWhenValidDataProvided()
```

Consistent naming makes test reports readable and makes it immediately clear
what each test is verifying.

---

## Quick Reference — Which Annotation for What

| Scenario                                        | Annotation                            | Loads               |
| ----------------------------------------------- | ------------------------------------- | ------------------- |
| Test a service class                            | `@ExtendWith(MockitoExtension.class)` | Nothing — pure Java |
| Test a controller                               | `@WebMvcTest(Controller.class)`       | Web layer only      |
| Test a repository                               | `@DataJpaTest`                        | JPA layer + H2      |
| Full end-to-end test                            | `@SpringBootTest`                     | Everything          |
| Replace a real bean with mock in Spring context | `@MockBean`                           | —                   |
| Mock a dependency outside Spring context        | `@Mock`                               | —                   |
| Class under test with mocks injected            | `@InjectMocks`                        | —                   |
