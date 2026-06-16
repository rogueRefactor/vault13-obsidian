# Spring Security - Mental Model & Internals

## What Problem Does Spring Security Solve?

Spring Security handles:

1. **Authentication** — Who is making the request?
    
2. **Authorization** — Is the user allowed to perform this action?
    

The most important thing to remember:

> HTTP is stateless. The server does not remember who you are between requests.

Every request must prove its identity again.

---

# Where Spring Security Runs

Spring Security operates at the **Servlet Filter Layer**, before the request reaches Spring MVC controllers.

```text
HTTP Request
    ↓
Tomcat / Servlet Container
    ↓
Spring Security Filter Chain
    ↓
DispatcherServlet
    ↓
Controller
    ↓
Service
    ↓
Repository
```

This means:

```text
Security happens BEFORE controllers.
```

Controllers only receive requests that have already been authenticated and authorized.

---

# High-Level Request Flow

Request:

```http
GET /orders
Authorization: Bearer <jwt-token>
```

Flow:

```text
Request arrives
      ↓
Security Filter Chain
      ↓
Extract JWT
      ↓
Validate JWT
      ↓
Build Authentication object
      ↓
Store Authentication in SecurityContext
      ↓
Check Authorization Rules
      ↓
Controller executes
      ↓
Response returned
      ↓
SecurityContext cleared
```

---

# Authentication vs Authorization

## Authentication

Answers:

```text
Who are you?
```

Example:

```text
User ID = 123
Email = arpan@example.com
Role = USER
```

Authentication verifies:

- JWT
    
- Session
    
- Username/Password
    
- OAuth Login
    

Result:

```java
Authentication
```

object is created.

---

## Authorization

Answers:

```text
What are you allowed to do?
```

Examples:

```text
ROLE_ADMIN -> /admin/**
ROLE_USER  -> /orders/**
```

Authentication happens first.

Authorization happens second.

---

# Core Spring Security Objects

## Authentication

Represents the currently authenticated user.

```java
Authentication
```

Contains:

```text
principal      -> user identity
credentials    -> password/token
authorities    -> roles/permissions
authenticated  -> true/false
```

Example:

```text
Authentication
    |
    +--> User ID = 123
    +--> Email = arpan@example.com
    +--> ROLE_USER
```

---

## SecurityContext

Container holding Authentication.

```java
SecurityContext
```

```text
SecurityContext
    |
    v
Authentication
```

---

## SecurityContextHolder

Global access point used throughout Spring.

```java
SecurityContextHolder
```

```text
SecurityContextHolder
        |
        v
SecurityContext
        |
        v
Authentication
```

Access:

```java
Authentication auth =
    SecurityContextHolder
        .getContext()
        .getAuthentication();
```

---

# How JWT Authentication Works

Request:

```http
Authorization: Bearer eyJhbGciOi...
```

Custom JWT Filter:

```java
String token = extractJwt(request);

UserDetails user =
    jwtService.validate(token);
```

After successful validation:

```java
Authentication auth =
    new UsernamePasswordAuthenticationToken(
        user,
        null,
        user.getAuthorities()
    );

SecurityContextHolder
    .getContext()
    .setAuthentication(auth);
```

Now Spring knows:

```text
User ID = 123
Email = arpan@example.com
Role = USER
```

for the remainder of the request.

---

# Why Store Authentication?

Without Spring Security:

```java
@GetMapping("/orders")
public List<Order> getOrders(
        HttpServletRequest req) {

    String token =
        req.getHeader("Authorization");

    User user =
        parseJwt(token);

    return service.getOrders(user.getId());
}
```

Every controller would need JWT parsing.

Bad design.

Instead:

```text
JWT parsed once in filter
      ↓
Authentication stored
      ↓
Controllers access current user
```

---

# Controller Access to Current User

## Method Parameter Injection

Spring automatically injects Authentication.

```java
@GetMapping("/orders")
public List<Order> getOrders(
        Authentication auth) {

    return service.getOrders(
        auth.getName()
    );
}
```

---

## Principal Injection

```java
@GetMapping("/me")
public String me(
        Principal principal) {

    return principal.getName();
}
```

---

## SecurityContextHolder

Available anywhere.

```java
Authentication auth =
    SecurityContextHolder
        .getContext()
        .getAuthentication();
```

Common in service layer.

---

# Where Is SecurityContextHolder Stored?

Internally:

```java
ThreadLocal<SecurityContext>
```

Conceptually:

