# 27 · CORS Configuration

> Any Spring Boot API consumed by a browser frontend on a different origin will fail
> with a CORS error until you explicitly allow it. This note explains why and how to fix it.

---

## What CORS Is and Why It Exists

CORS (Cross-Origin Resource Sharing) is a **browser security mechanism**. It is not
something Spring enforces — it is enforced by the browser itself.

**Same-origin policy:** A browser will block JavaScript from reading responses from a
different origin unless the server explicitly permits it.

```
Origin = protocol + domain + port

http://localhost:3000  ← your React frontend
http://localhost:8080  ← your Spring Boot API

These are DIFFERENT origins (different port).
A fetch() from React to the API is a cross-origin request.
The browser blocks the response unless the API sends CORS headers back.
```

```
Browser sends:   GET http://localhost:8080/api/customers
                 Origin: http://localhost:3000

Server must respond with:
                 Access-Control-Allow-Origin: http://localhost:3000
                 (or *)

If the server does NOT include this header:
                 Browser blocks the response — JavaScript cannot read it
                 Network tab shows: "CORS policy: No 'Access-Control-Allow-Origin' header"
```

CORS is purely a browser restriction. Tools like Postman, curl, or server-to-server
calls are not affected — they ignore CORS headers entirely.

---

## Preflight Requests

For requests that might change server state (POST, PUT, DELETE) or have custom headers,
the browser sends an **OPTIONS preflight** before the actual request.

```
1. Browser sends preflight:
   OPTIONS /api/customers
   Origin: http://localhost:3000
   Access-Control-Request-Method: POST
   Access-Control-Request-Headers: Content-Type, Authorization

2. Server must respond with:
   HTTP 200 OK
   Access-Control-Allow-Origin: http://localhost:3000
   Access-Control-Allow-Methods: GET, POST, PUT, DELETE
   Access-Control-Allow-Headers: Content-Type, Authorization
   Access-Control-Max-Age: 3600   ← browser caches preflight for this many seconds

3. If preflight succeeds, browser sends the actual POST request
```

Spring handles preflight responses automatically once CORS is configured.

---

## Option 1 — @CrossOrigin on a Controller

The simplest approach. Applies to a single controller or method.

```java
// On the entire controller
@RestController
@RequestMapping("/api/customers")
@CrossOrigin(origins = "http://localhost:3000")
public class CustomerController {
    // all methods in this controller allow requests from localhost:3000
}

// On a specific method
@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    @GetMapping
    @CrossOrigin(origins = "http://localhost:3000")
    public ResponseEntity<List<CustomerDTO>> getAll() { ... }
}

// Multiple origins
@CrossOrigin(origins = { "http://localhost:3000", "https://myapp.com" })

// Allow all origins — only for fully public APIs
@CrossOrigin(origins = "*")
```

`@CrossOrigin` is fine for quick prototyping but becomes repetitive on every controller.
Use the global configuration instead.

---

## Option 2 — Global CORS Configuration (Recommended)

Configure once, applies everywhere. Cleaner and easier to maintain.

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {

        registry.addMapping("/api/**")           // apply to all /api/* routes
                .allowedOrigins(
                    "http://localhost:3000",      // React dev server
                    "https://myapp.com"           // production frontend
                )
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                .allowedHeaders("*")             // allow any header
                .allowCredentials(true)          // allow cookies and auth headers
                .maxAge(3600);                   // cache preflight for 1 hour
    }
}
```

### allowedOrigins vs allowedOriginPatterns

```java
// Exact origins — straightforward
.allowedOrigins("http://localhost:3000")

// Wildcard patterns — useful for dynamic subdomains
.allowedOriginPatterns("https://*.myapp.com")   // any subdomain of myapp.com
```

> You cannot use `.allowedOrigins("*")` together with `.allowCredentials(true)`.
> If credentials are needed (cookies, Authorization header), you must list explicit origins.
> Use `.allowedOriginPatterns("*")` if you truly need both — but think carefully about
> whether allowing all origins with credentials is what you want.

---

## CORS Configuration in application.yml

For simple cases Spring Boot supports basic CORS config in `application.yml`:

```yaml
spring:
  mvc:
    cors:
      allowed-origins: "http://localhost:3000,https://myapp.com"
      allowed-methods: "GET,POST,PUT,DELETE,OPTIONS"
      allowed-headers: "*"
      allow-credentials: true
      max-age: 3600
```

This is less flexible than `WebMvcConfigurer` but sufficient when you have one frontend.

---

## CORS With Spring Security

When Spring Security is on the classpath, it intercepts requests **before** Spring MVC.
The `WebMvcConfigurer` CORS config is never reached for secured requests unless you
explicitly enable CORS in the security configuration too.

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .cors(cors -> cors.configurationSource(corsConfigurationSource())) // enable CORS
            .csrf(csrf -> csrf.disable())
            // ... rest of security config
        ;
        return http.build();
    }

    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOrigins(List.of("http://localhost:3000", "https://myapp.com"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/api/**", config);
        return source;
    }
}
```

Without Spring Security, `WebMvcConfigurer.addCorsMappings()` is sufficient.
With Spring Security, use `CorsConfigurationSource` as a bean and wire it into
`HttpSecurity`.

---

## Dev vs Prod — Different Allowed Origins

Use profiles to allow localhost in dev without exposing it in production.

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Value("${app.cors.allowed-origins}")
    private String[] allowedOrigins;

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins(allowedOrigins)
                .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
}
```

```yaml
# application-dev.yml
app:
  cors:
    allowed-origins: "http://localhost:3000,http://localhost:5173"

# application-prod.yml
app:
  cors:
    allowed-origins: "https://myapp.com"
```

---

## Common Mistakes

### Mistake 1 — Configuring CORS in MVC but having Spring Security override it

If CORS errors persist after adding `WebMvcConfigurer`, Spring Security is likely blocking
the preflight OPTIONS request before it reaches Spring MVC. Add CORS config to
`SecurityFilterChain` as shown above.

### Mistake 2 — Forgetting OPTIONS in allowed methods

Preflight requests use the HTTP OPTIONS method. If you only allow GET, POST, PUT, DELETE
and forget OPTIONS, preflights will be blocked.

```java
.allowedMethods("GET", "POST", "PUT", "DELETE")    // BAD — preflight blocked
.allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")  // GOOD
```

### Mistake 3 — Using allowedOrigins("*") with allowCredentials(true)

```java
// This will throw an exception at startup or silently fail
.allowedOrigins("*").allowCredentials(true)

// Fix — either list explicit origins or use allowedOriginPatterns
.allowedOriginPatterns("*").allowCredentials(true)   // works but be careful
.allowedOrigins("http://localhost:3000").allowCredentials(true)  // explicit is safer
```

### Mistake 4 — CORS is not a security mechanism on the server side

CORS only protects browser users. It does not prevent server-to-server calls, Postman,
or curl from accessing your API. Do not rely on CORS as a security boundary — use
authentication (Spring Security + JWT) for that.
