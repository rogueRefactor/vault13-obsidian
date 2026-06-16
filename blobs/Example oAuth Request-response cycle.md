## The Core Idea

For an application that only has **“Sign in with Google”**, Google is used as an **identity verifier**, not as the application’s permanent login system.

Example application:

```text
App: CodeNotes
Feature: Store programming notes
Login option: Sign in with Google
No Google Drive / Gmail / Calendar permissions
```

The flow is:

```text
Google confirms: "This is the same Google user as before."
        ↓
CodeNotes creates or finds that user's CodeNotes account.
        ↓
CodeNotes logs the user into CodeNotes using its own session cookie.
```

Google is involved when the user signs in using Google. After that, normal CodeNotes requests usually use a **CodeNotes session**, not Google tokens.

---

# The Three Separate Things

|Item|Controlled by|Purpose|
|---|---|---|
|**Google login session**|Google|Means the browser is already signed into Google|
|**Google ID token**|Google|Temporary signed proof of the user's identity, sent during Google sign-in|
|**CodeNotes session cookie**|CodeNotes backend|Keeps the user logged into CodeNotes after Google identity is verified|

Do not merge these into one concept.

```text
Being logged into Google ≠ being logged into CodeNotes
```

But being logged into Google makes it easy to log into CodeNotes again.

---

# First-Time Login: Account Creation

Suppose you visit CodeNotes for the first time.

## Step 1: You click “Sign in with Google”

```text
Browser → Google:
I want to sign into CodeNotes using my Google account.
```

CodeNotes has registered itself with Google and has a Google client ID:

```text
CodeNotes Google Client ID:
codenotes-web-client-id
```

This lets Google know:

```text
The user is trying to sign into CodeNotes.
```

---

## Step 2: Google authenticates you

If you are not currently signed into Google, Google may ask for:

```text
Email
Password
Two-factor authentication
```

If you are already signed into Google in that browser, Google may simply show:

```text
Continue as Arpan
```

or select the account almost immediately.

