# 37 · Spring Security — Security Testing

> Spring Security adds authentication and authorization to every secured endpoint.
> Tests that bypass security give false confidence. This note covers how to test
> correctly — with and without real tokens.

---

## Test Dependencies

```xml
<!-- Spring Security test support — included via spring-boot-starter-test -->
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

Import the static methods you'll use frequently:

```java
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.*;
import static org.springframework.security.test.web.servlet.setup.SecurityMockMvcConfigurers.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;
```

---

## @WithMockUser — Simplest Authentication

`@WithMockUser` creates a fake authentication in the SecurityContext without any
database, token, or real user. It is the fastest way to test a secured endpoint.

```java
@SpringBootTest
@AutoConfigureMockMvc
class CustomerControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @WithMockUser   // default: username="user", roles=["USER"]
    void getAll_authenticatedUser_returns200() throws Exception {
        mockMvc.perform(get("/api/customers"))
                .andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void deleteCustomer_adminUser_returns204() throws Exception {
        mockMvc.perform(delete("/api/customers/1"))
                .andExpect(status().isNoContent());
    }

    @Test
    @WithMockUser(username = "john@example.com", roles = "USER")
    void getCustomer_regularUser_returns200() throws Exception {
        mockMvc.perform(get("/api/customers/1"))
                .andExpect(status().isOk());
    }

    @Test
    // No @WithMockUser — anonymous request
    void getAll_noAuthentication_returns401() throws Exception {
        mockMvc.perform(get("/api/customers"))
                .andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(roles = "USER")
    void adminEndpoint_regularUser_returns403() throws Exception {
        mockMvc.perform(delete("/api/admin/users/1"))
                .andExpect(status().isForbidden());
    }
}
```

`@WithMockUser` skips your `JwtAuthFilter` entirely. It works at the `SecurityContext`
level — Spring Security sees an authenticated user without needing to process a JWT.

---

## @WithUserDetails — Authentication With Real UserDetails

`@WithUserDetails` calls your `UserDetailsService.loadUserByUsername()` to get the
actual `UserDetails` from the database (or a mock). Use this when your tests need the
real user object (e.g., for `@AuthenticationPrincipal` injection or ownership checks).

```java
@SpringBootTest
@AutoConfigureMockMvc
class ProfileControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @WithUserDetails("john@example.com")   // loads user via UserDetailsService
    void getMyProfile_returnsCurrentUser() throws Exception {
        mockMvc.perform(get("/api/users/me"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.email").value("john@example.com"));
    }
}
```

This requires the user `john@example.com` to exist in the test database.
Use `@Sql` to insert test data or use `@DataJpaTest` with a seeded H2 database.

---

## Testing With a Real JWT Token

For true end-to-end testing of your JWT flow — including `JwtAuthFilter` — build and
attach a real token.

```java
@SpringBootTest
@AutoConfigureMockMvc
class JwtAuthIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private JwtService jwtService;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private PasswordEncoder passwordEncoder;

    private String validToken;

    @BeforeEach
    void setUp() {
        // Create a real user and generate a real token
        User user = User.builder()
                .email("test@example.com")
                .password(passwordEncoder.encode("password123"))
                .role(Role.ROLE_USER)
                .enabled(true)
                .build();
        userRepository.save(user);

        validToken = jwtService.generateToken(user);
    }

    @Test
    void protectedEndpoint_withValidToken_returns200() throws Exception {
        mockMvc.perform(get("/api/customers")
                        .header("Authorization", "Bearer " + validToken))
                .andExpect(status().isOk());
    }

    @Test
    void protectedEndpoint_withExpiredToken_returns401() throws Exception {
        // Generate a token with past expiry — override the service for the test
        String expiredToken = Jwts.builder()
                .subject("test@example.com")
                .issuedAt(new Date(System.currentTimeMillis() - 3600_000))
                .expiration(new Date(System.currentTimeMillis() - 1800_000))
                .signWith(getTestSigningKey())
                .compact();

        mockMvc.perform(get("/api/customers")
                        .header("Authorization", "Bearer " + expiredToken))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void protectedEndpoint_withTamperedToken_returns401() throws Exception {
        // Modify the payload — signature will no longer match
        String[] parts = validToken.split("\\.");
        String tamperedToken = parts[0] + "." + parts[1] + "TAMPERED" + "." + parts[2];

        mockMvc.perform(get("/api/customers")
                        .header("Authorization", "Bearer " + tamperedToken))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void protectedEndpoint_withNoToken_returns401() throws Exception {
        mockMvc.perform(get("/api/customers"))
                .andExpect(status().isUnauthorized());
    }
}
```

---

## Testing the Login Endpoint

The login endpoint itself is public — test it without any mock user setup.

```java
@SpringBootTest
@AutoConfigureMockMvc
class AuthControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private PasswordEncoder passwordEncoder;

    @BeforeEach
    void setUp() {
        User user = User.builder()
                .email("john@example.com")
                .password(passwordEncoder.encode("password123"))
                .role(Role.ROLE_USER)
                .enabled(true)
                .build();
        userRepository.save(user);
    }

    @Test
    void login_validCredentials_returnsToken() throws Exception {
        AuthRequest request = new AuthRequest("john@example.com", "password123");

        mockMvc.perform(post("/api/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.accessToken").isNotEmpty())
                .andExpect(jsonPath("$.tokenType").value("Bearer"));
    }

    @Test
    void login_wrongPassword_returns401() throws Exception {
        AuthRequest request = new AuthRequest("john@example.com", "wrongpassword");

        mockMvc.perform(post("/api/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void login_nonExistentUser_returns401() throws Exception {
        AuthRequest request = new AuthRequest("nobody@example.com", "password123");

        mockMvc.perform(post("/api/auth/login")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isUnauthorized());
                // Note: same 401 as wrong password — user enumeration protection
    }

    @Test
    void register_newEmail_returns201WithToken() throws Exception {
        RegisterRequest request = new RegisterRequest("new@example.com", "password123");

        mockMvc.perform(post("/api/auth/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.accessToken").isNotEmpty());
    }

    @Test
    void register_duplicateEmail_returns409() throws Exception {
        RegisterRequest request = new RegisterRequest("john@example.com", "password123");

        mockMvc.perform(post("/api/auth/register")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isConflict());
    }
}
```

---

## Testing Role-Based Access

```java
@SpringBootTest
@AutoConfigureMockMvc
class RoleBasedAccessTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    @WithMockUser(roles = "USER")
    void adminEndpoint_userRole_returns403() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminEndpoint_adminRole_returns200() throws Exception {
        mockMvc.perform(get("/api/admin/users"))
                .andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "USER")
    void deleteEndpoint_userRole_returns403() throws Exception {
        mockMvc.perform(delete("/api/customers/1"))
                .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void deleteEndpoint_adminRole_returns204() throws Exception {
        mockMvc.perform(delete("/api/customers/1"))
                .andExpect(status().isNoContent());
    }
}
```

---

## Testing @PreAuthorize Ownership Checks

For ownership checks like `@PreAuthorize("#userId == authentication.principal.id")`,
you need a principal with a real `id` field — `@WithMockUser` returns a `User` object
with no `id`. Use `@WithUserDetails` or a custom `SecurityContext`.

### Option 1 — @WithUserDetails (requires user in DB)

```java
@Test
@WithUserDetails("john@example.com")
void getProfile_ownProfile_returns200() throws Exception {
    // john's DB id is injected as principal — ownership check passes
    mockMvc.perform(get("/api/users/" + johnId))
            .andExpect(status().isOk());
}
```

### Option 2 — Custom WithMockUser factory

```java
// Custom annotation
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@WithSecurityContext(factory = WithMockCustomUserFactory.class)
public @interface WithMockCustomUser {
    long id() default 1L;
    String email() default "test@example.com";
    String role() default "ROLE_USER";
}

// Factory
public class WithMockCustomUserFactory
        implements WithSecurityContextFactory<WithMockCustomUser> {

    @Override
    public SecurityContext createSecurityContext(WithMockCustomUser annotation) {
        User user = User.builder()
                .id(annotation.id())
                .email(annotation.email())
                .role(Role.valueOf(annotation.role()))
                .password("ignored")
                .enabled(true)
                .build();

        UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken(
                        user, null,
                        List.of(new SimpleGrantedAuthority(annotation.role()))
                );

        SecurityContext context = SecurityContextHolder.createEmptyContext();
        context.setAuthentication(auth);
        return context;
    }
}

// Usage:
@Test
@WithMockCustomUser(id = 42L, email = "john@example.com", role = "ROLE_USER")
void getProfile_ownResource_returns200() throws Exception {
    mockMvc.perform(get("/api/users/42"))
            .andExpect(status().isOk());
}

@Test
@WithMockCustomUser(id = 99L, email = "other@example.com", role = "ROLE_USER")
void getProfile_otherUsersResource_returns403() throws Exception {
    mockMvc.perform(get("/api/users/42"))
            .andExpect(status().isForbidden());
}
```

---

## Testing Response Body Shape

```java
@Test
@WithMockUser
void getCustomer_returns_correctShape() throws Exception {
    mockMvc.perform(get("/api/customers/1"))
            .andExpect(status().isOk())
            .andExpect(content().contentType(MediaType.APPLICATION_JSON))
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.name").isNotEmpty())
            .andExpect(jsonPath("$.password").doesNotExist());  // never expose passwords
}

@Test
@WithMockUser
void login_errorResponse_hasCorrectShape() throws Exception {
    mockMvc.perform(post("/api/auth/login")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content("{\"email\":\"wrong@test.com\",\"password\":\"wrong\"}"))
            .andExpect(status().isUnauthorized())
            .andExpect(jsonPath("$.error").exists());
}
```

---

## Choosing the Right Approach

| Scenario | Approach |
|---|---|
| Test controller logic — security is not the focus | `@WithMockUser` |
| Test authorization rules (which roles can do what) | `@WithMockUser(roles = "ADMIN")` |
| Test ownership logic (`@PreAuthorize` with SpEL) | Custom `@WithMockCustomUser` |
| Test the full JWT filter chain | Real token via `JwtService` |
| Test login/register endpoints | No mock — real request with credentials |
| Test with real `UserDetails` from DB | `@WithUserDetails` |

---

## What NOT to Do

### Do not skip security in tests and assume it works

```java
// Bad — security disabled in test config
@TestConfiguration
public class TestSecurityConfig {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth.anyRequest().permitAll());
        return http.build();
    }
}
```

Disabling security in tests means you never test that your authorization rules work.
Use `@WithMockUser` instead — it is just as fast and keeps security active.

### Do not test Spring Security internals

```java
// Unnecessary — Spring Security is well tested
void test_bcryptEncodesPassword() {
    String hash = passwordEncoder.encode("password");
    assertTrue(passwordEncoder.matches("password", hash));
}
```

Test your code's behavior, not the libraries it uses.

### Do not assert error messages exactly

```java
// Brittle — error message may change
.andExpect(jsonPath("$.error").value("Full authentication is required to access this resource"));

// Better — assert the status code and that an error field exists
.andExpect(status().isUnauthorized())
.andExpect(jsonPath("$.error").exists());
```
