[Back to the README](../README.md)

# Development

```bash
docker compose run --rm api pytest        # 65 tests
```

The tests cover sign-up and login, the token lifecycle (expiry with a moved clock, refresh
rotation, logout), the protected endpoint, and Google logins against a faked Google (redirect
login, linking, the email rules, unlinking, and ID tokens from an app). CI runs them on
Python 3.12 to 3.14 with Django 5.2, once with Django 6.1, and runs
`examples/walkthrough.sh` against `docker compose`.

```text
backend/
  config/      settings (all from environment variables), URLs
  accounts/    the two email rules (allauth adapters) and a safety check
  api/         your API: /api/me and /api/auth/jwt
  demo/        the demo page (one template, one script, one stylesheet)
  tests/
examples/walkthrough.sh   the curl walkthrough
docs/images/              cover.png (from cover.html) and the screenshot
```
