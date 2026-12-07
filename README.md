# Django Docker Project

A containerized Django application with PostgreSQL, Redis, and Nginx. The repository demonstrates a multi-stage Docker build, environment-based configuration, and a Compose-based local development setup.

## Stack

- Django 6
- PostgreSQL 16
- Redis 7
- Gunicorn
- Nginx
- Docker Compose

## Local setup

### Prerequisites

- Docker Engine
- Docker Compose plugin

### 1. Configure environment variables

Copy the example file:

```bash
cp .env.example .env.dev
```

Edit `.env.dev` and set a unique database password and a fresh Django secret key. Generate a key with:

```bash
openssl rand -base64 48
```

Do not commit `.env.dev`, `.env.prod`, or any file containing real credentials.

### 2. Build and start the services

```bash
docker compose up --build
```

### 3. Apply database migrations

In another terminal:

```bash
docker compose exec web python manage.py migrate
```

The development server is available through Nginx at [http://localhost](http://localhost).

## Configuration

The application reads configuration from environment variables:

| Variable | Purpose |
| --- | --- |
| `DJANGO_SECRET_KEY` | Required Django signing secret |
| `DJANGO_DEBUG` | Debug mode; enable only for local development |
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
- Keep production secrets in your deployment platform's secret manager.
- Configure HTTPS at the trusted reverse proxy before enabling `DJANGO_SECURE_SSL_REDIRECT`.
- Rotate any secret that was previously committed or used in a public deployment. Replacing it in the current file does not remove it from Git history.

## Production considerations

The production image runs Gunicorn rather than Django's development server. Before deploying, configure production hostnames, trusted CSRF origins, TLS termination, persistent database backups, Redis access controls, and deployment secrets. Review the production Compose file against your actual infrastructure before using it.

## Project structure

```text
.
├── app/
│   ├── Dockerfile
│   └── project/
├── nginx/
├── docker-compose.yml
├── docker-compose.prod.yml
└── .env.example
```
