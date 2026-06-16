If there are multiple path variables, Spring matches them by **name**.

Example URL:

```http
GET /users/42/orders/100
```

Controller:

```java
@GetMapping("/users/{userId}/orders/{orderId}")
public String getOrder(
        @PathVariable Long userId,
        @PathVariable Long orderId
) {
    return userId + " " + orderId;
}
```

Spring resolves:

```text
userId  -> 42
orderId -> 100
```

and effectively calls:

```java
getOrder(42L, 100L);
```

---

## Explicit naming

You can also specify names explicitly:

```java
@GetMapping("/users/{userId}/orders/{orderId}")
public String getOrder(
        @PathVariable("userId") Long uid,
        @PathVariable("orderId") Long oid
) {
    return uid + " " + oid;
}
```

Here:

```text
userId -> uid
orderId -> oid
```

The parameter names no longer need to match the path variable names.

---

## Access all path variables as a Map

```java
@GetMapping("/users/{userId}/orders/{orderId}")
public String getOrder(
        @PathVariable Map<String, String> vars
) {
    return vars.toString();
}
```

Result:

```java
{
    "userId" : "42",
    "orderId" : "100"
}
```

---

## Mixed example

Request:

```http
GET /companies/10/users/42/orders/100
```

Controller:

```java
@GetMapping(
    "/companies/{companyId}/users/{userId}/orders/{orderId}"
)
public String getOrder(
        @PathVariable Long companyId,
        @PathVariable Long userId,
        @PathVariable Long orderId
) {
    return "";
}
```

Spring resolves:

```text
companyId -> 10
userId    -> 42
orderId   -> 100
```

---

## Important mental model

Spring does **not** match path variables by position.

It matches by variable name.

Route:

```java
"/users/{userId}/orders/{orderId}"
```

Controller:

```java
@PathVariable Long orderId
@PathVariable Long userId
```

Even if the parameter order is reversed:

```java
@GetMapping("/users/{userId}/orders/{orderId}")
public String getOrder(
        @PathVariable Long orderId,
        @PathVariable Long userId
)
```

Spring still injects:

```text
orderId -> 100
userId  -> 42
```

because the names match the placeholders in the URL template.