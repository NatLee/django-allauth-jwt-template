[Back to the README](../README.md)

# Configuration

## Third-party login

A provider turns on when its client ID is in `.env`; the demo page then shows its button.
Register this callback URL with the provider (replace the host for a real site):

| Provider | Variables | Callback URL |
|---|---|---|
| Google | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | `http://localhost:5566/api/allauth/google/login/callback/` |
| Microsoft | `MS_CLIENT_ID`, `MS_CLIENT_SECRET`, `MS_TENANT` | `http://localhost:5566/api/allauth/microsoft/login/callback/` |
| LINE | `LINE_CLIENT_ID`, `LINE_CLIENT_SECRET` | `http://localhost:5566/api/allauth/line/login/callback/` |
| Dummy | `ENABLE_DUMMY_PROVIDER=true` | none; a form where you pretend to be anyone |

The dummy provider is for development only: Django refuses to start with it while
`DJANGO_DEBUG` is off.

Two rules sit on top of allauth (in `backend/accounts/adapter.py`), because allauth has no
setting for them:

- **Email domains.** With `ALLOWED_EMAIL_DOMAINS=example.com,example.org`, only those domains
  can sign up, by password or through a provider, or link a provider account.
- **No second account for a known email.** If a provider reports an email that already has
  an account, the login is refused with `error=email_taken`. The person logs in to the
  existing account and links the provider from there, so nobody gets into an account just by
  owning a provider account with the same address.

Everything else is plain allauth: linking an account that belongs to someone else gives
`error=connected_other`, and the last login method cannot be unlinked while the account has
no password. A provider that shares no email (LINE can do that) leads to a short "which email?"
step.

Apps that sign in with the provider's own SDK can skip the redirect: post the ID token to
`POST /_allauth/app/v1/auth/provider/token` and get the JWT pair back (Google supports this).

## Environment variables

Everything is an environment variable; [`.env.example`](../.env.example) lists them all with
notes. The ones you will touch first:

| Variable | Default | What it does |
|---|---|---|
| `DJANGO_DEBUG` | `false` (`.env.example`: `true`) | development mode |
| `DJANGO_SECRET_KEY` | none, required unless debugging | signs sessions and, with HS256, the JWTs |
| `DJANGO_ALLOWED_HOSTS` | `localhost,127.0.0.1` | host names the site answers to |
| `FRONTEND_URL` | empty: the demo page | where allauth's emails and error redirects point |
| `CORS_ALLOWED_ORIGINS` | empty | a frontend on another origin that calls this API |
| `ACCOUNT_EMAIL_VERIFICATION` | `optional` | `optional`, `mandatory` or `none` |
| `ALLOWED_EMAIL_DOMAINS` | empty: any domain | see [Third-party login](#third-party-login) |
| `JWT_ACCESS_TOKEN_LIFETIME` | `300` | seconds |
| `JWT_REFRESH_TOKEN_LIFETIME` | `86400` | seconds |
| `JWT_STATEFUL_VALIDATION` | `true` | logout ends access tokens at once |
| `JWT_ALGORITHM`, `JWT_PRIVATE_KEY` | `HS256`, empty | see below |

HS256 signs tokens with `DJANGO_SECRET_KEY`. If other services should check tokens without
knowing a secret, switch to RS256 and give them the public key:

```bash
openssl genpkey -algorithm RSA -out jwt.pem -pkeyopt rsa_keygen_bits:2048
openssl pkey -in jwt.pem -pubout -out jwt.pub.pem   # for the other services
```

Then set `JWT_ALGORITHM=RS256` and put the private key in `JWT_PRIVATE_KEY`, in double
quotes with its line breaks written as `\n`.
