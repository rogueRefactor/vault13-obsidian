Think of JWT authentication as:

> Server creates a signed identity card.  
> Client sends that card in every HTTP request.  
> Server verifies the signature before trusting it.

## 1. Login request

Client sends credentials:

```http
POST /login
Content-Type: application/json

{
  "email": "arpan@example.com",
  "password": "1234"
}
```

At this point, there is no JWT yet.

The server checks the database:

```text
users table
----------
id
email
password_hash
role
```

The password is compared against the stored `password_hash`.

---

## 2. Server generates JWT

If credentials are valid, server creates a JWT.

A JWT has 3 parts:

```text
header.payload.signature
```

Example:

```text
xxxxx.yyyyy.zzzzz
```

### Header

Says token type and signing algorithm:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

### Payload

Contains identity-related data:

```json
{
  "sub": "123",
  "email": "arpan@example.com",
  "role": "USER",
  "iat": 1710000000,
  "exp": 1710003600
}
```

Important fields:

|Field|Meaning|
|---|---|
|`sub`|subject, usually user id|
|`role`|user role|
|`iat`|issued at|
|`exp`|expiry time|

### Signature

The server signs:

```text
base64Url(header) + "." + base64Url(payload)
```

using a secret key:

```text
server_secret_key
```

So final token becomes:

```text
base64(header).base64(payload).signature
```

The secret key is **not sent to the client**.

---

## 3. What is saved?

With simple JWT auth:

### Saved in database

```text
User data:
- id
- email
- password_hash
- role
```

### Saved in server config/env

```text
JWT_SECRET_KEY
```

Example:

```env
JWT_SECRET=super-secret-key
```

### Saved on client

```text
JWT access token
```

Usually in:

```text
localStorage
sessionStorage
memory
cookie
```

The server usually does **not** save the access token.

That is why JWT is called mostly stateless authentication.

---

## 4. Where is JWT located in HTTP request?

Usually in the `Authorization` header:

```http
GET /orders
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMifQ.signature
```

This is the main place authentication data exists in the request.

Sometimes JWT is sent in a cookie:

```http
Cookie: access_token=eyJhbGciOiJIUzI1NiJ9...
```

But for REST APIs, this is common:

```http
Authorization: Bearer <jwt>
```

---

## 5. In which layer is request authenticated?

Usually before the request reaches the controller.

Typical backend flow:

```text
HTTP Request
   |
   v
Web Server / Servlet Container
   |
   v
Security Filter / Middleware
   |
   v
Controller
   |
   v
Service
   |
   v
Repository / Database
```

Authentication happens in:

```text
Security Filter / Middleware
```

In Spring Boot, this is usually a filter in the Spring Security filter chain.

---

## 6. How does the filter authenticate the request?

Suppose request is:

```http
GET /orders
Authorization: Bearer <jwt>
```

The filter does this:

```text
1. Read Authorization header
2. Check if it starts with "Bearer "
3. Extract JWT token
4. Split token into header.payload.signature
5. Recalculate signature using server secret key
6. Compare recalculated signature with token signature
7. Check expiry time
8. Extract userId / email / roles
9. Mark request as authenticated
10. Continue to controller
```

Important point:

The server does **not** trust the payload directly.

It trusts the payload only after verifying the signature.

---

## 7. Why signature matters

A JWT payload can be decoded by anyone.

For example, this:

```json
{
  "sub": "123",
  "role": "USER"
}
```

is not encrypted. It is only Base64Url encoded.

So a hacker could change it to:

```json
{
  "sub": "123",
  "role": "ADMIN"
}
```

But then the signature will no longer match.

The server recalculates the signature using its secret key. Since the hacker does not know the secret key, they cannot create a valid signature.

So authentication depends on this check:

```text
Does this token have a valid signature created by my server?
```

---

## 8. After authentication, where is user stored?

Inside the current request context.

In Spring Boot:

```text
SecurityContext
```

Example:

```text
SecurityContextHolder
    -> Authentication
        -> Principal/UserDetails
        -> Authorities/Roles
```

So inside controller/service, Spring can know:

```java
@GetMapping("/me")
public User getMe(Authentication authentication) {
    return userService.findByEmail(authentication.getName());
}
```

The authenticated user is not globally stored for all requests.

It is attached to the current request/thread context.

---

## 9. JWT authentication lifecycle

```text
LOGIN REQUEST
Client sends email + password
        |
        v
Server checks users table
        |
        v
Server generates signed JWT
        |
        v
Client stores JWT


NORMAL API REQUEST
Client sends JWT in Authorization header
        |
        v
Security filter reads token
        |
        v
Server verifies signature + expiry
        |
        v
Server extracts user identity
        |
        v
Request becomes authenticated
        |
        v
Controller runs
```

---

## 10. Minimal Java-style pseudocode

```java
String authHeader = request.getHeader("Authorization");

if (authHeader == null || !authHeader.startsWith("Bearer ")) {
    rejectWith401();
}

String token = authHeader.substring(7);

boolean valid = jwtService.verifySignature(token);

if (!valid) {
    rejectWith401();
}

if (jwtService.isExpired(token)) {
    rejectWith401();
}

String userId = jwtService.extractSubject(token);
String role = jwtService.extractRole(token);

Authentication auth =
    new Authentication(userId, role);

SecurityContextHolder
    .getContext()
    .setAuthentication(auth);

filterChain.doFilter(request, response);
```

Then later:

```java
@GetMapping("/orders")
public List<Order> getOrders(Authentication auth) {
    String userId = auth.getName();
    return orderService.getOrdersForUser(userId);
}
```

---

Core idea:

```text
JWT is generated after login.
JWT is saved by the client.
JWT is sent in the Authorization header.
JWT is verified in a security filter/middleware before the controller.
JWT payload tells who the user is.
JWT signature proves that the payload was issued by the server and was not modified.
```