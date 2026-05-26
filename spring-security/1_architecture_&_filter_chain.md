# 30 · Spring Security — Architecture & Filter Chain

> Before writing a single line of JWT code, you need to understand how Spring Security
> intercepts requests. Every configuration decision you make — filter ordering, permit rules,
> exception handling — only makes sense once you see the full picture of how a request flows
> through the security layer.

---

## Where Spring Security Lives

Spring Security operates at the **servlet filter level** — below DispatcherServlet, before
Spring MVC ever sees the request. This is important because it means security decisions happen
before routing, before your controllers, and before any Spring MVC processing.

```
HTTP Request
     ↓
Servlet Container (Tomcat)
     ↓
Filter Chain  ←── Spring Security lives here
     ↓
DispatcherServlet
     ↓
Controller
```

Compare this to where interceptors live (covered in note 10 — after DispatcherServlet).
Spring Security cannot be bypassed by anything inside Spring MVC because it runs earlier.

---

## The Three Key Components

### 1. DelegatingFilterProxy

The bridge between the servlet container and the Spring application context.

The servlet container knows nothing about Spring beans — it only knows about servlet
filters registered at startup. `DelegatingFilterProxy` is a regular servlet filter that
Spring Boot registers automatically. Its only job is to look up a specific Spring bean
(`FilterChainProxy`) and delegate every request to it.

```
Servlet Container
  └── DelegatingFilterProxy (registered as "springSecurityFilterChain")
           ↓ delegates to
        FilterChainProxy (Spring bean — has access to all Spring beans)
```

You never interact with `DelegatingFilterProxy` directly. Spring Boot handles its
registration when `spring-boot-starter-security` is on the classpath.

### 2. FilterChainProxy

A Spring bean that holds a list of `SecurityFilterChain` instances. On each request,
it finds the first `SecurityFilterChain` whose URL pattern matches and delegates to it.

```
FilterChainProxy
  ├── SecurityFilterChain #1  matches /api/**
  ├── SecurityFilterChain #2  matches /public/**
  └── SecurityFilterChain #3  matches /**  (catch-all)
```

### 3. SecurityFilterChain

A chain of security filters applied to matching requests. This is what you configure
in your `SecurityConfig` class with the `@Bean` method returning `SecurityFilterChain`.

```java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
    // You are configuring one SecurityFilterChain here
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/auth/**").permitAll()
            .anyRequest().authenticated()
        );
    return http.build();
}
```

---

## The Built-In Filter Order

Spring Security has a set of built-in filters that run in a fixed order. You cannot
reorder the built-in ones. Custom filters (like your `JwtAuthFilter`) are inserted at
a specific position in this order.

The most important built-in filters (in order):

```
1.  DisableEncodeUrlFilter
        Prevents session IDs from appearing in URLs (security hygiene)

2.  SecurityContextHolderFilter
        Loads the SecurityContext from storage (session or new empty context)
        Saves it back after the request completes

3.  HeaderWriterFilter
        Writes security headers: X-Frame-Options, X-XSS-Protection, etc.

4.  CorsFilter
        Handles CORS preflight and applies CORS headers (if configured)

5.  CsrfFilter
        Validates the CSRF token on state-changing requests (POST, PUT, DELETE)
        Disabled in stateless JWT APIs

6.  LogoutFilter
        Handles POST /logout requests

7.  UsernamePasswordAuthenticationFilter
        Handles form-based login (POST /login with username/password)
        Not used in JWT APIs — you replace this with your own login endpoint

8.  BearerTokenAuthenticationFilter  ←── OAuth2 Resource Server only
        Reads Authorization: Bearer tokens (OAuth2)

        [Your JwtAuthFilter goes here — between logout filter and anonymous filter]

9.  AnonymousAuthenticationFilter
        If no Authentication is set by this point, sets AnonymousAuthentication
        This is why unauthenticated requests get a principal, not null

10. ExceptionTranslationFilter
        Translates Spring Security exceptions into HTTP responses:
        AuthenticationException  → 401 Unauthorized
        AccessDeniedException    → 403 Forbidden

11. AuthorizationFilter
        Checks if the authenticated user has permission to access the resource
        Runs after authentication is established
```

---

## Full Request Flow — What Actually Happens

### Authenticated request (valid JWT)

```
Request: GET /api/customers
         Authorization: Bearer eyJhbGc...

1. SecurityContextHolderFilter
   → No existing context — creates empty SecurityContext

2. CorsFilter
   → Processes CORS headers if applicable

3. CsrfFilter
   → GET request — CSRF check skipped (only applies to state-changing methods)

4. [Your JwtAuthFilter]
   → Extracts token from Authorization header
   → Validates the token signature and expiry
   → Loads UserDetails from database
   → Creates UsernamePasswordAuthenticationToken
   → Sets it in SecurityContextHolder
   ✅ Authentication is now established

5. AnonymousAuthenticationFilter
   → Authentication already set — skips

6. ExceptionTranslationFilter
   → No exception — passes through

7. AuthorizationFilter
   → Checks: does this user have permission to GET /api/customers?
   → User is authenticated and has ROLE_USER → ✅ access granted

8. DispatcherServlet → CustomerController.getAll()
```

