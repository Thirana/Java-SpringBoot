# 31 · Spring Security — Authentication & Passwords

> Authentication answers "who are you?". This note covers the full object model Spring
> Security uses to represent identity, the interfaces you implement to connect it to your
> database, and how BCrypt protects stored passwords.

---

## Authentication vs Authorization — The Exact Difference

These two words are often confused. Spring Security treats them as entirely separate concerns.

```
Authentication  — Who are you?
                  Verify identity by checking credentials (username + password, token)
                  Result: you are John, with roles [ROLE_USER]

Authorization   — What can you do?
                  Check if the authenticated identity has permission for this resource
                  Result: John can read customers but cannot delete them
```

Spring Security's filter chain always authenticates first, then authorizes. You cannot
check permissions until you know who the user is.

---

## The Authentication Object

`Authentication` is the central Spring Security interface. It represents a principal
(the user) and their credentials/authorities.

```java
public interface Authentication extends Principal, Serializable {
    Collection<? extends GrantedAuthority> getAuthorities(); // roles/permissions
    Object getCredentials();   // the password (cleared after auth succeeds)
    Object getDetails();       // additional details (IP address, session ID)
    Object getPrincipal();     // the user — usually a UserDetails object
    boolean isAuthenticated(); // true after successful authentication
}
```

Before authentication: `isAuthenticated() = false`, principal = submitted username string
After authentication: `isAuthenticated() = true`, principal = loaded `UserDetails` object

The concrete implementation you work with most is `UsernamePasswordAuthenticationToken`.

```java
// Before authentication — carries the raw credentials
UsernamePasswordAuthenticationToken unauthenticated =
    new UsernamePasswordAuthenticationToken("john@example.com", "rawPassword");

// After authentication — carries the verified UserDetails
UsernamePasswordAuthenticationToken authenticated =
    new UsernamePasswordAuthenticationToken(
        userDetails,           // principal — the loaded user
        null,                  // credentials — cleared for security
        userDetails.getAuthorities()  // roles
    );
```

---

## UserDetails — The User Contract

`UserDetails` is the interface Spring Security uses to represent a user. When Spring
Security needs to load a user, it always expects a `UserDetails` back.

```java
public interface UserDetails extends Serializable {
    String getUsername();
    String getPassword();                                  // hashed password
    Collection<? extends GrantedAuthority> getAuthorities(); // roles
    boolean isAccountNonExpired();    // false = account expired
    boolean isAccountNonLocked();     // false = account locked
    boolean isCredentialsNonExpired(); // false = password must be changed
    boolean isEnabled();               // false = account disabled
}
```

The four boolean methods let you model account states. If any returns `false`, Spring
Security rejects authentication with an appropriate exception — you never need to check
these manually.

### Implementing UserDetails on your User entity

The most common approach: make your `User` entity implement `UserDetails`.

```java
@Entity
@Table(name = "users")
@Getter
@Setter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class User implements UserDetails {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 100)
    private String email;

    @Column(nullable = false)
    private String password;   // BCrypt hash — never plain text

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private Role role;

    private boolean enabled = true;

    // ── UserDetails contract ────────────────────────────────────────────────

    @Override
    public String getUsername() {
        return email;   // use email as the username
    }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(role.name()));
        // role.name() returns "ROLE_USER" or "ROLE_ADMIN"
    }

    @Override public boolean isAccountNonExpired()    { return true; }
    @Override public boolean isAccountNonLocked()     { return true; }
    @Override public boolean isCredentialsNonExpired(){ return true; }
    @Override public boolean isEnabled()              { return enabled; }
}
```

```java
public enum Role {
    ROLE_USER,
    ROLE_ADMIN
}
```

### Alternative: Separate UserPrincipal wrapper

A cleaner separation — the entity has no Spring Security dependency:

```java
public class UserPrincipal implements UserDetails {

    private final User user;

    public UserPrincipal(User user) {
        this.user = user;
    }

    @Override public String getUsername()  { return user.getEmail(); }
    @Override public String getPassword()  { return user.getPassword(); }

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(user.getRole().name()));
    }

    @Override public boolean isAccountNonExpired()     { return true; }
    @Override public boolean isAccountNonLocked()      { return true; }
    @Override public boolean isCredentialsNonExpired() { return true; }
    @Override public boolean isEnabled()               { return user.isEnabled(); }

    // Expose the underlying user for access in the security context
    public User getUser() { return user; }
    public Long getId()   { return user.getId(); }
}
```

The wrapper approach is better for larger projects where the entity and security
concerns should evolve independently. Both are valid.

---

## UserDetailsService — Loading a User

`UserDetailsService` is the interface Spring Security calls when it needs to load a
user by username (usually email). You implement it once.

```java
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```

Your implementation:

```java
@Service
@RequiredArgsConstructor
public class UserDetailsServiceImpl implements UserDetailsService {

    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        return userRepository.findByEmail(email)
                .orElseThrow(() -> new UsernameNotFoundException(
                        "User not found with email: " + email));
    }
    // If User implements UserDetails, return it directly.
    // If using UserPrincipal wrapper: return new UserPrincipal(user);
}
```

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
```

`UsernameNotFoundException` is a Spring Security exception. Throwing it signals that
the user does not exist. Spring Security catches it internally and converts it to an
authentication failure.

---

## The Authentication Flow — Step by Step

When a user submits credentials (through your login endpoint or a form), this is the
exact sequence Spring Security follows:

```
1.  Your code calls authenticationManager.authenticate(token)
    where token = new UsernamePasswordAuthenticationToken(email, rawPassword)
           ↓
