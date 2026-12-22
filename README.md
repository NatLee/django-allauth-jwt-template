<p align="center">
  <img src="docs/images/cover.png" alt="django-allauth-jwt-template: your SPA or app signs up, logs in or uses Google; allauth's headless API (/_allauth/app/v1/auth/login) answers with an access and a refresh JWT; your API accepts Authorization: Bearer" width="100%">
</p>

<p align="center">
  <a href="https://github.com/NatLee/django-allauth-jwt-template/actions/workflows/ci.yml"><img src="https://github.com/NatLee/django-allauth-jwt-template/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.12%20%7C%203.13%20%7C%203.14-3776AB" alt="Python 3.12 | 3.13 | 3.14">
  <img src="https://img.shields.io/badge/django-5.2%20LTS-0C4B33" alt="Django 5.2 LTS">
  <img src="https://img.shields.io/badge/django--allauth-65.21-4f46e5" alt="django-allauth 65.21">
</p>

# django-allauth-jwt-template

A Django starting point where [django-allauth](https://docs.allauth.org/) does all the account work and hands your frontend a **JWT**. There is no hand-written OAuth or token code to maintain, and a small demo page plus a curl script show every step.

- **Email and password**: sign-up, email confirmation, password reset.
- **Google, Microsoft and LINE**: each turns on when its client ID is in `.env`; allauth knows over a hundred more.
- **Tokens done right**: refresh tokens rotate, and logging out really ends them.
- **For apps and web pages**: a token API without cookies, and a session API with CSRF protection.
- **Account linking**: with rules for allowed email domains and for emails that already have an account.
- **Try it without keys**: a fake provider for local testing.

<p align="center">
  <img src="docs/images/demo.png" alt="The demo page: signed in, one linked account, the decoded access token (user, issued, expires, token id), the colour-coded access and refresh tokens, and a 200 response from GET /api/me authenticated with the JWT" width="680">
  <br><sub>The demo page: a linked account, both tokens, and a call to the API with them</sub>
</p>

## This or django-simple-3rd-party-jwt?

Both give a frontend a JWT after a Google or Microsoft login.

- **[django-simple-3rd-party-jwt](https://github.com/NatLee/django-simple-3rd-party-jwt)** is a
  small app you `pip install` into an existing project: Google and Microsoft only, no
  passwords, Simple JWT tokens. Pick it when "sign in with Google/Microsoft, get a JWT" is all
  you need.
- **This template** is a whole project built on django-allauth: email and password sign-up,
  email confirmation, password reset, account linking, Google, Microsoft and LINE (allauth knows
  [over a hundred providers](https://docs.allauth.org/en/latest/socialaccount/providers/index.html)),
  refresh-token rotation and logout that revokes. Pick it when you start a project and want
  real account management.

## Quick start

You need Docker. Everything else runs in the container.

```bash
git clone https://github.com/NatLee/django-allauth-jwt-template.git
cd django-allauth-jwt-template
cp .env.example .env
docker compose up --build
```

Open <http://localhost:5566>. Create an account, call the API with the token, refresh it, link the **Dummy** provider and log out. Emails, such as the confirmation link, are printed in the `docker compose` log.

In a second terminal, walk the same lifecycle with nothing but curl:

```bash
bash examples/walkthrough.sh
```

A new endpoint needs nothing extra to require a signed-in user:

```python
# backend/api/views.py
from rest_framework.response import Response
from rest_framework.views import APIView


class OrdersView(APIView):
    def get(self, request):
        return Response({"orders": [], "user": request.user.email})
```

> **Before you go live**, read [what to switch off and set](docs/building.md). The Docker image is for development (`runserver`, SQLite).

## Documentation

| Document | What's in it |
|---|---|
| [Getting started](docs/getting-started.md) | The walkthrough's output, a single login call, the admin, running without Docker |
| [How it works](docs/how-it-works.md) | Sequence diagrams for apps and web pages, every endpoint |
| [Configuration](docs/configuration.md) | Setting up Google, Microsoft and LINE, environment variables, HS256 or RS256 |
| [Build on it](docs/building.md) | Your own endpoints, extra claims, your own frontend, going live |
| [Coming from the old version](docs/upgrading.md) | Where each old endpoint and setting went |
| [Development](docs/development.md) | Tests and project layout |

## License

The template itself is licensed under [Apache-2.0](LICENSE). What you build on top of it is yours to license however you like.