```java
Map<Thread, SecurityContext>
```

Think:

```text
Thread-1 -> User 123
Thread-2 -> User 456
Thread-3 -> User 789
```

Each request gets attached to the thread processing it.

---

# Request Lifecycle

Request:

```http
GET /orders
Authorization: Bearer token-for-user-123
```

Server assigns:

```text
Thread-17
```

Filter authenticates:

```text
User 123
```

Stores:

```text
Thread-17
    ↓
SecurityContext
    ↓
Authentication
    ↓
User 123
```

Controller:

```java
Authentication auth =
    SecurityContextHolder
        .getContext()
        .getAuthentication();
```

Spring checks:

```text
Current Thread = Thread-17
```

Returns:

```text
User 123
```

---

# What Happens After Response?

Response:

```http
200 OK
```

Spring clears:

```java
SecurityContextHolder.clearContext();
```

Now:

```text
Thread-17
    No User
```

Thread returns to pool.

---

# Why Clear Context?

Suppose:

```text
Thread-17
```

handles:

```text
Arpan's request
```

then later:

```text
Bob's request
```

Without clearing:

```text
Thread-17
    User = Arpan
```

Bob could inherit Arpan's identity.

Massive security issue.

Therefore every request:

```text
Authenticate
      ↓
Store Authentication
      ↓
Process Request
      ↓
Clear Authentication
```

---

# JWT vs Session Authentication

## JWT (Stateless)

Server stores nothing permanently.

Every request:

```http
Authorization: Bearer <jwt>
```

Process:

```text
Validate JWT
      ↓
Create Authentication
      ↓
Store in SecurityContext
      ↓
Handle Request
      ↓
Clear Context
```

Server memory:

```text
No user session stored.
```

---

## Session Authentication (Stateful)

After login:

```text
HttpSession
```

contains:

```text
SPRING_SECURITY_CONTEXT
        ↓
Authentication
```

Future requests:

```http
Cookie: JSESSIONID=abc123
```

Spring loads Authentication from session.

In this model:

```text
Server remembers user.
```

---

# Configuring URL-Level Authorization

```java
@Bean
SecurityFilterChain securityFilterChain(
        HttpSecurity http)
        throws Exception {

    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/public/**")
                .permitAll()

            .requestMatchers("/admin/**")
                .hasRole("ADMIN")

            .requestMatchers("/orders/**")
                .hasAnyRole(
                    "USER",
                    "ADMIN"
                )

            .anyRequest()
                .authenticated()
        )
        .build();
}
```

Meaning:

```text
/public/** -> anyone
/admin/**  -> ROLE_ADMIN
/orders/** -> ROLE_USER or ROLE_ADMIN
others     -> authenticated users
```


[[How Springboot integerates the spring security configuration]]


---

# Configuring Method-Level Authorization

Enable:

```java
@EnableMethodSecurity
```

Example:

```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser() {
}
```

Example:

```java
@PreAuthorize(
    "hasAuthority('ORDER_READ')"
)
public List<Order> getOrders() {
}
```

Role:

```text
ROLE_ADMIN
```

Permission:

```text
ORDER_READ
```

---

# How Spring Verifies JWT Signatures

Spring Security does not know your secret key automatically.

You provide it.

```properties
jwt.secret=my-secret-key
```

Inject:

```java
@Value("${jwt.secret}")
private String jwtSecret;
```

Verification:

```java
Claims claims =
    Jwts.parserBuilder()
        .setSigningKey(
            jwtSecret.getBytes()
        )
        .build()
        .parseClaimsJws(token)
        .getBody();
```

Flow:

```text
JWT arrives
      ↓
Read secret key
      ↓
Verify signature
      ↓
Extract claims
      ↓
Build Authentication
      ↓
Store in SecurityContext
```

---

# Complete Mental Model

```text
HTTP Request
      ↓
Security Filter Chain
      ↓
Authenticate User
      ↓
Build Authentication
      ↓
Store in SecurityContextHolder
      ↓
Authorize Request
      ↓
Controller Executes
      ↓
Response Returned
      ↓
SecurityContext Cleared
```

For JWT:

```text
JWT proves identity
      ↓
Identity attached to request thread
      ↓
Request processed
      ↓
Identity discarded
```

Spring Security's primary job is to transform:

```http
Authorization: Bearer <jwt>
```

into:

```java
Authentication
```

and make that authenticated user available throughout the request lifecycle in a secure and consistent manner.