This is why signing in can feel instant: Google may already have its own valid session cookie in your browser. Google Identity Services can allow returning users with an active Google session to be automatically signed in or skip the account chooser when enabled by the application. ([Google for Developers](https://developers.google.com/identity/gsi/web/reference/html-reference?utm_source=chatgpt.com "Sign in with Google HTML API reference | Web guides"))

---

## Step 3: Google gives CodeNotes a signed identity proof

For login-only applications, Google commonly returns an **ID token**.

An ID token is a JWT that means:

```text
Google authenticated this user for this application.
```

Simplified ID token payload:

```json
{
  "iss": "https://accounts.google.com",
  "sub": "google-user-84729364",
  "email": "arpan@gmail.com",
  "aud": "codenotes-web-client-id",
  "exp": 1780300000
}
```

Meaning:

|Field|Meaning|
|---|---|
|`iss`|Google issued this token|
|`sub`|Stable Google-specific identity for this user|
|`email`|The user's email|
|`aud`|This token was created for CodeNotes|
|`exp`|Token expiry time|

The important identity field is usually:

```text
sub = google-user-84729364
```

The email can theoretically change. The Google subject identifier is the stable value CodeNotes should use to connect future Google sign-ins to the same internal account.

---

## Step 4: CodeNotes backend verifies the ID token

The browser sends the Google ID token to the CodeNotes backend:

```http
POST /auth/google
Host: codenotes.com
Content-Type: application/json

{
  "credential": "<google-id-token-jwt>"
}
```

CodeNotes must not blindly trust that value. It verifies:

```text
1. Was this token signed by Google?
2. Was it issued for CodeNotes?
3. Has it expired?
4. Is Google actually the issuer?
```

The backend checks:

```text
signature valid using Google's public keys
iss == Google
aud == codenotes-web-client-id
exp is still valid
```

Google's server-side verification guidance specifically requires checking the token signature, audience, issuer, and expiry before using the identity to create an account or establish a session. ([Google for Developers](https://developers.google.com/identity/gsi/web/guides/verify-google-id-token?utm_source=chatgpt.com "Verify the Google ID token on your server side | Web guides"))

---

## Step 5: CodeNotes creates your account

Because this is the first sign-in, CodeNotes searches its own database:

```sql
SELECT *
FROM users
WHERE google_subject_id = 'google-user-84729364';
```

No account exists yet.

So CodeNotes creates one:

```json
{
  "internalUserId": 1042,
  "googleSubjectId": "google-user-84729364",
  "email": "arpan@gmail.com",
  "displayName": "Arpan"
}
```

The important mapping is:

```text
Google identity:    google-user-84729364
CodeNotes account:  internalUserId = 1042
```

Google did not create your CodeNotes account. Google only provided trustworthy identity information. **CodeNotes created the account in its own database.**

---

## Step 6: CodeNotes logs you into CodeNotes

After account creation, CodeNotes creates its own session:

```text
Session ID: codenotes_session_A91K
User ID: 1042
```

It returns a cookie:

```http
HTTP/1.1 200 OK
Set-Cookie: codenotes_session=codenotes_session_A91K; HttpOnly; Secure; SameSite=Lax
```

Now you are logged into CodeNotes.

---

# Normal Requests After Login

You click “My Notes.”

Your browser sends:

```http
GET /api/notes
Host: codenotes.com
Cookie: codenotes_session=codenotes_session_A91K
```

The CodeNotes backend reads the cookie:

```text
Session codenotes_session_A91K belongs to user 1042.
Return user 1042's notes.
```

Request flow:

```text
Browser ───── CodeNotes session cookie ─────> CodeNotes Backend
```

Google is not involved.

```text
No Google token is sent.
No request is made to Google.
No Google refresh token is needed.
```

---

# What Happens When You Return Tomorrow?

There are two possible cases.

---

## Case 1: Your CodeNotes Session Still Exists

You open CodeNotes tomorrow.

Your browser still has:

```text
codenotes_session=codenotes_session_A91K
```

The request is:

```http
GET /dashboard
Cookie: codenotes_session=codenotes_session_A91K
```

CodeNotes validates its own session and logs you in automatically.

```text
Google is not contacted at all.
```

You appear logged in because your **CodeNotes session cookie** was still valid.

---

## Case 2: Your CodeNotes Session Expired or You Logged Out

Suppose you explicitly logged out of CodeNotes yesterday.

CodeNotes deleted its own session cookie:

```http
Set-Cookie: codenotes_session=; Max-Age=0
```

Today you click:

```text
Sign in with Google
```

However, your browser may still be logged into Google:

```text
Google browser session still active
```

So Google does not need to ask for your password again. It may simply show:

```text
Continue as arpan@gmail.com
```

or complete the login very quickly.

Google returns a **new identity proof**, such as a fresh ID token:

```json
{
  "sub": "google-user-84729364",
  "email": "arpan@gmail.com",
  "aud": "codenotes-web-client-id",
  "exp": "new-expiration-time"
}
```

CodeNotes verifies it and searches its database again:

```sql
SELECT *
FROM users
WHERE google_subject_id = 'google-user-84729364';
```

This time it finds:

```text
Existing CodeNotes user: 1042
```

So it does not create a second account. It simply creates a new CodeNotes session:

```http
Set-Cookie: codenotes_session=codenotes_session_NEW123; HttpOnly; Secure
```

You are logged in again.

---

# Full First Login Versus Future Login

## First Login

```text
1. Click Sign in with Google
2. Google proves identity
3. CodeNotes verifies Google's ID token
4. CodeNotes sees no linked account
5. CodeNotes creates user account
6. CodeNotes creates its own login session
```

## Future Login After Logout

```text
1. Click Sign in with Google
2. Google proves the same identity again
3. CodeNotes verifies Google's new ID token
4. CodeNotes finds existing account by Google subject ID
5. CodeNotes creates a new login session
```

The stable connection is:

```text
Google sub value → CodeNotes internal user account
```

---

# Does Google Issue Tokens Every Time?

For a fresh **Sign in with Google** event, Google provides a new signed credential proving the user's identity, commonly an ID token JWT. The application verifies that credential, then creates its own session. Google’s Sign in with Google documentation describes the returned credential as a JWT carrying the user's profile information after account selection and consent. ([Google for Developers](https://developers.google.com/identity/gsi/web/guides/display-button?utm_source=chatgpt.com "Display the Sign In With Google button | Web guides"))

However:

```text
Google does not need to issue a token for every request inside CodeNotes.
```

Token/session use looks like this:

|Action|Google involved?|What credential is used?|
|---|--:|---|
|First Google sign-in|Yes|Google ID token|
|CodeNotes creates account|No external call needed after verification|Verified Google user identity|
|View notes after login|No|CodeNotes session cookie|
|Refresh CodeNotes page|No|CodeNotes session cookie|
|Sign in again after CodeNotes logout|Yes|New Google ID token|
|Access Google Drive|Not applicable in this app|No Drive token requested|

---

# Does Google Issue a Refresh Token for Login-Only Apps?

Usually, **no Google refresh token is needed** for a login-only application.

A Google refresh token is useful when the application needs to keep accessing a Google-owned API later, for example:

```text
Read Google Calendar events tomorrow
Sync Google Drive files while the user is offline
Send Gmail messages after the user leaves the app
```

In those situations:

```text
Google access token  → call Google API now
Google refresh token → obtain new Google access tokens later
```

But CodeNotes is only asking:

```text
Who is this user?
```

It is not asking:

```text
Let me access this user's Google resources continuously.
```

Google's OpenID Connect documentation states that a refresh token is for continuous access to Google APIs while the user is not present, and requires requesting offline access. ([Google for Developers](https://developers.google.com/identity/openid-connect/openid-connect?utm_source=chatgpt.com "OpenID Connect | Sign in with Google"))

Therefore, login-only flow is usually:

```text
Google ID token        → prove identity during sign-in
CodeNotes session      → keep user logged into CodeNotes
No Google refresh token required
```

---

# Then Why Use Google at All?

Without Google login, CodeNotes must implement its own account security:

```text
Email/password registration
Password hashing
Password-reset emails
Email verification
Multi-factor authentication support
Bot/fraud protections
Handling breached or reused passwords
Login recovery
```

With Sign in with Google:

```text
Google authenticates the user.
CodeNotes receives signed proof of identity.
CodeNotes only stores the link between Google identity and CodeNotes account.
```

## For the application

CodeNotes gets:

|Benefit|Meaning|
|---|---|
|No password storage|It never handles your Google password|
|Verified identity proof|It can validate a token signed by Google|
|Stable account mapping|Future logins identify the same Google account using `sub`|
|Less authentication infrastructure|Google handles password checks, account recovery, and Google's sign-in security controls|

## For the user

You get:

|Benefit|Meaning|
|---|---|
|No new password|You do not create another password to remember|
|Faster login|An existing Google session may let you sign in immediately|
|Google account security|Your Google login protections are used during authentication|
|Easier repeat login|Selecting the same Google account maps back to your existing app account|

---

# What Does “Logout” Mean Here?

There are usually two separate logouts.

## Logout from CodeNotes

You click:

```text
Logout
```

CodeNotes deletes:

```text
codenotes_session
```

Now you are logged out of CodeNotes.

But your Google account may still be signed into the browser.

```text
Logged out of CodeNotes: yes
Logged out of Google:    no
```

That is why clicking **Sign in with Google** again can immediately log you back in.

---

## Logout from Google

You separately log out of your Google account.

Now when CodeNotes asks Google to authenticate you again, Google may require:

```text
Email
Password
Possibly two-factor authentication
```

This affects how easily Google can prove your identity next time, but it does not automatically delete your existing CodeNotes account.

---

# Concrete Request Timeline

## Day 1: Registration Through Google

```http
Browser → CodeNotes
POST /auth/google
{
  "credential": "<Google ID Token for google-user-84729364>"
}
```

```text
CodeNotes:
- Verifies Google signature
- No matching googleSubjectId exists
- Creates internal user 1042
- Creates application session
```

```http
CodeNotes → Browser
Set-Cookie: codenotes_session=AAA111
```

---

## Day 1: Read Notes

```http
Browser → CodeNotes
GET /api/notes
Cookie: codenotes_session=AAA111
```

```text
CodeNotes:
- Session AAA111 belongs to user 1042
- Returns user 1042's notes
```

Google is not involved.

---

## Day 2: CodeNotes Session Still Valid

```http
Browser → CodeNotes
GET /dashboard
Cookie: codenotes_session=AAA111
```

```text
CodeNotes:
- Session still valid
- User is already logged in
```

Google is not involved.

---

## Day 10: Session Expired, User Signs In Again

```text
User clicks Sign in with Google.
Google already recognizes the user in the browser.
Google produces a new signed ID token.
```

```http
Browser → CodeNotes
POST /auth/google
{
  "credential": "<New Google ID Token for google-user-84729364>"
}
```

```text
CodeNotes:
- Verifies Google signature
- Finds googleSubjectId = google-user-84729364
- Existing internal user is 1042
- Creates new application session
```

```http
CodeNotes → Browser
Set-Cookie: codenotes_session=BBB222
```

No second CodeNotes account is created.

---

# The Final Mental Model

```text
Google is not keeping you logged into every application.

Google gives each application trustworthy proof:
"This browser has authenticated as Google user X."

The application uses that proof to:
- create your application account the first time,
- find the same account on later sign-ins,
- create its own application login session.

After that, the application usually authenticates your ordinary requests
using its own cookie or token, not Google's token.
```

For a login-only application:

```text
Google ID Token      = one-time identity proof for a sign-in event
App Session Cookie   = ongoing login inside that application
Google Refresh Token = usually unnecessary
```