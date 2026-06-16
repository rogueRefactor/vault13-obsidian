

```java
package com.example.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {

        return http
            .csrf(csrf -> csrf.disable())

            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .requestMatchers("/orders/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )

            .build();
    }
}
```

## How Spring Boot automatically includes this

Because of this annotation:

```java
@Configuration
```

Spring Boot scans the class during startup.

Because of this method:

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http)
```

Spring registers your `SecurityFilterChain` as a Spring bean.

Then Spring Security automatically plugs that chain into the servlet filter system.

Conceptually:

```text
Spring Boot starts
    ↓
Scans @Configuration classes
    ↓
Finds SecurityConfig
    ↓
Finds @Bean SecurityFilterChain
    ↓
Registers it with Spring Security
    ↓
Spring Security creates FilterChainProxy
    ↓
FilterChainProxy is registered as servlet filter
    ↓
Every HTTP request passes through it
```

Runtime flow:

```text
HTTP Request
    ↓
Tomcat
    ↓
Spring Security FilterChainProxy
    ↓
Your SecurityFilterChain rules
    ↓
DispatcherServlet
    ↓
Controller
```

So this code:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

becomes middleware-like behavior before the controller runs.

## Example controller

```java
package com.example.controller;

import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    @GetMapping
    public String getOrders(Authentication authentication) {
        return "Orders for user: " + authentication.getName();
    }

    @PreAuthorize("hasRole('ADMIN')")
    @DeleteMapping("/{id}")
    public String deleteOrder(@PathVariable Long id) {
        return "Deleted order: " + id;
    }
}
```

## URL-level vs method-level control

URL-level:

```java
.requestMatchers("/admin/**").hasRole("ADMIN")
```

Checked before controller is selected.

Method-level:

```java
@PreAuthorize("hasRole('ADMIN')")
```

Checked when that specific method is called.

For this to work:

```java
@EnableMethodSecurity
```

must be present.

## Important role detail

This:

```java
.hasRole("ADMIN")
```

checks for:

```text
ROLE_ADMIN
```

So the authenticated user must have authority:

```java
new SimpleGrantedAuthority("ROLE_ADMIN")
```

If using permissions directly:

```java
.hasAuthority("ORDER_READ")
```

then the authority must be exactly:

```java
new SimpleGrantedAuthority("ORDER_READ")
```