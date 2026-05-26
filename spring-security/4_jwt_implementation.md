# 33 · Spring Security — JWT Implementation

> This note builds the complete working JWT implementation: JwtService, JwtAuthFilter,
> SecurityConfig, and the auth endpoints. Every class shown here connects to the theory
> in notes 30–32.

---

## Dependencies

```xml
<!-- pom.xml -->

<!-- Spring Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- JJWT — JWT library (0.12.x API) -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.3</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.3</version>
    <scope>runtime</scope>
</dependency>
```

JJWT has two distinct API versions. This note uses **0.12.x** (current). If you see
`Jwts.parser().setSigningKey(...)` in older code, that is the deprecated 0.11.x API.

---

## Configuration

```yaml
# application.yml
app:
  jwt:
    secret: ${JWT_SECRET}           # loaded from environment variable
    expiration: 86400000            # 24 hours in milliseconds
```

```
# .env (local development only — never commit this file)
JWT_SECRET=8f3a9c7e2b1d4f6e8a0c2e4g6h8j0l2n4p6r8t0v2x4z6b8d0f2h4j6l8n0p2r4t
```

The secret must be at least 256 bits (32 characters) for HMAC-SHA256.
Generate one with: `openssl rand -hex 32`

---

## JwtService

Handles all JWT operations: generating tokens, extracting claims, and validating.

```java
@Service
public class JwtService {

    @Value("${app.jwt.secret}")
    private String secretKey;

    @Value("${app.jwt.expiration}")
    private long jwtExpiration;

    // ── Key construction ──────────────────────────────────────────────────────

    private SecretKey getSigningKey() {
        byte[] keyBytes = Decoders.BASE64.decode(secretKey);
        return Keys.hmacShaKeyFor(keyBytes);
    }

    // ── Token generation ──────────────────────────────────────────────────────

    public String generateToken(UserDetails userDetails) {
        return generateToken(Map.of(), userDetails);
    }

    public String generateToken(Map<String, Object> extraClaims, UserDetails userDetails) {
        return Jwts.builder()
                .claims(extraClaims)
                .subject(userDetails.getUsername())           // sub = email
                .issuedAt(new Date())                         // iat
                .expiration(new Date(System.currentTimeMillis() + jwtExpiration)) // exp
                .signWith(getSigningKey())                    // HS256 by default
                .compact();
    }

    // ── Claim extraction ──────────────────────────────────────────────────────

    public String extractUsername(String token) {
        return extractClaim(token, Claims::getSubject);
    }

    public Date extractExpiration(String token) {
        return extractClaim(token, Claims::getExpiration);
    }

    public <T> T extractClaim(String token, Function<Claims, T> claimsResolver) {
        final Claims claims = extractAllClaims(token);
        return claimsResolver.apply(claims);
    }

    private Claims extractAllClaims(String token) {
        return Jwts.parser()
                .verifyWith(getSigningKey())
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }

    // ── Validation ────────────────────────────────────────────────────────────

    public boolean isTokenValid(String token, UserDetails userDetails) {
        final String username = extractUsername(token);
        return username.equals(userDetails.getUsername()) && !isTokenExpired(token);
    }

    private boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }
}
```

`extractAllClaims` will throw `JwtException` (a `RuntimeException`) if the token is
malformed, has an invalid signature, or is expired. The filter catches this.

---

## DTOs — AuthRequest and AuthResponse

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class AuthRequest {

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;

    @NotBlank(message = "Password is required")
    @Size(min = 8, message = "Password must be at least 8 characters")
    private String password;
}
```

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AuthResponse {
    private String accessToken;
    private String tokenType = "Bearer";
}
```

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class RegisterRequest {

    @NotBlank
    @Email
    private String email;

    @NotBlank
    @Size(min = 8)
    private String password;
}
```

---

## AuthService — Login and Register

```java
@Service
@RequiredArgsConstructor
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;

    public AuthResponse register(RegisterRequest request) {
        if (userRepository.findByEmail(request.getEmail()).isPresent()) {
            throw new DuplicateResourceException("Email already registered");
        }

        User user = User.builder()
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword()))
                .role(Role.ROLE_USER)
                .build();

        userRepository.save(user);

        String token = jwtService.generateToken(user);
        return AuthResponse.builder().accessToken(token).build();
    }

    public AuthResponse login(AuthRequest request) {
        // This line calls DaoAuthenticationProvider internally.
        // It loads the user, checks the password, checks enabled/locked/expired.
        // Throws AuthenticationException if anything fails → caught by the entry point → 401
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getEmail(),
                        request.getPassword()
                )
        );

        // If we reach here, authentication succeeded
        User user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(() -> new UsernameNotFoundException("User not found"));

        String token = jwtService.generateToken(user);
        return AuthResponse.builder().accessToken(token).build();
    }
}
```

---

## AuthController

```java
@RestController
@RequestMapping("/api/auth")
@RequiredArgsConstructor
public class AuthController {

    private final AuthService authService;

