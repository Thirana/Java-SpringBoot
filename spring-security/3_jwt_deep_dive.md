# 32 · Spring Security — JWT Deep Dive

> JWT (JSON Web Token) is the token format used in stateless REST APIs. Before writing
> any implementation code, you need to understand the structure, what gets signed vs
> encrypted, and the trade-offs involved.

---

## What JWT Is

JWT is a compact, URL-safe format for transmitting claims between parties. A claim is
a piece of information (user ID, roles, expiry) encoded into the token itself.

The key property: **a JWT is self-contained**. The server does not need a database
lookup to validate it — it only needs the signing key.

```
Without JWT (session-based):
  Client sends → session ID cookie
  Server looks up → session store (database/Redis) → finds the user
  Server checks → user is logged in, here are their roles

With JWT:
  Client sends → Authorization: Bearer <token>
  Server reads → the token itself contains user ID, roles, expiry
  Server verifies → the signature is valid (signed with the server's secret key)
  No database lookup required for authentication
```

---

## JWT Structure — Three Parts

A JWT looks like this:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

Three Base64URL-encoded parts separated by dots:

```
<Header>.<Payload>.<Signature>
```

### Part 1 — Header

Describes the token type and the signing algorithm.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

Encoded → `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9`

### Part 2 — Payload

Contains the claims — the actual data.

```json
{
  "sub": "42",
  "email": "john@example.com",
  "role": "ROLE_USER",
  "iat": 1700000000,
  "exp": 1700086400
}
```

Encoded → `eyJzdWIiOiI0MiIsImVtYWlsIjoiam9obkBleGFtcGxlLmNvbSIsInJvbGUiOiJST0xFX1VTRVIiLCJpYXQiOjE3MDAwMDAwMDAsImV4cCI6MTcwMDA4NjQwMH0`

### Part 3 — Signature

Proof that the token has not been tampered with.

```
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

---

## Base64URL Encoding — Not Encryption

Base64URL encoding is **not encryption**. It is encoding — it only makes the binary
data URL-safe. Anyone who has the token can decode the header and payload and read
the claims.

```java
// Anyone can do this — no key required
String encoded = "eyJzdWIiOiI0MiJ9";
byte[] decoded = Base64.getUrlDecoder().decode(encoded);
System.out.println(new String(decoded)); // {"sub":"42"}
```

**JWT is signed, not encrypted.**

The signature proves the token was issued by someone who knows the secret key.
It does NOT hide the claims.

```
❌ Do NOT put in JWT:
   - passwords
   - credit card numbers
   - personal identification numbers (NIC, SSN)
   - anything that must remain confidential

✅ Safe to put in JWT:
   - user ID (sub)
   - email (not sensitive per se, but consider your threat model)
   - role / authority
   - expiry (exp)
   - token ID (jti)
```

If you need encrypted tokens, use JWE (JSON Web Encryption) — a different standard.
Most APIs use regular (signed-only) JWT.

---

## Standard Claims — The Registered Names

The JWT specification defines standard claim names. Use them — parsers understand them.

| Claim | Name | Type | Meaning |
|---|---|---|---|
| `sub` | Subject | String | Who the token is about (user ID) |
| `iat` | Issued At | Unix timestamp | When the token was created |
| `exp` | Expiration Time | Unix timestamp | When the token expires |
| `iss` | Issuer | String | Who created the token (your app) |
| `aud` | Audience | String/Array | Who the token is intended for |
| `jti` | JWT ID | String | Unique token ID (for blacklisting/revocation) |
| `nbf` | Not Before | Unix timestamp | Token is not valid before this time |

### Sub — Subject

`sub` is the primary identifier. Use the user's database ID (not email — IDs don't change).

```json
{
  "sub": "42"    // always a string per spec, even if your ID is a Long
}
```

### Exp — Expiration

Unix timestamp in seconds (not milliseconds). The token is invalid after this time.

```java
long now = System.currentTimeMillis() / 1000;  // seconds
long exp = now + 86400;  // 24 hours from now

