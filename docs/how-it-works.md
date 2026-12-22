[Back to the README](../README.md)

# How it works

allauth's [headless mode](https://docs.allauth.org/en/latest/headless/index.html) is a JSON
API with two flavours. **App** endpoints (`/_allauth/app/v1/…`) use tokens and no cookies;
with allauth's `JWTTokenStrategy` they answer every successful login with an access and a
refresh JWT. **Browser** endpoints (`/_allauth/browser/v1/…`) use the session cookie and
Django's CSRF protection, which is what allauth recommends for web pages.

An app, a script or curl talks to the app endpoints:

```mermaid
sequenceDiagram
    autonumber
    participant C as App or curl
    participant A as allauth (/_allauth/app/v1)
    participant API as Your API (/api/...)
    C->>A: POST /auth/signup or /auth/login (email, password)
    A-->>C: 200, meta.access_token + meta.refresh_token
    C->>API: GET /api/me with Authorization: Bearer access
    API-->>C: 200 (allauth's JWTTokenAuthentication checked the token)
    Note over C,API: 5 minutes later the access token expires
    C->>A: POST /tokens/refresh (refresh_token)
    A-->>C: 200, new access + new refresh (the old refresh token is retired)
    C->>A: DELETE /auth/session with Authorization: Bearer access
    A-->>C: 401 signed out, both tokens stop working
```

A web page logs in with the browser endpoints, which is also the only way to do a
third-party *redirect* login, and then swaps its session for the same token pair:

```mermaid
sequenceDiagram
    autonumber
    participant B as Web page
    participant D as Django + allauth
    participant P as Google, Microsoft or LINE
    B->>D: form POST /_allauth/browser/v1/auth/provider/redirect
    D-->>B: 302 to the provider (state kept in the session)
    B->>P: sign in and agree
    P-->>B: 302 to /api/allauth/google/login/callback/?code=...&state=...
    B->>D: follow the redirect
    Note over D: allauth swaps the code for the profile,<br/>checks the email rules, logs the session in
    D-->>B: 302 to callback_url, or callback_url?error=email_taken etc.
    B->>D: POST /api/auth/jwt (session cookie + CSRF token)
    D-->>B: access + refresh JWT tied to this session
    B->>D: GET /api/me with Authorization: Bearer access
```

The tokens belong to a server-side session. Logging out (from either flavour) deletes that
session, so the refresh token stops working at once. The access token does too, because
`JWT_STATEFUL_VALIDATION` is on by default; turn it off and access tokens stay valid until
they expire, without a session lookup per request.

## Endpoints

| Path | What it does | Comes from |
|---|---|---|
| `/_allauth/browser/v1/…` | sign-up, login, session, third-party redirect, linked accounts (cookie + CSRF) | allauth |
| `/_allauth/app/v1/…` | the same for apps, plus `POST tokens/refresh` (no cookies) | allauth |
| `/_allauth/openapi.html` | allauth's API reference (also `.json` and `.yaml`) | allauth |
| `/api/allauth/<provider>/login/callback/` | where providers send people back | allauth |
| `/api/me` | example protected endpoint | `backend/api/views.py` |
| `/api/auth/jwt` | the signed-in browser session gets a JWT pair | `backend/api/views.py` |
| `/api/docs/`, `/api/redoc/`, `/api/schema/` | docs for `/api/…`, staff only | drf-spectacular |
| `/admin/` | Django admin | Django |
| `/` and `/account/…` | the demo page | `backend/demo/` |
