# 34 · Spring Security — Securing Endpoints & Roles

> Two places to enforce authorization: URL-level rules in SecurityConfig and method-level
> annotations on individual service/controller methods. This note covers both, the difference
> between roles and authorities, and what Spring Security handles automatically.

---

## Roles vs Authorities

Spring Security distinguishes between roles and authorities, but they are both just
strings stored as `GrantedAuthority` objects.

```
Authority — a fine-grained permission string
  "read:customers"
  "write:customers"
  "delete:users"
  "export:reports"

Role — a coarse-grained group, always prefixed with ROLE_
  "ROLE_USER"
  "ROLE_ADMIN"
  "ROLE_MANAGER"
```

### The ROLE_ prefix rule

Spring Security's `hasRole()` method **automatically prepends ROLE_**. `hasAuthority()`
does not.

```java
// In SecurityConfig:
.requestMatchers("/api/admin/**").hasRole("ADMIN")
// Spring converts this to: hasAuthority("ROLE_ADMIN")
// Your GrantedAuthority must be "ROLE_ADMIN" — with the prefix

.requestMatchers("/api/admin/**").hasAuthority("ROLE_ADMIN")
// Exact match — your GrantedAuthority must literally be "ROLE_ADMIN"

.requestMatchers("/api/reports/**").hasAuthority("export:reports")
// Fine-grained permission — no prefix added
```

### How authorities are stored in UserDetails

```java
// In your User entity / UserPrincipal:
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    // Role-based — returns "ROLE_USER" or "ROLE_ADMIN"
    return List.of(new SimpleGrantedAuthority(role.name()));
}
```

```java
// Role enum must include the prefix
public enum Role {
    ROLE_USER,
    ROLE_ADMIN,
    ROLE_MANAGER
}
```

If your enum values are `USER`, `ADMIN` without the prefix, add it manually:

```java
return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
```

---

## URL-Level Authorization in SecurityConfig

Defined in `SecurityFilterChain` — applies to all requests before they reach your controllers.

```java
http.authorizeHttpRequests(auth -> auth
    // Public endpoints — no authentication required
    .requestMatchers("/api/auth/**").permitAll()
    .requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()  // public read
    .requestMatchers("/actuator/health").permitAll()

    // Role-based access
    .requestMatchers("/api/admin/**").hasRole("ADMIN")
    .requestMatchers("/api/manager/**").hasAnyRole("ADMIN", "MANAGER")

    // Method-specific rules
    .requestMatchers(HttpMethod.DELETE, "/api/**").hasRole("ADMIN")
    .requestMatchers(HttpMethod.POST, "/api/users").hasRole("ADMIN")

    // Fine-grained authority
    .requestMatchers("/api/reports/export").hasAuthority("export:reports")

    // Catch-all — everything else requires authentication
    .anyRequest().authenticated()
);
```

Rule evaluation is top-down. The first matching rule wins. Put specific rules before general ones.

```java
// WRONG — anyRequest() catches everything, specific rules below never run
.anyRequest().authenticated()
.requestMatchers("/api/auth/**").permitAll()  // unreachable

// CORRECT — specific rules first
.requestMatchers("/api/auth/**").permitAll()
.anyRequest().authenticated()
```

---

## Method-Level Security — @EnableMethodSecurity

URL rules are coarse-grained. Method security adds authorization at the individual
method level — useful when a single endpoint serves both admin and regular users
with different behavior, or when you want security close to the business logic.

Enable it once on your SecurityConfig:

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity   // activates @PreAuthorize, @PostAuthorize, @Secured
public class SecurityConfig {
    // ...
}
```

---

## @PreAuthorize

Evaluated before the method executes. If the condition fails, the method is never called.

```java
// Role check
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { ... }

// Authority check
@PreAuthorize("hasAuthority('write:customers')")
public CustomerResponse createCustomer(CustomerRequest request) { ... }

// Authenticated check
@PreAuthorize("isAuthenticated()")
public UserProfile getMyProfile() { ... }

// Multiple roles
@PreAuthorize("hasAnyRole('ADMIN', 'MANAGER')")
public List<ReportDTO> getReports() { ... }

// Using method parameters — SpEL expression
@PreAuthorize("#userId == authentication.principal.id")
public UserProfile getProfile(Long userId) {
    // User can only access their own profile
}

// More complex: either admin or own resource
@PreAuthorize("hasRole('ADMIN') or #userId == authentication.principal.id")
public void updateUser(Long userId, UpdateRequest request) { ... }
```

The string inside `@PreAuthorize` is a Spring Expression Language (SpEL) expression.
`authentication` refers to the current `Authentication` object in the SecurityContext.
`#userId` refers to the method parameter named `userId`.

---

## @PostAuthorize

Evaluated after the method executes, before returning the result. Useful when you need
to check a property of the returned object.

```java
// Only return the customer if it belongs to the current user
@PostAuthorize("returnObject.ownerId == authentication.principal.id or hasRole('ADMIN')")
public CustomerDTO getCustomer(Long id) {
    return customerRepository.findById(id)
            .map(customerMapper::toDto)
            .orElseThrow(() -> new ResourceNotFoundException("Customer", id));
}
```