// Or with Date:
Date expiry = new Date(System.currentTimeMillis() + 86_400_000L); // 24 hours in ms
```

### Jti — JWT ID

A unique identifier for this specific token. Required only if you need to invalidate
individual tokens (see note 36 — refresh tokens).

```java
String jti = UUID.randomUUID().toString(); // unique per token
```

---

## How Signing Works — HMAC-SHA256

HMAC (Hash-based Message Authentication Code) is a symmetric signing algorithm.
"Symmetric" means the same secret key is used to sign and verify.

```
Signing (server, on login):
  signature = HMAC-SHA256(header + "." + payload, secretKey)

Verification (server, on every request):
  expectedSignature = HMAC-SHA256(header + "." + payload, secretKey)
  if (expectedSignature == tokenSignature) → token is valid
  if (expectedSignature != tokenSignature) → token was tampered with → reject
```

The server never decodes anything secret. It re-computes what the signature should be
and compares. If a client modifies the payload (e.g., changes `role` from `ROLE_USER`
to `ROLE_ADMIN`), the signature will no longer match — the token is rejected.

---

## HS256 vs RS256 — Symmetric vs Asymmetric

### HS256 — HMAC with SHA-256 (Symmetric)

```
One secret key:
  Used to sign    (token generation)
  Used to verify  (token validation)

Both operations happen on your server — same secret key.
```

- Simpler — one key to manage
- Faster — HMAC is computationally cheap
- Risk: any service that needs to validate tokens must have the secret key

Use HS256 when: you have one service that both issues and validates tokens (typical REST API).

### RS256 — RSA Signature with SHA-256 (Asymmetric)

```
Two keys:
  Private key → used to sign tokens   (kept secret, on the auth server only)
  Public key  → used to verify tokens (shared with anyone who needs to validate)
```

- The auth server signs with the private key
- Other services (microservices, third parties) verify with the public key
- Compromise of the public key does not allow forging tokens

Use RS256 when: multiple separate services need to validate tokens, or you're running
an OAuth2/OIDC authorization server.

For a typical single Spring Boot API: **HS256 is correct and sufficient.**

---

## Stateless Authentication vs Session-Based

### Session-based (traditional)

```
Login:
  1. Client sends credentials
  2. Server validates → creates a session record in the database
  3. Server returns a session ID in a Set-Cookie header
  4. Browser stores the cookie automatically

Subsequent requests:
  5. Browser sends Cookie: JSESSIONID=abc123
  6. Server looks up the session in the database/Redis
  7. Server finds the user and their permissions
  8. Processes the request
```

Requires a session store. All server instances must share it (Redis, database).

### JWT stateless

```
Login:
  1. Client sends credentials
  2. Server validates → creates a signed JWT containing user ID and roles
  3. Server returns the JWT in the response body
  4. Client stores it (localStorage, or a cookie — see security note below)

Subsequent requests:
  5. Client sends Authorization: Bearer <jwt>
  6. Server validates the signature
  7. Server reads user ID and roles from the token body
  8. Processes the request — NO database lookup for authentication
```

No session store needed. Any server instance can validate any token.
Works naturally for multiple server instances and microservices.

---

## Token Expiry Strategy

Short-lived access tokens solve the main JWT weakness (tokens cannot be revoked).
Long-lived refresh tokens allow re-issuing access tokens without re-login.

```
Access token:
  exp: 15 minutes to 1 hour
  Used in: Authorization header on every request
  If stolen: attacker has access for at most 15-60 minutes

Refresh token:
  exp: 7 to 30 days
  Used in: /auth/refresh endpoint only
  Stored in: database (so it CAN be revoked)
  If stolen: server can invalidate it before expiry
