# Sample Flow: Your Application Logs In Users with Google and Reads Their Google Drive Files

Assume you are building:

```text
Application: StudyVault
Backend:     Your Spring Boot server
Database:    Your application's database

Features:
1. User logs into StudyVault using Google.
2. User can click "Import from Google Drive".
3. StudyVault reads files from that user's Google Drive.
```

There are now **two separate relationships**:

```text
User ↔ StudyVault
    Login/session for using your application

StudyVault ↔ Google Drive
    Permission for reading the user's Drive files
```

These relationships use different tokens.

---

## The Important Objects

|Object|Issued by|Used by|Purpose|
|---|---|---|---|
|**Google ID Token**|Google|StudyVault backend|Proves who the user is during Google sign-in|
|**StudyVault Session Cookie**|StudyVault backend|StudyVault backend|Keeps the user logged into your app|
|**Google Drive Access Token**|Google|Google Drive API|Lets StudyVault access permitted Drive data temporarily|
|**Google Drive Refresh Token**|Google|Google token endpoint|Lets StudyVault obtain new Drive access tokens later|

The key separation:

```text
Google ID Token          = "Who is this user?"
StudyVault Session       = "Is this user logged into my app?"
Google Drive Access Token = "May this app read this user's Drive data now?"
Google Refresh Token     = "May this app obtain another Drive access token later?"
```

