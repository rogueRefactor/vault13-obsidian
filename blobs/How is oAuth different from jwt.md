[[Example oAuth Request-response cycle]]
[[Example oAuth Service authentication]]

# OAuth 2.0, OpenID Connect and Tokens

## 1. The Basic Problem

An application may need to:

1. **Know who the user is**
    
    - Example: “Sign in with Google.”
        
2. **Access another service's protected data**
    
    - Example: “Allow this app to read my Google Drive files.”
        

These are related, but different problems.

|Requirement|Concept Used|
|---|---|
|Identify the user|OpenID Connect|
|Access user-owned data from another service|OAuth 2.0|
|Represent signed information in a token|JWT|

---

## 2. OAuth 2.0

### Definition

**OAuth 2.0 is an authorization framework that allows an application to access protected resources on behalf of a user, without receiving the user's password.**

### Simple Example

A note-taking application asks:

```text
Allow StudyVault to view files in your Google Drive?
```

If the user approves, Google gives StudyVault a token that permits limited Drive access.

```text
StudyVault can read permitted Drive files.
StudyVault never receives the user's Google password.
```

### What OAuth Solves

Without OAuth:

```text
User gives Google password to StudyVault
```

This is unsafe.

With OAuth:

```text
User gives permission through Google
Google gives StudyVault a limited token
StudyVault uses that token to access approved data
```

### Common Use Cases

|Use Case|Example|
|---|---|
|Read cloud files|Import files from Google Drive|
|Read calendar information|Show Google Calendar events|
|Connect social accounts|Read selected profile information|
|Allow third-party integrations|Let another tool access GitHub repositories|
|Service-to-service access|One backend securely calls another protected API|

---

## 3. Authentication vs Authorization

### Authentication

**Authentication answers:**

```text
Who is this user?
```

Example:

```text
Google confirms that this person owns arpan@gmail.com.
```

### Authorization

**Authorization answers:**

```text
What is this application allowed to do?
```

Example:

```text
StudyVault may read this user's Google Drive files.
```

### Difference

|Concept|Question|Example|
|---|---|---|
|Authentication|Who are you?|Sign in with Google|
|Authorization|What may this app access?|Allow access to Google Drive files|

OAuth primarily handles **authorization**.

For login using Google, OAuth is commonly used together with **OpenID Connect**.

---

## 4. OpenID Connect — Login with Google

### Definition

**OpenID Connect, or OIDC, is an authentication layer built on top of OAuth 2.0.**

It allows an application to verify the identity of a user through an identity provider such as Google.

### Simple Example

```text
User clicks "Sign in with Google"
        ↓
Google authenticates the user
        ↓
Google sends signed identity proof to StudyVault
        ↓
StudyVault creates or finds the user's account
```

### What OIDC Adds

OIDC introduces the **ID Token**.

```text
ID Token = signed proof of who the user is
```

Example information inside an ID Token:

```json
{
  "sub": "google-user-582930174",
  "email": "arpan@gmail.com",
  "aud": "studyvault-client-id",
  "iss": "https://accounts.google.com"
}
```

### Use Case

Use OpenID Connect when your application needs:

```text
Sign in with Google
Sign in with Microsoft
Sign in with GitHub
```

The application is asking the provider to verify identity, not necessarily to grant access to files or other user data.

---

## 5. JWT

### Definition

**JWT, or JSON Web Token, is a token format used to carry signed claims.**

JWT is not OAuth and is not a login framework.

A JWT looks like:

```text
header.payload.signature
```

Example payload:

```json
{
  "sub": "914",
  "role": "USER",
  "exp": 1780310000
}
```

### What JWT Solves

A signed JWT lets the receiver verify:

```text
This token was issued by a trusted server.
Its contents were not modified.
It has not expired.
```

### How JWT Relates to OAuth and OIDC

|Item|Meaning|
|---|---|
|OAuth 2.0|Authorization framework|
|OpenID Connect|Authentication layer built on OAuth|
|JWT|Token format|

Possible combinations:

```text
OIDC ID Token → usually a JWT
OAuth Access Token → may be JWT or may be an opaque string
Your application's session token → may also be a JWT
```