2.  AuthenticationManager (ProviderManager) iterates its providers
           ↓
3.  DaoAuthenticationProvider handles UsernamePasswordAuthenticationToken
           ↓
4.  DaoAuthenticationProvider calls userDetailsService.loadUserByUsername(email)
           ↓
5.  Your UserDetailsService loads the User from the database
           ↓
6.  DaoAuthenticationProvider checks: passwordEncoder.matches(rawPassword, storedHash)
           ↓
    If password is WRONG:
        throws BadCredentialsException → authentication fails → 401
    If account is DISABLED:
        throws DisabledException → authentication fails → 401
    If account is LOCKED:
        throws LockedException → authentication fails → 401
           ↓
7.  Password is CORRECT — DaoAuthenticationProvider creates authenticated token:
    new UsernamePasswordAuthenticationToken(userDetails, null, authorities)
           ↓
8.  The authenticated token is returned to your code
           ↓
9.  Your code generates a JWT and returns it to the client
```

---

## AuthenticationManager and AuthenticationProvider

### AuthenticationManager

The entry point for authentication. One method:

```java
public interface AuthenticationManager {
    Authentication authenticate(Authentication authentication)
        throws AuthenticationException;
}
```

`ProviderManager` is the standard implementation. It holds a list of
`AuthenticationProvider` instances and delegates to the first one that can handle
the given `Authentication` type.

### AuthenticationProvider

Handles a specific type of authentication:

```java
public interface AuthenticationProvider {
    Authentication authenticate(Authentication authentication) throws AuthenticationException;
    boolean supports(Class<?> authentication); // which type this handles
}
```

`DaoAuthenticationProvider` supports `UsernamePasswordAuthenticationToken` and uses
`UserDetailsService` + `PasswordEncoder` to authenticate.

```java
// Spring Boot auto-creates DaoAuthenticationProvider when you provide
// UserDetailsService and PasswordEncoder beans. But you can configure it explicitly:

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
```

You need to expose `AuthenticationManager` as a bean so your login endpoint can inject
and call it.

---

## Password Encoding — BCrypt

Passwords are never stored in plain text. They are hashed with BCrypt before storage.

### Why BCrypt specifically

BCrypt is a **slow hashing algorithm** designed for passwords. Every hash includes:

1. **A random salt** — prevents rainbow table attacks (pre-computed hash databases)
2. **A cost factor** — controls how slow the computation is (default: 10 rounds)

```
BCrypt hash of "password123":
$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy
 ↑  ↑  ↑
 |  |  └── 22 characters of salt + 31 characters of hash
 |  └── cost factor (10 = 2^10 = 1024 rounds)
 └── BCrypt version
```

Each hash contains its own salt, so the same password produces a different hash every time:

```
"password123" → $2a$10$N9qo8uLO...  (different each call)
"password123" → $2a$10$7hP3kL...   (different hash, same password)
```

`BCryptPasswordEncoder.matches(rawPassword, storedHash)` re-computes the hash using
the salt extracted from the stored hash and compares. You never decrypt.

### Setting up PasswordEncoder

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();           // default cost = 10
    // return new BCryptPasswordEncoder(12);      // higher cost = slower = more secure
}
```

Cost factor 10 takes ~100ms per hash on modern hardware. Cost 12 takes ~400ms.
Higher is more secure but slower for users. 10–12 is the recommended range.

### Encoding on registration

```java
@Service
@RequiredArgsConstructor
public class AuthService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public void register(RegisterRequest request) {
        if (userRepository.findByEmail(request.getEmail()).isPresent()) {
            throw new DuplicateResourceException("Email already registered");
        }

        User user = User.builder()
                .email(request.getEmail())
                .password(passwordEncoder.encode(request.getPassword())) // ← hash here
                .role(Role.ROLE_USER)
                .build();

        userRepository.save(user);
    }
}
```

`passwordEncoder.encode()` is called exactly once — when the user registers or
changes their password. The hash is stored. The raw password is never stored anywhere.

---

## Common Authentication Exceptions

| Exception | Meaning | HTTP result |
|---|---|---|
| `UsernameNotFoundException` | User not found in DB | 401 |
| `BadCredentialsException` | Wrong password | 401 |
| `DisabledException` | `isEnabled()` returns false | 401 |
| `LockedException` | `isAccountNonLocked()` returns false | 401 |
| `CredentialsExpiredException` | `isCredentialsNonExpired()` returns false | 401 |
| `AccountExpiredException` | `isAccountNonExpired()` returns false | 401 |

Spring Security catches all `AuthenticationException` subclasses and routes them to
the `AuthenticationEntryPoint` (your 401 handler).

> `UsernameNotFoundException` is a subclass of `BadCredentialsException` when
> `DaoAuthenticationProvider.setHideUserNotFoundExceptions(true)` is set (the default).
> This prevents user enumeration attacks — an attacker cannot tell whether the email
> exists or the password was wrong. Both return the same "Bad credentials" message.