### Unauthenticated request (no token)

```
Request: GET /api/customers
         (no Authorization header)

1–3. Same as above

4. [Your JwtAuthFilter]
   → No Authorization header found — does nothing, passes through

5. AnonymousAuthenticationFilter
   → No authentication set — creates AnonymousAuthentication
   → Principal = "anonymousUser", authorities = [ROLE_ANONYMOUS]

6. ExceptionTranslationFilter
   → No exception yet — passes through

7. AuthorizationFilter
   → Checks: does anonymous user have permission to GET /api/customers?
   → Rule: anyRequest().authenticated() → anonymous is NOT authenticated
   → Throws AccessDeniedException

Back to ExceptionTranslationFilter (exception was thrown downstream):
   → User is anonymous (not authenticated at all)
   → Calls AuthenticationEntryPoint → returns 401 Unauthorized
```

### Authenticated but insufficient role

```
Request: DELETE /api/admin/users/5
         Authorization: Bearer eyJhbGc...   (user has ROLE_USER, not ROLE_ADMIN)

4. [JwtAuthFilter] sets ROLE_USER authentication ✅

7. AuthorizationFilter
   → Rule: /api/admin/** requires ROLE_ADMIN
   → User has ROLE_USER only
   → Throws AccessDeniedException

ExceptionTranslationFilter:
   → User IS authenticated (not anonymous)
   → Calls AccessDeniedHandler → returns 403 Forbidden
```

---

## 401 vs 403 — The Exact Distinction

This comes up constantly. Spring Security handles both through `ExceptionTranslationFilter`.

```
401 Unauthorized  — "I don't know who you are"
                    No credentials, expired token, invalid token
                    → AuthenticationEntryPoint handles this

403 Forbidden     — "I know who you are, but you can't do this"
                    Valid token, but insufficient role/authority
                    → AccessDeniedHandler handles this
```

```java
// Custom handlers in SecurityConfig
http.exceptionHandling(ex -> ex
    .authenticationEntryPoint((request, response, authException) -> {
        // Triggered on 401
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        response.setContentType("application/json");
        response.getWriter().write("{\"error\": \"Authentication required\"}");
    })
    .accessDeniedHandler((request, response, accessDeniedException) -> {
        // Triggered on 403
        response.setStatus(HttpServletResponse.SC_FORBIDDEN);
        response.setContentType("application/json");
        response.getWriter().write("{\"error\": \"Access denied\"}");
    })
);
```

Without custom handlers, Spring Security returns its default error response format.
Custom handlers let you return the same `ApiResponse` shape you use everywhere else.

---

## Multiple SecurityFilterChains

You can have more than one `SecurityFilterChain` — each handling a different URL pattern
with different security rules.

```java
// Chain 1 — public API (no security)
@Bean
@Order(1)
public SecurityFilterChain publicChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/public/**")   // only applies to /public/**
        .authorizeHttpRequests(auth -> auth.anyRequest().permitAll());
    return http.build();
}

// Chain 2 — admin API (strict rules)
@Bean
@Order(2)
public SecurityFilterChain adminChain(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/admin/**")
        .authorizeHttpRequests(auth -> auth.anyRequest().hasRole("ADMIN"));
    return http.build();
}

// Chain 3 — everything else
@Bean
@Order(3)
public SecurityFilterChain defaultChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated());
    return http.build();
}
```

`@Order` controls which chain is tried first. The first chain whose `securityMatcher`
matches the request wins — the others are skipped.

In most Spring Boot APIs, one `SecurityFilterChain` is enough.

---

## CSRF — Why JWT APIs Disable It

CSRF (Cross-Site Request Forgery) protection is enabled by default in Spring Security.
It generates a secret token per session and requires it on every state-changing request.

But JWT APIs are **stateless** — there is no session. CSRF protection requires session
state to work. Additionally, browsers cannot attach JWT tokens automatically (unlike
cookies), so CSRF attacks do not apply to header-based authentication.

```java
// Always disable CSRF in stateless JWT APIs
http.csrf(csrf -> csrf.disable());
```

If you were building a server-side rendered app (Thymeleaf templates + session cookies),
you would keep CSRF enabled.

---

## Key Mental Model

```
DelegatingFilterProxy        — registered with Tomcat, delegates to Spring
FilterChainProxy             — holds all SecurityFilterChains
SecurityFilterChain          — a list of filters for a URL pattern
  └── filters run in fixed order
        └── your JwtAuthFilter inserts between built-in filters
              └── ExceptionTranslationFilter converts exceptions to 401/403
                    └── AuthorizationFilter checks permissions last
```

When something goes wrong with security, start from this mental model:
- 401 → authentication filter did not set a valid Authentication
- 403 → authentication was set but AuthorizationFilter denied access
- Filter not running → check filter position and URL matcher
- Rule not applied → check request matcher pattern in SecurityConfig
