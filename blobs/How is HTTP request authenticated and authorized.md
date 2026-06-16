
First client requests the server to login, using username and password, in an HTTP request

```http
POST /login
Content-Type: application/json

{
  "email": "arpan@example.com",
  "password": "1234"
}
```

The server checks the client's credentials by verifying in database.

> [!note] 
> The database doesnt actually stores the client's password but hashed password for every userId/Email, and it verifies against that. It is more secure.


After verification, the server generates a jwt token to the client back.

JWT Token Anatomy -> [[JWT Anatomy]]

[[jwt-Tokens.excalidraw]]

After generating the token, the server can send two types of response to the client:

### JWT in response body

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjMiLCJyb2xlIjoiVVNFUiJ9.abc123signature",
  "tokenType": "Bearer",
  "expiresIn": 3600,
  "user": {
    "id": "123",
    "email": "arpan@example.com",
    "role": "USER"
  }
}
```

Client stores the token, usually in local storage or memory.

```javascript
localStorage.setItem("accessToken", response.accessToken);
```

Then for all future requests, client manually adds the authorization token in the header for each request.

Example:

```javascript
fetch("/api/orders", {
  headers: {
    Authorization: `Bearer ${localStorage.getItem("accessToken")}`
  }
});
```


```http
GET /api/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```



### JWT in HTTP only cookie

Server response:
```http
HTTP/1.1 200 OK
Content-Type: application/json
Set-Cookie: access_token=eyJhbGciOiJIUzI1NiIs...; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600

{
  "message": "Login successful",
  "user": {
    "id": "123",
    "email": "arpan@example.com",
    "role": "USER"
  }
}
```

Here, the browser stores the cookie automatically.

Then on the future requests to the same domain, the browser automatically sends:

```http
GET /api/orders HTTP/1.1
Host: api.example.com
Cookie: access_token=eyJhbGciOiJIUzI1NiIs...
```

But for cross origin request, the client still may need to include the code to add credentials.

```javascript
fetch("https://api.example.com/api/orders", {
  credentials: "include"
});
```


>[!Important] 
>Most backend API uses JWT in Json response body
>Most browser bases session style apps prefer jwt in cookie.


[[Cookie vs LocalStorage]]
[[JWT Refresh Tokens]]


Now, client can send the request back with the token added in the header of HTTP request.

The server can take the header, parse it, verify it against the secret key, and if it is authenticated, the user is verified and the system can add UserLevelAuthorization and authentication to the request.


Overall Lifecycle:

```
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

[[AI OVERVIEW HTTP REQUEST AUTHENTICATION]]

[[How is oAuth different from jwt]]

[[What is the difference between sessions and stateless authentication. How does spring security handles it?]]


How SpringBoot handles it -> [[SpringSecurity Overview]]


