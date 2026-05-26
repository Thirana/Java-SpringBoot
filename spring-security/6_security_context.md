# 35 · Spring Security — Security Context

> After the JwtAuthFilter authenticates a request, the user's identity lives in the
> SecurityContext. This note covers how to access it in services and controllers,
> and the thread-safety problem that async code introduces.

---

## The SecurityContextHolder

`SecurityContextHolder` is a static holder that stores the `SecurityContext` for the
current request thread.

```
SecurityContextHolder
  └── SecurityContext
        └── Authentication
              ├── principal  → UserDetails (your User object)
              ├── credentials → null (cleared after auth)
              └── authorities → [ROLE_USER]
```

Spring Security's `JwtAuthFilter` sets the `Authentication` here:

```java
SecurityContextHolder.getContext().setAuthentication(authToken);
```

Your code can read it from anywhere in the same thread:

```java
SecurityContext context = SecurityContextHolder.getContext();
Authentication authentication = context.getAuthentication();
```

---

## Getting the Current User — In a Service

The standard approach: call `SecurityContextHolder` directly.

```java
@Service
@RequiredArgsConstructor
public class CustomerService {

    private final CustomerRepository customerRepository;

    public CustomerResponse createCustomer(CustomerRequest request) {
        User currentUser = getCurrentUser();

        Customer customer = Customer.builder()
                .name(request.getName())
                .createdBy(currentUser.getId())
                .build();

        return customerMapper.toDto(customerRepository.save(customer));
    }

    private User getCurrentUser() {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();

        if (authentication == null || !authentication.isAuthenticated()) {
            throw new IllegalStateException("No authenticated user in context");
        }

        return (User) authentication.getPrincipal();
        // Cast works because JwtAuthFilter sets a UserDetails (your User entity) as principal
    }
}
```

The cast `(User) authentication.getPrincipal()` assumes your `User` entity implements
`UserDetails` (or you're using `UserPrincipal` wrapper — then cast to `UserPrincipal`).

### Using UserPrincipal wrapper

```java
private UserPrincipal getCurrentPrincipal() {
    Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
    return (UserPrincipal) authentication.getPrincipal();
}

private User getCurrentUser() {
    return getCurrentPrincipal().getUser();
}

private Long getCurrentUserId() {
    return getCurrentPrincipal().getId();
}
```

---

## Getting the Current User — In a Controller With @AuthenticationPrincipal

Spring MVC can inject the principal directly into your controller method without
you calling `SecurityContextHolder` manually.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/me")
    public ResponseEntity<UserProfileDTO> getMyProfile(
            @AuthenticationPrincipal User currentUser) {
        // currentUser is the same object as SecurityContextHolder.getContext()
        //   .getAuthentication().getPrincipal()
        // Spring resolves it automatically from the SecurityContext
        return ResponseEntity.ok(userMapper.toProfileDto(currentUser));
    }

    @PutMapping("/me")
    public ResponseEntity<UserProfileDTO> updateMyProfile(
            @AuthenticationPrincipal User currentUser,
            @Valid @RequestBody UpdateProfileRequest request) {
        return ResponseEntity.ok(userService.updateProfile(currentUser.getId(), request));
    }
}
```

`@AuthenticationPrincipal` resolves the return value of `Authentication.getPrincipal()`.
It is equivalent to `(User) SecurityContextHolder.getContext().getAuthentication().getPrincipal()`
but cleaner and testable (easier to mock in controller tests).

### If using UserPrincipal wrapper

```java
@GetMapping("/me")
public ResponseEntity<UserProfileDTO> getMyProfile(
        @AuthenticationPrincipal UserPrincipal principal) {
    User user = principal.getUser();
    return ResponseEntity.ok(userMapper.toProfileDto(user));
}
```

---

## Custom @CurrentUser Annotation

Reduce boilerplate by creating a meta-annotation:

```java
@Target(ElementType.PARAMETER)
@Retention(RetentionPolicy.RUNTIME)
@AuthenticationPrincipal
public @interface CurrentUser {
}
```

Usage becomes cleaner:

```java
@GetMapping("/me")
public ResponseEntity<UserProfileDTO> getMyProfile(@CurrentUser User currentUser) {
    return ResponseEntity.ok(userMapper.toProfileDto(currentUser));
}
```

---

## The Thread-Safety Problem in Async Code

By default, `SecurityContextHolder` uses `ThreadLocal` storage — the security context
is bound to the current thread. This works perfectly for synchronous requests.

But with `@Async` methods, Spring creates a new thread from a thread pool. The new
thread has a **different** `ThreadLocal` — no security context.

```java
// This FAILS — SecurityContextHolder.getContext() returns empty in the async thread
@Async
public CompletableFuture<String> processInBackground() {
    // Called from a different thread
    Authentication auth = SecurityContextHolder.getContext().getAuthentication();
    // auth is null — the context was not propagated
}
```

### Solution 1 — Pass the user explicitly

The simplest fix: extract what you need before the async call and pass it as a parameter.

```java
@Service
@RequiredArgsConstructor
public class ReportService {