    @PostMapping("/register")
    public ResponseEntity<AuthResponse> register(@Valid @RequestBody RegisterRequest request) {
        return ResponseEntity.status(HttpStatus.CREATED).body(authService.register(request));
    }

    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@Valid @RequestBody AuthRequest request) {
        return ResponseEntity.ok(authService.login(request));
    }
}
```

---

## JwtAuthFilter — The Key Filter

`OncePerRequestFilter` guarantees the filter runs exactly once per request, even in
forward/include chains within the servlet container.

```java
@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {

        final String authHeader = request.getHeader("Authorization");

        // No token — pass through, other filters (AnonymousAuthFilter) handle it
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        final String jwt = authHeader.substring(7);
        final String userEmail;

        try {
            userEmail = jwtService.extractUsername(jwt);
        } catch (JwtException e) {
            // Malformed, expired, or invalid signature — pass through
            // The request will reach AuthorizationFilter as anonymous → 401
            filterChain.doFilter(request, response);
            return;
        }

        // Only authenticate if not already authenticated
        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(userEmail);

            if (jwtService.isTokenValid(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken =
                        new UsernamePasswordAuthenticationToken(
                                userDetails,
                                null,                          // credentials — cleared
                                userDetails.getAuthorities()
                        );
                authToken.setDetails(
                        new WebAuthenticationDetailsSource().buildDetails(request)
                );
                // Set in SecurityContext — downstream filters see the user as authenticated
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```

The check `SecurityContextHolder.getContext().getAuthentication() == null` prevents
re-authenticating on every filter chain re-entry (e.g., internal forwards).

---

## SecurityConfig — The Complete Configuration

```java
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {

    private final JwtAuthFilter jwtAuthFilter;
    private final UserDetailsService userDetailsService;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // Stateless API — no session needed
            .sessionManagement(session ->
                session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))

            // Disable CSRF — stateless JWT does not need it
            .csrf(csrf -> csrf.disable())

            // CORS — wire in the CorsConfigurationSource bean
            .cors(cors -> cors.configurationSource(corsConfigurationSource()))

            // URL authorization rules
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()       // login, register
                .requestMatchers("/api/admin/**").hasRole("ADMIN") // admin only
                .anyRequest().authenticated()                       // everything else requires login
            )

            // Custom 401/403 handlers
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint((request, response, authException) -> {
                    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
                    response.setContentType(MediaType.APPLICATION_JSON_VALUE);
                    response.getWriter().write("{\"error\": \"Authentication required\"}");
                })
                .accessDeniedHandler((request, response, accessDeniedException) -> {
                    response.setStatus(HttpServletResponse.SC_FORBIDDEN);
                    response.setContentType(MediaType.APPLICATION_JSON_VALUE);
                    response.getWriter().write("{\"error\": \"Access denied\"}");
                })
            )

            // Insert JwtAuthFilter before UsernamePasswordAuthenticationFilter
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

        return http.build();
    }

    @Bean
    public AuthenticationProvider authenticationProvider() {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
        provider.setUserDetailsService(userDetailsService);
        provider.setPasswordEncoder(passwordEncoder());
        return provider;
    }

    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config)
            throws Exception {
        return config.getAuthenticationManager();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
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

`SessionCreationPolicy.STATELESS` tells Spring Security to never create or use an
HTTP session. Every request must carry its own authentication via the JWT.

---

## How the Pieces Connect

```
POST /api/auth/login
  → AuthController.login()
  → AuthService.login()
  → authenticationManager.authenticate()        ← triggers DaoAuthenticationProvider
      → userDetailsService.loadUserByUsername()  ← loads user from DB
      → passwordEncoder.matches()                ← checks BCrypt hash
      → returns authenticated token
  → jwtService.generateToken()                  ← creates signed JWT
  → returns { accessToken: "eyJ..." }
```

```
GET /api/customers
  Authorization: Bearer eyJ...

  → JwtAuthFilter.doFilterInternal()
      → jwtService.extractUsername()             ← reads "sub" claim
      → userDetailsService.loadUserByUsername()  ← loads user from DB
      → jwtService.isTokenValid()                ← checks signature + expiry
      → SecurityContextHolder.setAuthentication() ← marks user as authenticated
  → AuthorizationFilter
      → checks if ROLE_USER can access GET /api/customers
      → passes
  → CustomerController.getAll()
```

---

## Project Structure

```
src/main/java/com/example/
├── config/
│   └── SecurityConfig.java
├── security/
│   ├── JwtAuthFilter.java
│   └── JwtService.java
├── auth/
│   ├── AuthController.java
│   ├── AuthService.java
│   ├── AuthRequest.java
│   ├── AuthResponse.java
│   └── RegisterRequest.java
├── user/
│   ├── User.java          (implements UserDetails)
│   ├── UserRepository.java
│   ├── UserDetailsServiceImpl.java
│   └── Role.java
```

---

## Common Mistakes

### Missing UserDetailsService bean

If you have multiple `UserDetailsService` implementations or define one as a `@Bean` and
also annotate it with `@Service`, Spring cannot determine which to inject. Pick one:
use `@Service` on the class, not `@Bean` in a config.

### Circular dependency

`SecurityConfig` needs `JwtAuthFilter`, which needs `JwtService` and `UserDetailsService`.
If `SecurityConfig` also defines `UserDetailsService` as a `@Bean`, you may get a cycle.
The fix: define `PasswordEncoder` and `AuthenticationProvider` in `SecurityConfig`;
keep `UserDetailsServiceImpl` in its own `@Service` class.

### Session policy not set

Without `SessionCreationPolicy.STATELESS`, Spring Security will create and try to use
sessions even though you're using JWT. Set it explicitly.

### Forgetting to permit /api/auth/**

If the auth endpoints are not permitted, the login request itself will be rejected with
401 — you'll never be able to get a token.

### JwtAuthFilter not inserted before UsernamePasswordAuthenticationFilter

Without `.addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)`,
your filter may run too late in the chain or not at all in the right position.
