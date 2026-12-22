[Back to the README](../README.md)

# Getting started

You need Docker. Everything else runs in the container.

```bash
git clone https://github.com/NatLee/django-allauth-jwt-template.git
cd django-allauth-jwt-template
cp .env.example .env
docker compose up --build
```

Open <http://localhost:5566>. Create an account, call the API with the token, refresh it,
link the **Dummy** provider (a fake one for local testing, so you need no Google keys yet),
and log out. Emails, such as the confirmation link, are printed in the `docker compose` log.

In a second terminal, walk the same lifecycle with nothing but curl:

```bash
bash examples/walkthrough.sh
```

```text
1. Sign up as ada@example.com
  POST   /_allauth/app/v1/auth/signup                   -> 200
  access token:  eyJhbGciOiJIUzI1NiIsInR5…
  refresh token: eyJhbGciOiJIUzI1NiIsInR5…

2. Call your API with the access token
  GET    /api/me                                        -> 200
  {"id":8,"email":"ada@example.com","username":"ada","authenticated_with":"jwt","token_expires_at":1793747953}
  GET    /api/me                                        -> 401
  (no token, no entry)

3. Refresh: a new access token and a new refresh token
  POST   /_allauth/app/v1/tokens/refresh                -> 200
  new access token:  eyJhbGciOiJIUzI1NiIsInR5…
  POST   /_allauth/app/v1/tokens/refresh                -> 400
  (the old refresh token works only once)

4. Log out with the access token
  DELETE /_allauth/app/v1/auth/session                  -> 401
  (401 here means: you are signed out now)
  GET    /api/me                                        -> 401
  POST   /_allauth/app/v1/tokens/refresh                -> 400
  (both tokens of that session are dead)

5. Log in again with the password
  POST   /_allauth/app/v1/auth/login                    -> 200
  GET    /api/me                                        -> 200
  DELETE /_allauth/app/v1/auth/session                  -> 401

Every step behaved as expected.
```

A single call looks like this (tokens shortened):

```bash
curl -s -X POST http://localhost:5566/_allauth/app/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email": "ada@example.com", "password": "correct-horse-battery-staple"}'
```

```json
{"status": 200,
 "data": {"user": {"id": 8, "display": "ada", "email": "ada@example.com", "has_usable_password": true, "username": "ada"},
          "methods": [{"method": "password", "at": 1793747661.151227, "email": "ada@example.com"}]},
 "meta": {"is_authenticated": true,
          "session_token": "xwt2etiwtfejg8pntukuvlfj2c4b4z2x",
          "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE3OTM3…",
          "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpYXQiOjE3OTM3…"}}
```

To use the Django admin, make yourself a superuser:

```bash
docker compose exec api python manage.py createsuperuser
```

<details>
<summary>Without Docker (Python 3.12 or newer)</summary>

```bash
cp .env.example .env
cd backend
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
python manage.py migrate
python manage.py runserver 5566
```

`manage.py` reads the `.env` next to `.env.example`.
</details>
