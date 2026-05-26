# 36 · Spring Security — Refresh Tokens

> Access tokens expire quickly. Refresh tokens let users stay logged in without
> re-entering credentials. This note covers the pattern, the implementation, and
> why refresh tokens must be stored in the database.

---

## Why Short-Lived Access Tokens

JWTs cannot be invalidated before they expire (see note 32). If an access token is stolen,
the attacker can use it until expiry.

```
Access token exp = 24 hours
Token stolen at 10:00 AM → attacker has access until 10:00 AM tomorrow

Access token exp = 15 minutes
Token stolen at 10:00 AM → attacker has access until 10:15 AM
```

Short expiry limits the damage window. But a 15-minute expiry means the user has to
re-login every 15 minutes — unacceptable UX.

**Solution: access token + refresh token.**

```
Access token:
  - 15 minutes to 1 hour expiry
  - Sent on every API request (Authorization: Bearer <token>)
  - Stateless — not stored in DB
  - Short expiry = small damage window if stolen

Refresh token:
  - 7 to 30 days expiry
  - Sent only to /auth/refresh endpoint
  - Stored in DB — can be revoked
  - Invalidated on logout
```

---

## The Refresh Token Entity

Refresh tokens are stored in the database so they can be invalidated (on logout or
suspicious activity).

```java
@Entity
@Table(name = "refresh_tokens")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class RefreshToken {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String token;                       // random UUID or secure random string

    @Column(nullable = false)
    private Instant expiresAt;

    @Column(nullable = false)
    private boolean revoked = false;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;
}
```

```java
public interface RefreshTokenRepository extends JpaRepository<RefreshToken, Long> {
    Optional<RefreshToken> findByToken(String token);
    void deleteByUser(User user);                // for logout — delete all user's tokens
}
```

Flyway migration:

```sql
-- V{n}__create_refresh_tokens_table.sql
CREATE TABLE refresh_tokens (
    id         BIGINT       NOT NULL AUTO_INCREMENT,
    token      VARCHAR(255) NOT NULL,
    expires_at DATETIME(6)  NOT NULL,
    revoked    BOOLEAN      NOT NULL DEFAULT FALSE,
    user_id    BIGINT       NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_refresh_token (token),
    CONSTRAINT fk_refresh_token_user
        FOREIGN KEY (user_id) REFERENCES users (id) ON DELETE CASCADE
);
```

---

## RefreshTokenService

```java
@Service
@RequiredArgsConstructor
public class RefreshTokenService {

    @Value("${app.jwt.refresh-expiration}")
    private long refreshExpiration;   // e.g. 604800000 = 7 days in ms

    private final RefreshTokenRepository refreshTokenRepository;

    public RefreshToken createRefreshToken(User user) {
        RefreshToken refreshToken = RefreshToken.builder()
                .token(UUID.randomUUID().toString())
                .expiresAt(Instant.now().plusMillis(refreshExpiration))
                .revoked(false)
                .user(user)
                .build();

        return refreshTokenRepository.save(refreshToken);
    }

    public RefreshToken verifyExpiration(RefreshToken token) {
        if (token.isRevoked()) {
            refreshTokenRepository.delete(token);
            throw new TokenRefreshException("Refresh token was revoked. Please log in again.");
        }

        if (token.getExpiresAt().compareTo(Instant.now()) < 0) {
            refreshTokenRepository.delete(token);
            throw new TokenRefreshException("Refresh token expired. Please log in again.");
        }

        return token;
    }

    @Transactional
    public void deleteByUser(User user) {
        refreshTokenRepository.deleteByUser(user);
    }
}
```

---

## Updated AuthResponse and DTOs

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class AuthResponse {
    private String accessToken;
    private String refreshToken;
    private String tokenType = "Bearer";
}
```

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class RefreshRequest {

    @NotBlank(message = "Refresh token is required")
    private String refreshToken;
}
```

---

## Updated AuthService

```java
@Service
@RequiredArgsConstructor
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;
    private final JwtService jwtService;
    private final AuthenticationManager authenticationManager;
    private final RefreshTokenService refreshTokenService;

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
        return buildAuthResponse(user);
    }

    public AuthResponse login(AuthRequest request) {
        authenticationManager.authenticate(
                new UsernamePasswordAuthenticationToken(
                        request.getEmail(),
                        request.getPassword()
                )
        );

        User user = userRepository.findByEmail(request.getEmail())
                .orElseThrow(() -> new UsernameNotFoundException("User not found"));

        // Invalidate any existing refresh tokens before issuing a new one
        refreshTokenService.deleteByUser(user);

        return buildAuthResponse(user);
    }

    public AuthResponse refreshAccessToken(String requestToken) {
        RefreshToken refreshToken = refreshTokenRepository.findByToken(requestToken)
                .orElseThrow(() -> new TokenRefreshException(
                        "Refresh token not found. Please log in again."));

        refreshTokenService.verifyExpiration(refreshToken);  // throws if expired/revoked

        User user = refreshToken.getUser();

        // Token rotation: invalidate old token, issue new pair
        refreshTokenRepository.delete(refreshToken);
        return buildAuthResponse(user);
    }

    @Transactional
    public void logout(Long userId) {
        User user = userRepository.findById(userId)
                .orElseThrow(() -> new ResourceNotFoundException("User", userId));
        refreshTokenService.deleteByUser(user);
        // Access token remains valid until expiry — intentional, it's short-lived
    }

    private AuthResponse buildAuthResponse(User user) {
        String accessToken = jwtService.generateToken(user);
        RefreshToken refreshToken = refreshTokenService.createRefreshToken(user);

        return AuthResponse.builder()
                .accessToken(accessToken)
                .refreshToken(refreshToken.getToken())
                .build();
    }

    // Field injection needed for refreshTokenRepository used in refreshAccessToken
    private final RefreshTokenRepository refreshTokenRepository;
}
```