    @Async
    public CompletableFuture<Report> generateReportAsync(Long userId) {
        // userId was extracted by the caller from the security context
        // No SecurityContextHolder call needed here
        return CompletableFuture.completedFuture(buildReport(userId));
    }
}

// In the calling service (on the request thread):
public void requestReport() {
    Long userId = getCurrentUser().getId();
    reportService.generateReportAsync(userId);  // pass userId explicitly
}
```

### Solution 2 — DelegatingSecurityContextAsyncTaskExecutor

Configure a task executor that copies the SecurityContext to the async thread automatically.

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        executor.initialize();

        // Wraps the executor — copies SecurityContext to each new thread
        return new DelegatingSecurityContextAsyncTaskExecutor(executor);
    }
}
```

With this, `@Async` methods inherit the caller's security context.

### Solution 3 — Change the SecurityContextHolder strategy

```java
// Propagates SecurityContext to child threads (spawned with new Thread())
SecurityContextHolder.setStrategyName(
    SecurityContextHolder.MODE_INHERITABLETHREADLOCAL
);
```

This only works for threads spawned with `new Thread()` — not thread pool reuse (where
threads are not child threads). Not recommended for `@Async` with pools.

**Recommendation:** Pass the user ID explicitly (Solution 1) for simple cases.
Use `DelegatingSecurityContextAsyncTaskExecutor` (Solution 2) when many async methods
need the security context.

---

## SecurityContext Lifecycle Per Request

```
Request arrives
  ↓
SecurityContextHolderFilter
  → Creates empty SecurityContext
  → Stores it in SecurityContextHolder (ThreadLocal)
  ↓
JwtAuthFilter
  → Validates JWT
  → Sets Authentication in SecurityContextHolder
  ↓
Your service/controller code
  → Reads Authentication from SecurityContextHolder
  ↓
Response sent
  ↓
SecurityContextHolderFilter (post-processing)
  → Clears SecurityContextHolder
  → Prevents leaking the context to the next request on this thread
```

The clear-on-completion step is important for thread-pool-based servers (Tomcat) where
threads are reused across requests. Without it, a reused thread would carry the previous
request's context.

---

## Reading Authentication Properties

```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();

// Username (the "sub" from JWT / result of getUsername())
String username = auth.getName();
// Same as auth.getPrincipal().toString() for String principals
// Or for UserDetails: ((UserDetails) auth.getPrincipal()).getUsername()

// Check authentication type
boolean isAnonymous = auth instanceof AnonymousAuthenticationToken;

// Get authorities
Collection<? extends GrantedAuthority> authorities = auth.getAuthorities();
boolean isAdmin = authorities.stream()
        .anyMatch(a -> a.getAuthority().equals("ROLE_ADMIN"));

// Get the principal (your User / UserPrincipal object)
if (auth.getPrincipal() instanceof User user) {
    Long userId = user.getId();
    String email = user.getEmail();
}
```

---

## Quick Reference

```
SecurityContextHolder                 — static holder for the current thread
  .getContext()                       — returns the SecurityContext
  .getContext().getAuthentication()   — returns the Authentication object
  .getContext().setAuthentication()   — sets authentication (used in JwtAuthFilter)
  .clearContext()                     — clears after request (done automatically)

Authentication
  .getPrincipal()                     — the User / UserPrincipal object
  .getAuthorities()                   — list of roles
  .getName()                          — the username (email)
  .isAuthenticated()                  — true after successful auth

@AuthenticationPrincipal              — injects principal into controller method param
@CurrentUser                          — custom meta-annotation wrapping @AuthenticationPrincipal

ThreadLocal storage — works for sync request threads
  Problem: @Async methods lose the context
  Fix: pass userId explicitly, or use DelegatingSecurityContextAsyncTaskExecutor
```