```

Typical flow (covered in detail in note 36):

```
1. Login → server returns { accessToken, refreshToken }
2. Client uses accessToken for API calls
3. accessToken expires → client calls /auth/refresh with refreshToken
4. Server validates refreshToken, returns new { accessToken, refreshToken }
5. Logout → server deletes the refreshToken from the database
```

---

## What to Put in a JWT

Treat the JWT payload as a cache of information you need on every request.

```json
// Good — minimal, non-sensitive, frequently needed
{
  "sub": "42",
  "role": "ROLE_USER",
  "iat": 1700000000,
  "exp": 1700086400
}
```

```json
// Bad — too much information
{
  "sub": "42",
  "email": "john@example.com",
  "firstName": "John",
  "lastName": "Doe",
  "address": "123 Main St",
  "dateOfBirth": "1990-01-01",
  "role": "ROLE_USER",
  "permissions": ["read:customers", "write:customers", "read:reports", "..."],
  "iat": 1700000000,
  "exp": 1700086400
}
```

Problems with large JWTs:
- Every request sends the token in the header — large token = larger request
- Any change to the user's data requires re-issuing the token (it's a snapshot)
- More sensitive data exposed if the token is logged or intercepted

**Rule: put only what you need on every request. Load the rest from the database.**

---

## JWT Weaknesses and Mitigations

### 1. Tokens cannot be invalidated before expiry

Once issued, a JWT is valid until it expires. If a user logs out or is banned,
the token remains valid until expiry.

```
User logs out at 10:00 AM
Token expires at 10:30 AM
Attacker has stolen the token → can make API calls until 10:30 AM
```

**Mitigation:** Use short expiry (15 min). Combine with refresh token rotation (see note 36).
For immediate invalidation, maintain a token blacklist in Redis — but this reintroduces
state, negating some stateless benefits.

### 2. Token theft

If an attacker gets the access token (XSS attack, insecure storage), they can impersonate the user.

**Mitigation:**
- Store JWT in HttpOnly cookies (prevents JavaScript access, protects against XSS)
- Use HTTPS only — prevent interception
- Short expiry times limit the damage window
- Implement refresh token rotation — detect replay attacks

### 3. Insecure storage on the client

`localStorage` is vulnerable to XSS. An injected script can read it.

```
localStorage.setItem('token', jwt);  // accessible to any JavaScript — vulnerable to XSS
```

**Mitigation:** Store in HttpOnly, Secure, SameSite=Strict cookies instead.
The browser sends the cookie automatically; JavaScript cannot read it.
Note: if using cookies, CSRF protection becomes relevant again.

### 4. Weak signing key

A short or predictable secret key can be brute-forced.

**Mitigation:**
- Use a randomly generated secret of at least 256 bits (32 bytes) for HS256
- Store the secret in environment variables, not in source code
- Rotate the key if it is ever exposed

### 5. None algorithm attack

Some older JWT libraries accept `"alg": "none"` — no signature required.

**Mitigation:** Use a well-maintained library (JJWT 0.12.x). Always specify the algorithm
explicitly when parsing. Never accept tokens with `alg: none`.

---

## JWT in the HTTP Request

The standard location for a JWT is the `Authorization` header with the `Bearer` scheme:

```
GET /api/customers HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiJ9.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

The `Bearer` prefix is a convention (RFC 6750). Your `JwtAuthFilter` strips it before parsing:

```java
String authHeader = request.getHeader("Authorization");
if (authHeader != null && authHeader.startsWith("Bearer ")) {
    String jwt = authHeader.substring(7); // everything after "Bearer "
}
```

---

## Key Mental Model

```
JWT = header.payload.signature
        ↓        ↓         ↓
    algorithm  claims   proof of authenticity

Signed, NOT encrypted:
  Anyone with the token can read the payload
  Only the server can produce a valid signature

Stateless:
  Server validates by re-computing the signature
  No session lookup — the token IS the session

Short-lived access token + long-lived refresh token:
  Balances security (short access window) with usability (no re-login)
```

The implementation (JwtService, JwtAuthFilter, SecurityConfig) is covered in note 33.
