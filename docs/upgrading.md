[Back to the README](../README.md)

# Coming from the old version of this template

The old version wired Simple JWT and hand-written views around allauth. Each piece now has an
allauth counterpart:

| Before | Now |
|---|---|
| `POST /api/auth/token` (username, password) | `POST /_allauth/app/v1/auth/login` (email, password) |
| `POST /api/auth/token/refresh` | `POST /_allauth/app/v1/tokens/refresh` |
| `POST /api/auth/token/verify` | `GET /_allauth/app/v1/auth/session` with the token, or call your API |
| `GET`/`DELETE /api/allauth/social/accounts` | `GET`/`DELETE /_allauth/{browser,app}/v1/account/providers` |
| `POST /api/allauth/logout` | `DELETE /_allauth/{browser,app}/v1/auth/session` |
| `GET /api/allauth/<provider>/login/?process=login` (popup) | form `POST /_allauth/browser/v1/auth/provider/redirect` |
| callback pages with the tokens in the URL | redirect to `callback_url`, then `POST /api/auth/jwt` |
| five error pages | `?error=<code>` on `callback_url` |
| `/api/__hidden_swagger` | `/api/docs/` and `/_allauth/openapi.html` |
| `SOCIALACCOUNT_VALID_EMAIL_DOMAINS` in `settings.py` | `ALLOWED_EMAIL_DOMAINS` in `.env` |
| Simple JWT: 60-hour access, 1-day refresh | allauth JWT: 5-minute access, 1-day rotating refresh |

The provider callback URLs did not change, so existing Google, Microsoft and LINE app
registrations keep working. The provider variables (`GOOGLE_CLIENT_ID`, `MS_CLIENT_ID`,
`LINE_CLIENT_ID` and their secrets) kept their names too, but `.env` now lives in the
repository root instead of `backend/`.
