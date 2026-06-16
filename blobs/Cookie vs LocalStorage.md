# Cookies vs Local Storage

## Core Difference

|Cookie|localStorage|
|---|---|
|Browser ↔ Server storage|Browser-only storage|
|Automatically sent with HTTP requests|Never sent automatically|
|Designed for sessions/authentication|Designed for client-side persistence|
|Small (~4 KB)|Large (~5–10 MB)|
|Can expire automatically|Persists until removed|

---

## Mental Model

The browser stores a small piece of data and automatically attaches it to every request.

```http
Cookie: sessionId=abc123
```

The server receives the cookie and identifies the user.

**Key Idea**

> Cookies are automatically transported between browser and server.

---

### localStorage

The browser stores key-value data locally.

```js
localStorage.setItem("theme", "dark");
```

```js
localStorage.getItem("theme");
```

The server cannot see this data unless JavaScript explicitly sends it.

**Key Idea**

> localStorage is a client-side key-value store.

---

## Authentication Flow

### Cookie-Based Authentication

Login Response:

```http
Set-Cookie:
sessionId=abc123
```

Future Request:

```http
GET /profile

Cookie: sessionId=abc123
```

Browser automatically attaches the cookie.

---

### JWT in localStorage

Login Response:

```json
{
  "token": "eyJ..."
}
```

Frontend stores:

```js
localStorage.setItem("token", token);
```

Future Request:

```js
fetch("/api/profile", {
    headers: {
        Authorization: `Bearer ${token}`
    }
});
```

The frontend must manually read and send the token.

---

### JWT in Cookie

Login Response:

```http
Set-Cookie:
jwt=eyJ...; HttpOnly; Secure
```

Future Request:

```http
GET /profile

Cookie: jwt=eyJ...
```

Browser automatically sends the JWT.

No manual work required by frontend code.

---

## Security

### localStorage

JavaScript can access it:

```js
localStorage.getItem("token");
```

If malicious JavaScript executes (XSS), it can potentially steal the token.

---

### HttpOnly Cookie

JavaScript cannot access it:

```js
document.cookie
```

will not expose the cookie value.

This makes token theft via XSS significantly harder.

---

## When to Use What

### Use Cookies For

- Authentication
    
- Session IDs
    
- Refresh Tokens
    
- JWTs (commonly with `HttpOnly`)
    

### Use localStorage For

- Theme preferences
    
- Language settings
    
- UI state
    
- Client-side caches
    
- Non-sensitive persistent data
    

---

## Quick Rule

> **Cookie = Automatically sent to the server.**

> **localStorage = Stays in the browser unless JavaScript explicitly sends it.**