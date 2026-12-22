[Back to the README](../README.md)

# Build on it

**Protect your own endpoints.** Every Django REST framework view accepts the access token
by default (and the browser session, handy for the browsable docs), and requires a
signed-in user. A new endpoint needs nothing extra:

```python
# backend/api/views.py
from rest_framework.response import Response
from rest_framework.views import APIView


class OrdersView(APIView):
    def get(self, request):
        return Response({"orders": [], "user": request.user.email})
```

`request.auth` holds the token's claims. To accept only tokens on one view, set
`authentication_classes = [JWTTokenAuthentication]` from
`allauth.headless.contrib.rest_framework.authentication`.

**Add claims to the token.** Subclass allauth's strategy and point the setting at it:

```python
# backend/accounts/tokens.py
from allauth.headless.tokens.strategies.jwt import JWTTokenStrategy


class TokenStrategy(JWTTokenStrategy):
    def get_claims(self, user):
        return {"email": user.email, "is_staff": user.is_staff}
```

```python
# backend/config/settings.py
HEADLESS_TOKEN_STRATEGY = "accounts.tokens.TokenStrategy"
```

**Bring your own frontend.** Replace the demo page with your SPA and set `FRONTEND_URL` so the
links in emails and the error redirects reach it. Your frontend needs to handle these paths:
`/account/verify-email/{key}`, `/account/password/reset`, `/account/password/reset/key/{key}`,
`/account/signup` and `/account/provider/callback`. On another origin, also set
`CORS_ALLOWED_ORIGINS` and `DJANGO_CSRF_TRUSTED_ORIGINS`. The demo's
[`app.js`](../backend/demo/static/demo/app.js) shows every call in under 600 lines of plain
JavaScript, and allauth's [React example](https://codeberg.org/allauth/django-allauth/src/branch/main/examples/react-spa)
covers the rest of the API.

**Before you go live:** turn `DJANGO_DEBUG` and `ENABLE_DUMMY_PROVIDER` off, set
`DJANGO_SECRET_KEY` and `DJANGO_ALLOWED_HOSTS`, pick a real email backend, set
`DJANGO_BEHIND_PROXY=true` behind an HTTPS proxy, and run a production server such as
gunicorn with a production database. The Docker image here is for development (`runserver`,
SQLite).