Google recommends separating sign-in from authorization to access Google data, and requesting permissions when the user needs the feature rather than requesting everything during initial login. ([Google for Developers](https://developers.google.com/identity/oauth2/web/guides/overview?utm_source=chatgpt.com "Authorizing for Web | Web guides"))

---

# Recommended User Experience

A clean application flow is:

```text
Step 1: User signs into StudyVault with Google.
        Only identity permission is requested.

Step 2: Inside StudyVault, user clicks "Connect Google Drive".
        Drive permission is requested separately.

Step 3: StudyVault stores permission securely and imports Drive files.
```

Why separate them?

A user may want to use StudyVault without connecting Google Drive. Your login screen should not immediately ask for powerful Drive access unless it is necessary for the application to function.

---

# Part 1: User Signs Into Your Application

## Step 1: User clicks “Sign in with Google”

Browser page:

```text
StudyVault
[ Sign in with Google ]
```

For login, your application requests only identity-related scopes:

```text
openid
email
profile
```

These mean:

|Scope|Purpose|
|---|---|
|`openid`|Request authenticated user identity using OpenID Connect|
|`email`|Receive the user's email|
|`profile`|Receive basic profile information such as name|

The browser interacts with Google and receives a signed Google identity credential, typically an **ID token**.

---

## Step 2: Browser sends Google identity proof to your backend

Your frontend sends the Google ID token to your Spring Boot backend:

```http
POST /api/auth/google/login
Host: studyvault.com
Content-Type: application/json

{
  "idToken": "<google-signed-id-token>"
}
```

Simplified Google ID token contents:

```json
{
  "iss": "https://accounts.google.com",
  "sub": "google-user-582930174",
  "email": "arpan@gmail.com",
  "name": "Arpan",
  "aud": "studyvault-google-client-id",
  "exp": 1780310000
}
```

Your backend verifies:

```text
Was this token signed by Google?
Was it issued for StudyVault?
Has it expired?
Is the issuer actually Google?
```

Conceptually:

```text
signature is valid
iss == Google
aud == StudyVault's Google client ID
exp is in the future
```

Google's server-side sign-in guidance requires the backend to verify the ID token before using its user information to create a session or user account. ([Google for Developers](https://developers.google.com/identity/openid-connect/openid-connect?utm_source=chatgpt.com "OpenID Connect | Sign in with Google"))

---

## Step 3: Your application creates or finds the user

Your backend uses Google's stable user identifier:

```text
googleSubjectId = "google-user-582930174"
```

Database query:

```sql
SELECT *
FROM users
WHERE google_subject_id = 'google-user-582930174';
```

### First login

No matching account exists, so StudyVault creates one:

```json
{
  "studyVaultUserId": 914,
  "googleSubjectId": "google-user-582930174",
  "email": "arpan@gmail.com",
  "displayName": "Arpan"
}
```

### Future login

The row already exists, so StudyVault loads:

```text
Existing StudyVault user ID: 914
```

---

## Step 4: StudyVault creates its own login session

Your backend now creates its own session cookie:

```http
HTTP/1.1 200 OK
Set-Cookie: studyvault_session=SESSION_ABC123; HttpOnly; Secure; SameSite=Lax
```

Now the user is logged into **StudyVault**.

Future ordinary requests use this cookie:

```http
GET /api/notes
Host: studyvault.com
Cookie: studyvault_session=SESSION_ABC123
```

StudyVault validates its own session:

```text
SESSION_ABC123 belongs to StudyVault user 914.
Return that user's notes.
```

At this point:

```text
Google Drive has not been accessed.
No Google Drive access token is required.
No Google Drive refresh token is required.
```

---

# Part 2: User Connects Google Drive

The user is already logged into StudyVault.

Inside your application they click:

```text
[ Import Files from Google Drive ]
```

Now the application needs permission to access Google-owned resources.

---

## Step 1: StudyVault requests Drive permission

Your browser redirects or opens a Google authorization dialog requesting a Drive scope.

For a read-only import feature, a conceptual scope is:

```text
https://www.googleapis.com/auth/drive.readonly
```

Meaning:

```text
StudyVault wants permission to view files in this user's Google Drive.
```

The authorization request conceptually looks like:

```http
GET https://accounts.google.com/o/oauth2/v2/auth
    ?client_id=studyvault-google-client-id
    &redirect_uri=https://studyvault.com/api/google-drive/callback
    &response_type=code
    &scope=https://www.googleapis.com/auth/drive.readonly
    &access_type=offline
    &state=random-security-value
```

Important parameters:

|Parameter|Meaning|
|---|---|
|`client_id`|Identifies StudyVault to Google|
|`redirect_uri`|Where Google sends the browser after approval|
|`response_type=code`|Request a short-lived authorization code|
|`scope`|The exact Drive permission requested|
|`access_type=offline`|Request the ability to access Drive later, even when the user is absent|
|`state`|Prevents request-forgery attacks and connects the callback to the original user action|

Google OAuth for web server applications supports obtaining an authorization code, exchanging it for access and refresh tokens, and later accessing Google APIs after the user has left the application. ([Google for Developers](https://developers.google.com/identity/protocols/oauth2/web-server?utm_source=chatgpt.com "Using OAuth 2.0 for Web Server Applications | Authorization"))

---

## Step 2: Google displays the permission screen

Google displays something like:

```text
StudyVault wants to access your Google Account

Allow StudyVault to:
- View files in your Google Drive

[ Cancel ]    [ Allow ]
```

This is different from login.

During login, Google answered:

```text
Who is this user?
```

Now Google is asking:

```text
Does this user allow StudyVault to read Drive files?
```

The user clicks:

```text
Allow
```

---

## Step 3: Google redirects browser back with an authorization code

Google redirects the browser to your backend callback endpoint:

```http
GET /api/google-drive/callback?code=GOOGLE_AUTHORIZATION_CODE&state=random-security-value
Host: studyvault.com
Cookie: studyvault_session=SESSION_ABC123
```

Your backend knows:

```text
The currently logged-in StudyVault user is 914.
This Drive authorization callback belongs to that user.
```

The authorization code is not used to access Drive directly.

It is a temporary one-time value that your backend exchanges for tokens.

---

# Part 3: Your Backend Exchanges the Code for Google Tokens

Your Spring Boot backend sends a server-to-server request to Google:

```http
POST https://oauth2.googleapis.com/token
Content-Type: application/x-www-form-urlencoded

code=GOOGLE_AUTHORIZATION_CODE
&client_id=studyvault-google-client-id
&client_secret=studyvault-google-client-secret
&redirect_uri=https://studyvault.com/api/google-drive/callback
&grant_type=authorization_code
```

Google validates:

```text
Is this authorization code valid?
Was it issued for StudyVault?
Does the redirect URI match?
Has this code already been used?
Did the user approve the requested Drive scope?
```

Google then responds:

```json
{
  "access_token": "GOOGLE_DRIVE_ACCESS_TOKEN_A",
  "expires_in": 3600,
  "refresh_token": "GOOGLE_DRIVE_REFRESH_TOKEN_R",
  "scope": "https://www.googleapis.com/auth/drive.readonly",
  "token_type": "Bearer"
}
```

Meaning:

|Token|Purpose|
|---|---|
|`GOOGLE_DRIVE_ACCESS_TOKEN_A`|May be used immediately to call Google Drive API|
|`GOOGLE_DRIVE_REFRESH_TOKEN_R`|May later be exchanged for a new Drive access token|

---

# Where Does Your Backend Store These Tokens?

The access token is temporary. The refresh token is the important long-lived credential.

Your backend stores a Drive connection record associated with the StudyVault user:

```json
{
  "studyVaultUserId": 914,
  "googleDriveConnected": true,
  "googleRefreshTokenEncrypted": "<encrypted-google-refresh-token>",
  "grantedScopes": [
    "https://www.googleapis.com/auth/drive.readonly"
  ]
}
```

Your backend should treat the Google refresh token like a password:

```text
Do not send it to the frontend unnecessarily.
Do not include it in normal browser requests.
Do not log it.
Store it encrypted or through secure secret storage.
```

---

# Part 4: Your Backend Calls Google Drive

The user clicks:

```text
[ Show My Google Drive Files ]
```

The browser does **not** need to send the Google token.

It sends its ordinary StudyVault session cookie:

```http
GET /api/google-drive/files
Host: studyvault.com
Cookie: studyvault_session=SESSION_ABC123
```

Your backend validates:

```text
This is logged-in StudyVault user 914.
User 914 has connected Google Drive.
Use that user's Google access token.
```

Then your backend makes a separate request to Google Drive:

```http
GET https://www.googleapis.com/drive/v3/files?pageSize=10&fields=files(id,name,mimeType)
Authorization: Bearer GOOGLE_DRIVE_ACCESS_TOKEN_A
```

Google Drive verifies the Google-issued access token and returns only data permitted by the token's scopes. Access tokens are sent to Google APIs through the HTTP `Authorization: Bearer` header and are limited by their granted scopes. ([Google for Developers](https://developers.google.com/identity/protocols/oauth2?utm_source=chatgpt.com "Using OAuth 2.0 to Access Google APIs | Authorization"))

Example Google Drive response:

```json
{
  "files": [
    {
      "id": "drive-file-101",
      "name": "System Design Notes.pdf",
      "mimeType": "application/pdf"
    },
    {
      "id": "drive-file-102",
      "name": "DSA Tracker.xlsx",
      "mimeType": "application/vnd.google-apps.spreadsheet"
    }
  ]
}
```

Your backend may return a simplified version to the frontend:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "files": [
    {
      "id": "drive-file-101",
      "name": "System Design Notes.pdf"
    },
    {
      "id": "drive-file-102",
      "name": "DSA Tracker.xlsx"
    }
  ]
}
```

---

# Entire Request Chain for Listing Drive Files

```text
Browser
  |
  | GET /api/google-drive/files
  | Cookie: studyvault_session=SESSION_ABC123
  v
StudyVault Backend
  |
  | Validates StudyVault session:
  | user = 914
  |
  | Looks up user's Google Drive authorization:
  | Google access token available
  |
  | GET /drive/v3/files
  | Authorization: Bearer GOOGLE_DRIVE_ACCESS_TOKEN_A
  v
Google Drive API
  |
  | Validates Google access token and Drive scope
  | Returns permitted files
  v
StudyVault Backend
  |
  | Returns file list to the browser
  v
Browser
```

Notice there are two authenticated HTTP requests:

|Request|Credential Sent|Who Validates It?|
|---|---|---|
|Browser → StudyVault backend|`studyvault_session` cookie|StudyVault|
|StudyVault backend → Google Drive API|Google Drive access token|Google|

---

# Part 5: Access Token Expires

Google access tokens are short-lived. Suppose one hour later the user again opens Drive files.

Browser request:

```http
GET /api/google-drive/files
Host: studyvault.com
Cookie: studyvault_session=SESSION_ABC123
```

Your backend needs to call Google Drive again, but:

```text
GOOGLE_DRIVE_ACCESS_TOKEN_A has expired.
```

Your backend must get a new access token.

---

## Refresh Request

Your backend sends the stored Google refresh token to Google's token endpoint:

```http
POST https://oauth2.googleapis.com/token
Content-Type: application/x-www-form-urlencoded

client_id=studyvault-google-client-id
&client_secret=studyvault-google-client-secret
&refresh_token=GOOGLE_DRIVE_REFRESH_TOKEN_R
&grant_type=refresh_token
```

Google responds:

```json
{
  "access_token": "GOOGLE_DRIVE_ACCESS_TOKEN_B",
  "expires_in": 3600,
  "scope": "https://www.googleapis.com/auth/drive.readonly",
  "token_type": "Bearer"
}
```

Your backend now calls Google Drive again:

```http
GET https://www.googleapis.com/drive/v3/files?pageSize=10
Authorization: Bearer GOOGLE_DRIVE_ACCESS_TOKEN_B
```

No new consent screen is needed because the user already granted Drive permission and the refresh token still represents that authorization. Google documents the refresh token as the credential a server-side app stores for future use when obtaining new access tokens after the earlier access token expires. ([Google for Developers](https://developers.google.com/identity/protocols/oauth2/web-server?utm_source=chatgpt.com "Using OAuth 2.0 for Web Server Applications | Authorization"))

---

# Does the Browser Ever See the Google Refresh Token?

In this backend-controlled design:

```text
No.
```

The browser only has:

```text
StudyVault session cookie
```

Your backend stores:

```text
Google Drive refresh token
```

This keeps the powerful long-lived Google credential away from browser JavaScript and ties Drive operations to authenticated StudyVault users.

---

# Part 6: Returning Next Week

Assume:

```text
StudyVault session expired.
Google Drive refresh token is still stored by StudyVault.
```

The user visits StudyVault again.

## Step 1: User signs into StudyVault again

```text
User clicks "Sign in with Google"
        ↓
Google gives new identity proof
        ↓
StudyVault finds existing user 914
        ↓
StudyVault creates new session cookie
```

## Step 2: User opens imported Drive feature

StudyVault checks its database:

```json
{
  "studyVaultUserId": 914,
  "googleDriveConnected": true,
  "googleRefreshTokenEncrypted": "<stored-token>"
}
```

It already has valid Drive authorization. It does not need to ask the user to approve Drive access again unless:

```text
The user revoked permission.
The refresh token expired or became invalid.
The application requests additional scopes.
Google requires consent again for a security/policy reason.
```

Then the backend refreshes the Google access token and accesses Drive again.

---

# Part 7: What Happens If the User Disconnects Google Drive?

Inside StudyVault, the user clicks:

```text
[ Disconnect Google Drive ]
```

Your backend should:

```text
1. Revoke or discard Google authorization as appropriate.
2. Delete the stored Google refresh token.
3. Mark Drive as disconnected in your database.
```

Example database state afterward:

```json
{
  "studyVaultUserId": 914,
  "googleDriveConnected": false,
  "googleRefreshTokenEncrypted": null
}
```

The user can still remain logged into StudyVault:

```text
StudyVault login:       active
Google Drive permission: removed
```

Again, application login and Google Drive authorization are independent.

---

# What If You Ask for Login and Drive Permission Together?

Technically, your application may request identity scopes and Drive scope together:

```text
openid
email
profile
https://www.googleapis.com/auth/drive.readonly
```

Then the first Google interaction can both:

```text
Identify the user
and
Request Drive permission
```

Google may return:

```text
ID token
Access token
Refresh token, when offline access is requested and granted
```

However, for many applications this is worse user experience:

```text
User only wants to create an account,
but immediately sees:
"Allow this application to view your Google Drive files."
```

The cleaner flow is usually:

```text
Login first.
Request Drive permission only when the user clicks a Drive-related feature.
```

This is called **incremental authorization**, and Google recommends requesting scopes when access is required rather than requesting unnecessary permissions up front. ([Google for Developers](https://developers.google.com/identity/protocols/oauth2?utm_source=chatgpt.com "Using OAuth 2.0 to Access Google APIs | Authorization"))

---

# Endpoint Layout in Your Application

A clean backend might expose endpoints like:

|Endpoint|Purpose|Credential Used|
|---|---|---|
|`POST /api/auth/google/login`|Log in using Google identity|Google ID token|
|`POST /api/auth/logout`|Log out of StudyVault|StudyVault session|
|`GET /api/google-drive/connect`|Start Drive permission flow|StudyVault session|
|`GET /api/google-drive/callback`|Receive Google authorization code|Google authorization code + StudyVault session/state|
|`GET /api/google-drive/files`|List user's Drive files|StudyVault session internally mapped to Google token|
|`DELETE /api/google-drive/connection`|Remove Drive access|StudyVault session|

---

# Token Ownership Summary

|Token / Session|Where it comes from|Where it is stored|Where it is sent|
|---|---|---|---|
|Google ID token|Google sign-in|Usually processed briefly by backend|Browser/front end → StudyVault backend during login|
|StudyVault session cookie|StudyVault backend|Browser cookie storage|Browser → StudyVault backend on app requests|
|Google Drive access token|Google authorization server|Backend token storage/cache|StudyVault backend → Google Drive API|
|Google Drive refresh token|Google authorization server|Backend secure persistent storage|StudyVault backend → Google token endpoint only|

---

# Final Mental Model

```text
Login to your application:

Google proves the user's identity.
StudyVault creates its own session.


Connect Google Drive:

Google asks the user for permission.
StudyVault receives Google Drive access and refresh tokens.


Read Drive files:

Browser authenticates to StudyVault using StudyVault session.
StudyVault authenticates to Google Drive using Google's access token.


Access token expires:

StudyVault sends Google's refresh token to Google.
Google returns a new access token.
StudyVault continues calling Google Drive.
```

The most important distinction is:

```text
Your application's session proves:
    "This user is allowed to use StudyVault."

Google Drive access token proves:
    "StudyVault is allowed to access this user's Drive data."
```