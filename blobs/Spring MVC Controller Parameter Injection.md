# Spring MVC Controller Parameter Injection

One of the most useful Spring MVC features is its ability to automatically resolve controller method parameters from the current HTTP request and application context.

Instead of manually parsing URLs, query parameters, headers, cookies, request bodies, and security information, Spring automatically extracts and injects them into controller method parameters.

---

# Example Request

Consider the following HTTP request:

```http
POST /users/42/orders?status=PAID&page=2
Authorization: Bearer <jwt>
Content-Type: application/json
X-Request-Id: abc-123
Cookie: JSESSIONID=xyz

{
  "productId": 10,
  "quantity": 3
}
```

Controller:

```java
@PostMapping("/users/{userId}/orders")
public String createOrder(
        @PathVariable Long userId,
        @RequestParam String status,
        @RequestParam int page,
        @RequestHeader("X-Request-Id") String requestId,
        @RequestHeader("Authorization") String authorization,
        @CookieValue("JSESSIONID") String sessionId,
        @RequestBody CreateOrderRequest body,
        Authentication authentication,
        Principal principal,
        HttpServletRequest request
) {
    return "ok";
}
```

When Spring receives the request, it automatically resolves each parameter from the appropriate source and then invokes the controller method.

---

# Path Variables

Path variables are extracted from the URL path.

Controller:

```java
@PathVariable Long userId
```

URL:

```http
/users/42/orders
       ^^
```

Value injected:

```text
42
```

Useful for:

```text
User IDs
Order IDs
Product IDs
Resource identifiers
```

Example:

```java
@GetMapping("/users/{id}")
public User getUser(@PathVariable Long id) {
    ...
}
```

[[What if multiple path variables?]]

---

# Query Parameters

Query parameters are extracted from the query string.

Controller:

```java
@RequestParam String status
@RequestParam int page
```

Request:

```http
?status=PAID&page=2
```

Values:

```text
status = PAID
page = 2
```

Example:

```java
@GetMapping("/orders")
public List<Order> getOrders(
        @RequestParam String status,
        @RequestParam int page
) {
    ...
}
```

Common use cases:

```text
Pagination
Sorting
Searching
Filtering
```

---

# Request Headers

Headers can be injected directly.

Controller:

```java
@RequestHeader("X-Request-Id")
String requestId
```

Header:

```http
X-Request-Id: abc-123
```

Value:

```text
abc-123
```

Authorization header:

```java
@RequestHeader("Authorization")
String authorization
```

Header:

```http
Authorization: Bearer <jwt>
```

Value:

```text
Bearer <jwt>
```

Inject all headers:

```java
@RequestHeader Map<String, String> headers
```

---

# Cookies

Cookies can be extracted directly.

Controller:

```java
@CookieValue("JSESSIONID")
String sessionId
```

Request:

```http
Cookie: JSESSIONID=xyz
```

Value:

```text
xyz
```

Example:

```java
@CookieValue("refreshToken")
String refreshToken
```

Useful for:

```text
Session IDs
Refresh Tokens
User Preferences
```

---

# Request Body

Spring can deserialize JSON into Java objects automatically.

Request:

```json
{
  "productId": 10,
  "quantity": 3
}
```

Controller:

```java
@RequestBody CreateOrderRequest body
```

DTO:

```java
public class CreateOrderRequest {
    private Long productId;
    private int quantity;
}
```

Result:

```java
body.getProductId(); // 10
body.getQuantity();  // 3
```

Spring uses Jackson internally to convert JSON into Java objects.

---

# Authentication Object

Spring Security can inject the currently authenticated user.

Controller:

```java
Authentication authentication
```

Source:

```text
SecurityContextHolder
        ↓
SecurityContext
        ↓
Authentication
```

Access:

```java
authentication.getName();
authentication.getAuthorities();
authentication.getPrincipal();
```

Example:

```java
@GetMapping("/orders")
public List<Order> getOrders(
        Authentication authentication
) {
    String username = authentication.getName();

    return service.getOrders(username);
}
```

No JWT parsing is required because the Security Filter Chain already authenticated the request.

---

# Principal Object

A simplified representation of the authenticated user.

Controller:

```java
Principal principal
```

Usage:

```java
principal.getName();
```

Typically:

```java
principal.getName()
```

and

```java
authentication.getName()
```

return the same value.

Useful when only the username or user identifier is required.

---

# Raw HttpServletRequest

Spring can inject the original servlet request.

Controller:

```java
HttpServletRequest request
```

Provides full access to the HTTP request:

```java
request.getHeader("Authorization");
request.getParameter("status");
request.getRequestURI();
request.getMethod();
request.getCookies();
request.getSession();
```

Think of this as the low-level request object.

Everything is accessible through it.

---

# HttpServletResponse

Spring can also inject the response object.

```java
public String method(
        HttpServletResponse response
) {
    ...
}
```

Example:

```java
response.setHeader(
    "X-Custom",
    "value"
);
```

Useful when manually controlling headers, cookies, or redirects.

---

# HttpSession

Current session can be injected directly.

```java
public String method(
        HttpSession session
) {
    ...
}
```

Example:

```java
session.setAttribute(
    "theme",
    "dark"
);
```

Useful for:

```text
Session-based authentication
Temporary user data
Shopping carts
```

---

# @AuthenticationPrincipal

Injects the actual authenticated user object.

Example:

```java
@GetMapping("/me")
public UserDetails me(
        @AuthenticationPrincipal
        UserDetails user
) {
    return user;
}
```

Instead of working through:

```java
Authentication
```

you get the principal directly.

---

# Validation Support

Spring can inject validation results.

```java
@PostMapping("/users")
public void createUser(
        @Valid
        @RequestBody CreateUserRequest request,

        BindingResult result
) {
}
```

Check validation errors:

```java
if (result.hasErrors()) {
    ...
}
```

---

# Are Only Mentioned Parameters Accessible?

Directly inside the method:

Yes.

Example:

```java
public String method(
    @RequestParam String q,
    Authentication auth
)
```

Only:

```text
q
auth
```

exist as local variables.

However, the full request still exists.

You can access additional information through injected infrastructure objects.

Example:

```java
public String method(
        HttpServletRequest request
) {
    String token =
        request.getHeader("Authorization");

    String q =
        request.getParameter("q");
}
```

Similarly:

```java
Authentication auth =
    SecurityContextHolder
        .getContext()
        .getAuthentication();
```

can be called from anywhere within the request scope.

---

# What Is Actually Happening Internally?

Suppose Spring sees:

```java
public String handler(
    @PathVariable Long id,
    @RequestBody OrderRequest body,
    Authentication auth
)
```

Internally Spring performs something conceptually similar to:

```text
id
  -> extract from URL path

body
  -> parse JSON body

auth
  -> read SecurityContext

call handler(id, body, auth)
```

Each parameter type has a corresponding argument resolver inside Spring MVC.

---

# Mental Model

Do not think of controller parameters as traditional dependency injection.

Think:

```text
Spring receives HTTP request
        ↓
Spring examines controller signature
        ↓
Each parameter is resolved
        ↓
@PathVariable  -> URL
@RequestParam -> Query String
@RequestBody  -> JSON Body
@RequestHeader -> Headers
@CookieValue -> Cookies
Authentication -> SecurityContext
HttpServletRequest -> Raw Request
HttpSession -> Session
        ↓
Method invoked
```

Controller parameters are primarily an **argument-resolution mechanism built on top of the current request context**, allowing controllers to declare exactly what pieces of request information they need without manually extracting them.