Note: the method runs regardless. Use `@PreAuthorize` when you want to prevent execution
entirely. Use `@PostAuthorize` when you need the return value to make the decision.

---

## @Secured

Older annotation, less powerful — only supports role names, no SpEL.

```java
@Secured("ROLE_ADMIN")
public void adminOperation() { ... }

@Secured({"ROLE_ADMIN", "ROLE_MANAGER"})
public void managerOrAdminOperation() { ... }
```

Prefer `@PreAuthorize` for new code — it supports SpEL expressions and is more flexible.
`@Secured` requires `@EnableMethodSecurity(securedEnabled = true)`.

---

## URL Security vs Method Security — When to Use Which

```
URL security (SecurityConfig) — use for:
  - Coarse-grained patterns (/api/admin/**, /api/auth/**)
  - HTTP method restrictions (DELETE requires ADMIN)
  - Entire controller classes

Method security (@PreAuthorize) — use for:
  - Fine-grained per-resource ownership checks
  - Cases where the same URL serves different roles with different data
  - Logic that depends on method parameters or return values
  - Business logic that is cleaner with the annotation close to the code
```

Both can be combined. URL security is the first gate; method security is the second.

---

## Role Hierarchy

By default, `ROLE_ADMIN` does not automatically include `ROLE_USER` permissions.
You must configure a hierarchy explicitly.

```java
@Bean
public RoleHierarchy roleHierarchy() {
    return RoleHierarchyImpl.withDefaultRolePrefix()
            .role("ADMIN").implies("MANAGER")
            .role("MANAGER").implies("USER")
            .build();
    // ROLE_ADMIN → ROLE_MANAGER → ROLE_USER
    // An admin can access endpoints that require ROLE_MANAGER or ROLE_USER
}

@Bean
public MethodSecurityExpressionHandler methodSecurityExpressionHandler(
        RoleHierarchy roleHierarchy) {
    DefaultMethodSecurityExpressionHandler handler =
            new DefaultMethodSecurityExpressionHandler();
    handler.setRoleHierarchy(roleHierarchy);
    return handler;
}
```

Without a role hierarchy, you would need to check `hasAnyRole("ADMIN", "MANAGER", "USER")`
everywhere instead of just `hasRole("USER")`.

---

## What Spring Security Handles Automatically

When Spring Security is on the classpath and configured, these protections are active
by default. You do not write code for them.

### 1. Session fixation protection

Regenerates the session ID after login. Prevents an attacker from fixing a session ID
and waiting for the victim to log in with it.
Status: automatic (not relevant for stateless JWT APIs but important for session-based apps)

### 2. Clickjacking protection — X-Frame-Options header

```
X-Frame-Options: DENY
```

Prevents your pages from being embedded in iframes on other sites (clickjacking attacks).
Set by `HeaderWriterFilter` automatically.

### 3. Content sniffing protection — X-Content-Type-Options

```
X-Content-Type-Options: nosniff
```

Prevents browsers from guessing the content type and interpreting files differently
than declared.

### 4. XSS protection header

```
X-XSS-Protection: 0
```

Modern value: disabled (browsers' built-in XSS filters caused more harm than good).
Spring Security sets this to 0 by default as recommended by current best practices.

### 5. Cache-Control headers

```
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
```

Prevents browsers from caching secured responses. Set automatically.

### 6. CSRF protection

```java
// Enabled by default for session-based apps
// Disabled for stateless JWT APIs:
http.csrf(csrf -> csrf.disable());
```

---

## What Spring Security Does NOT Handle

These are your responsibility:

### SQL Injection
Spring Security does not protect against SQL injection. Use parameterized queries
(JPA / JPQL handles this automatically) — never concatenate user input into SQL strings.

### Input Validation
Validating request payloads is done with `@Valid` / `@Validated` and Bean Validation
annotations (`@NotBlank`, `@Email`, etc.) — not Spring Security.

### Rate Limiting / Brute Force
Spring Security does not rate-limit login attempts by default. For brute force protection,
implement it with `AccountStatusUserDetailsChecker` or a dedicated library (Bucket4j, Resilience4j).

```java
// Simple approach: lock account after N failed attempts
// Track failed attempts in DB, set isAccountNonLocked = false after threshold
```

### Business-Level Authorization
Whether user A can edit user B's order is a business rule — Spring Security checks roles,
not domain object ownership. You check ownership in service methods (or with `@PreAuthorize` SpEL).

### Audit Logging
Who accessed what, when, from which IP — you implement this (e.g., with Spring Data Auditing
plus a custom request logging filter).

---

## Quick Reference

```
hasRole("ADMIN")          → checks ROLE_ADMIN (prefix added automatically)
hasAuthority("ROLE_ADMIN")→ exact match, no prefix added
hasAnyRole("A", "B")      → checks ROLE_A or ROLE_B
isAuthenticated()         → any authenticated user (not anonymous)
permitAll()               → anyone, including anonymous
denyAll()                 → nobody

@PreAuthorize  → before method executes, SpEL, uses method params
@PostAuthorize → after method executes, SpEL, uses return value
@Secured       → role-only, no SpEL, older API

URL rules → top-down, first match wins
Method rules → evaluated by AOP proxy, must be on a Spring bean
```