---

## Updated AuthController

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

    @PostMapping("/refresh")
    public ResponseEntity<AuthResponse> refresh(@Valid @RequestBody RefreshRequest request) {
        return ResponseEntity.ok(authService.refreshAccessToken(request.getRefreshToken()));
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(@AuthenticationPrincipal User currentUser) {
        authService.logout(currentUser.getId());
        return ResponseEntity.noContent().build();
    }
}
```

The `/auth/refresh` and `/auth/logout` endpoints must be permitted in SecurityConfig:

```java
.requestMatchers("/api/auth/**").permitAll()   // covers register, login, refresh
// OR be more explicit:
.requestMatchers("/api/auth/register", "/api/auth/login", "/api/auth/refresh").permitAll()
.requestMatchers("/api/auth/logout").authenticated()  // logout needs a valid access token
```

---

## Token Rotation

When a refresh token is used, it is immediately deleted and a new one is issued.
This is called **refresh token rotation**.

```
Client has:
  accessToken (exp: 15 min)
  refreshToken-A (stored in DB)

accessToken expires → client calls POST /auth/refresh { refreshToken: "refreshToken-A" }

Server:
  1. Finds refreshToken-A in DB
  2. Validates it (not expired, not revoked)
  3. Deletes refreshToken-A
  4. Issues new accessToken + refreshToken-B

Client now has:
  new accessToken (exp: 15 min)
  refreshToken-B (stored in DB)
```

Why rotation matters:

```
If refreshToken-A is stolen:
  Attacker uses refreshToken-A → server issues refreshToken-B to attacker
  Legitimate client tries to use refreshToken-A → not found in DB → forced re-login

  This signals a token theft: both the attacker and the client try to use the old token.
  At this point, you can invalidate all tokens for this user.
```

---

## The JWT Blacklist Problem

If you need to invalidate an access token before it expires (e.g., after a password
change), you have a problem: JWT is stateless by design.

### Option 1 — Ignore it, accept the risk

Short expiry + refresh token rotation limits the damage. Many production APIs use this.
An access token stolen for 15 minutes is an acceptable risk for most applications.

### Option 2 — Redis blacklist

On logout or password change, add the token's `jti` (JWT ID) to a Redis set with a TTL
equal to the token's remaining lifetime.

```java
// In JwtAuthFilter, after validating the token:
if (tokenBlacklistService.isBlacklisted(jti)) {
    filterChain.doFilter(request, response);
    return;
}
```

```java
@Service
@RequiredArgsConstructor
public class TokenBlacklistService {

    private final StringRedisTemplate redisTemplate;

    public void blacklist(String jti, long remainingMs) {
        redisTemplate.opsForValue().set(
                "blacklist:" + jti,
                "1",
                remainingMs,
                TimeUnit.MILLISECONDS
        );
    }

    public boolean isBlacklisted(String jti) {
        return Boolean.TRUE.equals(redisTemplate.hasKey("blacklist:" + jti));
    }
}
```

This reintroduces statefulness for access tokens but only for invalidated ones.
The Redis lookup is fast (O(1)) and the entries expire automatically.

### Option 3 — Short expiry + accept stateful refresh tokens

The pragmatic approach used by most REST APIs:
- Access tokens expire in 15 minutes — small theft window, fully stateless
- Refresh tokens are stored in DB — can be revoked immediately
- On logout: delete refresh tokens from DB (prevents re-issuing)
- On password change: delete all refresh tokens (forces re-login on all devices)

---

## Configuration

```yaml
# application.yml
app:
  jwt:
    secret: ${JWT_SECRET}
    expiration: 900000          # 15 minutes in milliseconds
    refresh-expiration: 604800000   # 7 days in milliseconds
```

---

## Custom Exception

```java
@ResponseStatus(HttpStatus.FORBIDDEN)
public class TokenRefreshException extends RuntimeException {
    public TokenRefreshException(String message) {
        super(message);
    }
}
```

Handle it in your global exception handler:

```java
@ExceptionHandler(TokenRefreshException.class)
public ResponseEntity<ApiResponse<Void>> handleTokenRefresh(TokenRefreshException ex) {
    return ResponseEntity.status(HttpStatus.FORBIDDEN)
            .body(ApiResponse.error(ex.getMessage()));
}
```

---

## Summary — Refresh Token Flow

```
1.  POST /auth/login
    → Server: validate credentials, create access token (15min) + refresh token (7days)
    → Store refresh token in DB
    → Return { accessToken, refreshToken }

2.  API requests (while access token is valid)
    → Authorization: Bearer <accessToken>
    → Server: validate JWT signature + expiry only (no DB lookup)

3.  Access token expires → API returns 401
    → Client: POST /auth/refresh { refreshToken: "..." }
    → Server: find in DB, verify not expired/revoked
    → Server: delete old refresh token, create new access + refresh token pair (rotation)
    → Return { accessToken, refreshToken }

4.  POST /auth/logout
    → Server: delete all refresh tokens for this user
    → Client: discard both tokens
    → Access token remains valid until expiry (15 min max)
```