---

## 6. The Participants in OAuth

Assume:

```text
Application: StudyVault
Provider: Google
Protected Resource: Google Drive
```

|OAuth Role|Meaning|Example|
|---|---|---|
|**Resource Owner**|User who owns the data|The user who owns Google Drive files|
|**Client**|Application requesting access|StudyVault|
|**Authorization Server**|Server that gets consent and issues tokens|Google authorization server|
|**Resource Server**|API that stores and returns protected data|Google Drive API|

### Relationship

```text
User approves permission through Google.
Google issues a token to StudyVault.
StudyVault sends that token to Google Drive API.
Google Drive returns only permitted data.
```

---

## 7. Client ID and Client Secret

### Client ID

**Client ID identifies an application to the authorization provider.**

Example:

```text
studyvault-google-client-id
```

It tells Google:

```text
This request is coming from StudyVault.
```

A client ID is generally not treated as a password.

---

### Client Secret

**Client Secret is a confidential credential used by a backend application to prove its identity to the authorization server.**

Example:

```text
StudyVault backend exchanges an authorization code with Google.
It includes its client secret during this server-to-server exchange.
```

Important:

```text
Client secret must remain on the backend.
It must not be exposed in frontend/browser code.
```

---

## 8. Redirect URI

### Definition

**Redirect URI is the URL where the authorization provider sends the user after login or consent.**

Example:

```text
https://studyvault.com/api/google-drive/callback
```

After approval:

```text
Google redirects the browser back to StudyVault with an authorization code.
```

### Why It Matters

Google only redirects to pre-registered URLs. This prevents an attacker from making Google send authorization results to an unrelated website.

---

## 9. Authorization Code

### Definition

**Authorization Code is a temporary, one-time value returned after the user approves an OAuth request.**

Example:

```text
Google → StudyVault callback:
code=temporary_authorization_code
```

StudyVault backend then exchanges the code with Google:

```text
Authorization Code
        ↓
Google token endpoint
        ↓
Access Token and optionally Refresh Token
```

### Important Point

The authorization code is not normally used to call Google Drive directly.

```text
Authorization Code = exchange once for tokens
Access Token       = call the protected API
```

---

## 10. Scope

### Definition

**Scope describes the permission an application is requesting.**

Examples:

|Scope Purpose|Meaning|
|---|---|
|Basic identity|Read user identity information|
|Drive read-only|View Drive files without modifying them|
|Calendar read|View calendar events|
|Gmail send|Send email through the user's account|

### Example

```text
StudyVault wants only to import Drive files.
```

It should request:

```text
Read-only Drive permission
```

not:

```text
Full permission to edit or delete Drive files
```

### Principle

```text
Request only the permissions required for the feature.
```

---

## 11. Consent Screen

### Definition

**Consent screen is the provider-controlled screen where the user approves or rejects requested permissions.**

Example:

```text
StudyVault wants to:
- View files in your Google Drive

[Cancel] [Allow]
```

### Purpose

The user stays in control of:

```text
Which application gets access
Which data it may access
Whether access should be granted at all
```

---

## 12. Access Token

### Definition

**Access Token is a short-lived credential used by an application to access a protected API.**

### Example

After the user connects Google Drive, StudyVault receives a Google access token.

StudyVault sends:

```http
GET /drive/v3/files
Authorization: Bearer <google-access-token>
```

Google Drive checks the token and returns permitted files.

### Important Properties

```text
Issued by: Google
Sent to: Google Drive API
Purpose: Access approved Google resources
Lifetime: Usually short-lived
```

### Important Distinction

```text
Google Access Token → accesses Google APIs
StudyVault Session  → accesses StudyVault APIs
```

These are not interchangeable.

---

## 13. Refresh Token

### Definition

**Refresh Token is a long-lived credential used to obtain new access tokens after old access tokens expire.**

### Example

```text
StudyVault imported Google Drive files yesterday.
Today its Google access token has expired.
```

Instead of asking the user to connect Drive again:

```text
StudyVault sends stored refresh token to Google
        ↓
Google returns a new access token
        ↓
StudyVault continues reading permitted Drive files
```

