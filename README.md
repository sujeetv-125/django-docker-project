# Django Docker Project

A containerized Django application with PostgreSQL, Redis, and Nginx. The repository demonstrates a multi-stage Docker build, environment-based configuration, and Compose-based development and deployment setups.

## Stack

- Django 6
- PostgreSQL 16
- Redis 7
- Gunicorn
- Nginx
- Docker Compose

## Local development

### Prerequisites

- Docker Engine
- Docker Compose plugin

### 1. Configure environment variables

```bash
cp .env.example .env.dev
```

Edit `.env.dev` and set a unique database password and a fresh Django secret key. Generate a key with:

```bash
openssl rand -base64 48
```

Do not commit `.env.dev`, `.env.prod`, or any file containing real credentials.

### 2. Start the services

```bash
docker compose up --build
```

### 3. Apply migrations

In another terminal:

```bash
docker compose exec web python manage.py migrate
```

The development server is available through Nginx at [http://localhost](http://localhost).

## Production deployment

The production Compose stack runs Gunicorn, PostgreSQL, Redis, and Nginx. Nginx is bound to host loopback at `127.0.0.1:8080`; put a trusted TLS reverse proxy in front of it.

1. Copy `.env.prod.example` to `.env.prod`.
2. Set a unique `DJANGO_SECRET_KEY`, a strong `POSTGRES_PASSWORD`, your real hostname in `DJANGO_ALLOWED_HOSTS`, and the matching HTTPS origin in `DJANGO_CSRF_TRUSTED_ORIGINS`.
3. Keep `DJANGO_DEBUG=False` and `DJANGO_SECURE_SSL_REDIRECT=True`.
4. Configure the host-level TLS proxy to forward to `http://127.0.0.1:8080` and set `X-Forwarded-Proto: https`. The app trusts that header because the Compose Nginx port is loopback-only.
5. Deploy:

```bash
docker compose -f docker-compose.prod.yml up --build -d
```

Back up PostgreSQL and protect the production environment file. Do not expose the database or Redis ports publicly.

## Configuration

| Variable | Purpose |
| --- | --- |
| `DJANGO_SECRET_KEY` | Required Django signing secret |
| `DJANGO_DEBUG` | Debug mode; enabled only for local development |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated allowed hostnames |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | Comma-separated trusted origins |
| `DJANGO_SECURE_SSL_REDIRECT` | Enable HTTPS redirects when TLS is configured |
| `POSTGRES_DB` | Database name |
| `POSTGRES_USER` | Database user |
| `POSTGRES_PASSWORD` | Required database password |
| `POSTGRES_HOST` | Database service hostname |
| `POSTGRES_PORT` | Database port |

## Security notes

- No production Django secret or database password is stored in source code.
- The application refuses to start when the Django secret or database password is missing.
- Debug mode is off by default.
- Session and CSRF cookies are marked secure when debug mode is off.
- HSTS, content-type protection, and clickjacking protection are configured for non-debug deployments.
- Production secrets belong in a deployment secret manager where possible.
- Rotate any secret that was previously committed or used in a public deployment. Replacing it in the current file does not remove it from Git history.

## Project structure

```text
.
├── app/
│   ├── Dockerfile
│   └── project/
├── nginx/
├── docker-compose.yml
├── docker-compose.prod.yml
├── .env.example
└── .env.prod.example
```
