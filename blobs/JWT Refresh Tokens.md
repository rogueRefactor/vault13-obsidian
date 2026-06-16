# JWT Refresh Token

## Purpose

Refresh tokens solve this problem:

> Access tokens should expire quickly for security, but users shouldn't have to log in repeatedly.

---

## Two-Token Model

|Token|Lifetime|Purpose|
|---|---|---|
|Access Token|5–30 mins|Authenticate API requests|
|Refresh Token|Days/Weeks/Months|Obtain new access tokens|

---

## High-Level Flow

```text
Login
  |
  ├─ Access Token (15 min)
  └─ Refresh Token (30 days)

API Request
  |
  └─ Access Token Used

Access Token Expires
  |
  └─ /auth/refresh

Refresh Token Verified
  |
  └─ New Access Token Issued

Continue Working
```

---

## Authentication Flow

### 1. Login

Client sends:

```text
email + password
```

Server generates:

```text
Access Token
Refresh Token
```

Response:

```json
{
  "accessToken": "...",
  "refreshToken": "..."
}
```

---

### 2. Normal API Requests

```http
GET /orders
Authorization: Bearer <access_token>
```

Server validates the access token and processes the request.

---

### 3. Access Token Expires

```http
GET /orders
Authorization: Bearer <expired_access_token>
```

Response:

```http
401 Unauthorized
```

Client then calls:

```http
POST /auth/refresh
```

with the refresh token.

---

### 4. Refresh Endpoint

Server validates the refresh token.

If valid:

```text
Generate new Access Token
```

Response:

```json
{
  "accessToken": "new_access_token"
}
```

Client stores it and retries the original request.

---

## Storage

### Client Side

**Access Token**

```text
Memory
localStorage
sessionStorage
```

**Refresh Token**

Typically stored in an:

```text
HttpOnly Cookie
```

Example:

```http
Set-Cookie:
refreshToken=abc123;
HttpOnly;
Secure;
SameSite=Strict
```

Benefits:

- JavaScript cannot read it
    
- Reduces XSS-based token theft
    

---

## Server Storage

### Access Token

Usually stateless.

```text
No database lookup required
```

Server only verifies the JWT signature using secret key.

---

### Refresh Token

Usually stored in a database.

Example:

```text
refresh_tokens
----------------------
id
user_id
token_hash
expires_at
revoked
```

Reason:

```text
Refresh tokens must be revocable.
```

Example:

```text
User logs out
      ↓
Refresh token marked revoked
      ↓
Future refresh requests fail
```

---

## Why Not Use Long-Lived Access Tokens?

Bad:

```text
Access Token = 1 year
```

If stolen:

```text
Attacker gets 1 year access
```

Better:

```text
Access Token = 15 min
Refresh Token = 30 days
```

If access token is stolen:

```text
Maximum damage ≈ 15 minutes
```

---

## Refresh Token Rotation

Instead of reusing the same refresh token forever:

```text
Refresh A
```

When used:

```text
Refresh A → Invalid
Refresh B → Issued
```

Flow:

```text
Login
  |
  ├─ Access A
  └─ Refresh A

Refresh
  |
  ├─ Access B
  └─ Refresh B

Refresh
  |
  ├─ Access C
  └─ Refresh C
```

---

## Why Rotation Matters

Suppose an attacker steals:

```text
Refresh Token A
```

User refreshes first:

```text
A → Invalid
B → Valid
```

Attacker later uses A:

```text
Refresh A
```

Server detects:

```text
Previously used refresh token
```

Possible token theft.

Server can:

```text
Terminate session
Force re-login
```

---

## Mental Model

```text
Access Token
= Proves identity to APIs

Refresh Token
= Proves permission to obtain new access tokens
```

```text
Access Token → Used on every API request

Refresh Token → Used only on /auth/refresh
```

---

## Key Takeaways

- Access tokens are short-lived and used for API authentication.
    
- Refresh tokens are long-lived and used to obtain new access tokens.
    
- Access tokens are usually stateless JWTs.
    
- Refresh tokens are usually stored and managed by the server.
    
- Refresh token rotation improves security by detecting token theft.
    
- Most production systems authenticate requests with access tokens and use refresh tokens only for token renewal.