### When Refresh Tokens Are Useful

|Use Case|Refresh Token Needed?|
|---|--:|
|One-time login with Google|Usually no|
|Read Drive files only during current interaction|Possibly not|
|Sync Drive files later while user is absent|Yes|
|Read calendar events every day|Yes|

### Important Security Rule

```text
Refresh tokens should be stored securely on the backend.
They should not be sent with normal frontend requests.
```

---

## 14. ID Token vs Access Token vs Refresh Token

|Token|Answers Which Question?|Sent To|Example Use|
|---|---|---|---|
|**ID Token**|Who is the user?|Your application backend|Sign in with Google|
|**Access Token**|What protected API can the app access now?|Resource API|Read Google Drive files|
|**Refresh Token**|Can the app obtain a new access token later?|Authorization server|Continue Drive sync tomorrow|

### Bare Meaning

```text
ID Token      = identity proof
Access Token  = temporary API permission
Refresh Token = permission renewal credential
```

---

## 15. Your Application Session

### Definition

**Application Session is the login state created by your own backend after it accepts the user's identity.**

Example:

```text
Google confirms the user is Arpan.
StudyVault finds account ID 914.
StudyVault creates a session cookie.
```

Later requests:

```http
GET /api/notes
Cookie: studyvault_session=SESSION_ABC123
```

### Important Point

Your session is separate from Google tokens.

```text
StudyVault Session       → user is logged into StudyVault
Google Access Token      → StudyVault may access Google Drive
Google Refresh Token     → StudyVault may renew Drive access
```

A user may be:

```text
Logged into StudyVault but not connected to Google Drive.
```

or:

```text
Logged into StudyVault and connected to Google Drive.
```

---

## 16. Login-Only Use Case

Application feature:

```text
Sign in with Google
```

The application only needs identity.

### Tokens Needed

```text
Google ID Token
StudyVault Session Cookie
```

### Usually Not Needed

```text
Google Access Token for Drive
Google Refresh Token
```

### Flow Meaning

```text
Google identifies the user.
StudyVault creates or finds its own user account.
StudyVault manages future requests using its own session.
```

---

## 17. Google Drive Access Use Case

Application feature:

```text
Import files from Google Drive
```

The application needs permission to read Google-owned data.

### Tokens Needed

```text
Google Access Token
Google Refresh Token, if future/offline access is needed
```

### Flow Meaning

```text
User grants Drive permission.
Google issues access token.
StudyVault calls Google Drive API.
Refresh token allows future Drive access without repeated consent.
```

---

## 18. Login and Drive Access Together

An application may support both:

```text
Sign in with Google
Connect Google Drive
```

These should be thought of separately:

|Feature|Purpose|Main Credential|
|---|---|---|
|Sign in with Google|Create/login to application account|ID Token|
|Use StudyVault|Access application's own data|StudyVault Session|
|Connect Google Drive|Grant permission to Google files|Access Token|
|Access Drive later|Renew Google API access|Refresh Token|

### Recommended Pattern

```text
Ask for login first.
Ask for Drive permission only when the user chooses a Drive-related feature.
```

This avoids asking for unnecessary permissions during registration.

---

## 19. Compact Mental Model

```text
OAuth 2.0:
    Allows an application to access protected resources
    with the user's permission.

OpenID Connect:
    Allows an application to verify who the user is.

JWT:
    A signed token format that may carry identity or permission claims.

ID Token:
    Proof of user identity.

Access Token:
    Temporary permission to call an API.

Refresh Token:
    Credential for getting a new access token later.

Session Cookie:
    Your application's own mechanism for keeping its user logged in.
```

---

## 20. One Complete Mapping

```text
User signs in with Google
    → OpenID Connect
    → Google ID Token
    → StudyVault creates session

User connects Google Drive
    → OAuth 2.0 authorization
    → Google Access Token
    → Google Refresh Token if long-term access is required

User reads StudyVault notes
    → StudyVault Session Cookie

StudyVault reads user's Drive files
    → Google Access Token

Access Token expires
    → Google Refresh Token obtains new Access Token
```