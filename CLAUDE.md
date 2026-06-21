# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Main PLC API is a Django REST Framework backend providing authentication services. It uses email-based accounts, JWT authentication stored in HTTP-only cookies, and supports Google/Facebook OAuth2 social login via Djoser + python-social-auth.

## Commands

**Setup:**
```bash
pip install -r requirements.txt
cp .env.local.example .env.local  # create and populate env file
python manage.py migrate
python manage.py runserver
```

**Development:**
```bash
python manage.py runserver          # start dev server
python manage.py makemigrations     # generate migrations after model changes
python manage.py migrate            # apply migrations
python manage.py createsuperuser    # create admin user (uses email, not username)
```

**Testing:**
```bash
python manage.py test               # run all tests
python manage.py test users         # run tests for a specific app
```

## Architecture

### Authentication System

The core design is **JWT tokens delivered as HTTP-only cookies** rather than Authorization headers. This is implemented in two places:

1. **`users/authentication.py`** — `CustomJWTAuthentication` extends SimpleJWT's `JWTAuthentication` to read the `access` token from the `access` cookie (falling back to the Authorization header if present).

2. **`users/views.py`** — Four custom views wrap Djoser/SimpleJWT base views to intercept their responses and set cookies:
   - `CustomTokenObtainPairView` — login, sets both `access` and `refresh` cookies
   - `CustomTokenRefreshView` — reads `refresh` from cookie, sets new `access` cookie
   - `CustomTokenVerifyView` — reads `access` from cookie for verification
   - `CustomProviderAuthView` — social OAuth2 callback, sets both cookies
   - `LogoutView` — deletes both cookies

Cookie settings (max ages, secure flag, samesite) are configured in `settings.py` under `AUTH_COOKIE_*` keys.

### URL Structure

All endpoints are prefixed with `/api/`:
- `/api/` — Djoser built-in endpoints (user registration, activation, password reset, etc.)
- `/api/o/<provider>/` — Social OAuth2 (Google, Facebook)
- `/api/jwt/create/` — Login (email + password)
- `/api/jwt/refresh/` — Refresh access token
- `/api/jwt/verify/` — Verify access token
- `/api/logout/` — Clear auth cookies

### User Model

`users/models.py` defines `UserAccount`, a custom user model using **email as the login field** (not username). `AUTH_USER_MODEL = 'users.UserAccount'` in settings. Always use `get_user_model()` or `settings.AUTH_USER_MODEL` when referencing the user model in new code.

### Environment / Configuration

Settings load from `.env.local` (gitignored). `DEVELOPMENT_MODE=True` switches to:
- SQLite instead of PostgreSQL (`DATABASE_URL`)
- Local file storage instead of DigitalOcean Spaces (S3-compatible)

Required env vars for production: `DJANGO_SECRET_KEY`, `DATABASE_URL`, `DOMAIN`, `REDIRECT_URLS`, `AWS_SES_*` (email), `AWS_S3_*` / `AWS_STORAGE_BUCKET_NAME` (storage), `GOOGLE_AUTH_KEY` / `GOOGLE_AUTH_SECRET_KEY` (OAuth2).

### Storage

In development: local `static/` and `media/` directories. In production: DigitalOcean Spaces via `django-storages` S3 backend. A `custom_storages.CustomS3Boto3Storage` class (not yet tracked in git) handles the media backend.

## Djoser Integration

Djoser provides user CRUD and email-based flows (registration with activation email, password reset). Key settings:
- `SEND_ACTIVATION_EMAIL = True` — new users must activate via email link
- `TOKEN_MODEL = None` — disables Djoser's token auth (JWT is used instead)
- `USER_CREATE_PASSWORD_RETYPE = True` — registration requires `re_password` field
- Email templates use `django-templated-mail`; emails are sent via AWS SES
