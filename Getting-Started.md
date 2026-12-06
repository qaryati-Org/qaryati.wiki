# Getting Started

## Requirements

- Docker and Docker Compose
- Node.js 22 and npm (for the seed script, tests and local development)

## Run with Docker

```bash
git clone https://github.com/qaryati-Org/qaryati.git
cd qaryati
cp .env.example .env          # then set DB_PASSWORD, ADMIN_EMAIL and ADMIN_PASSWORD
docker compose up -d --build  # API on port 3000, PostgreSQL on port 5433
npm ci && npm run seed        # load the 116 real villages (safe to re-run)
```

- In `.env`, set `ADMIN_EMAIL` and `ADMIN_PASSWORD` (at least 12 characters).
  The API creates this admin on startup, so you can log in and use every
  endpoint.
- Database migrations run automatically when the API starts.
- A new database has the 16 governorates but no villages until
  `npm run seed` runs. Run it once the health check answers `ok`.

Once it is running, on your own machine:

| What | Where |
| --- | --- |
| Health check | `GET /api/v1/health` |
| Swagger UI | `/api/docs` |
| OpenAPI JSON (for API-Dog or Postman) | `/api/docs-json` |

The same documentation is published online at
[5r4b2l6mhx.apidog.io](https://5r4b2l6mhx.apidog.io).

## Calling protected endpoints

1. `POST /api/v1/auth/login` with the admin email and password.
2. Copy the `accessToken` from the response.
3. Send it as `Authorization: Bearer <accessToken>`. In Swagger UI, click
   **Authorize** and paste it.

`GET` endpoints are public and need no token.

## Local development (API outside Docker)

```bash
npm ci
docker compose up -d db
npm run start:dev
```

## Tests and checks

```bash
npm test            # 987 unit tests
npm run test:e2e    # 469 end-to-end tests (needs `docker compose up -d db`)
npm run lint:check
npm run typecheck
```

## Configuration

All configuration comes from environment variables, validated at startup:
a missing or invalid value stops the API with a clear message instead of
failing later. The full list with defaults is in
[`.env.example`](https://github.com/qaryati-Org/qaryati/blob/main/.env.example).
Only `.env.example` is committed; real secrets stay in `.env`.

| Group | Main variables |
| --- | --- |
| Database | `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `DB_RUN_MIGRATIONS` |
| Auth | `JWT_ACCESS_SECRET`, `JWT_ACCESS_TTL_SECONDS` (900), `JWT_REFRESH_TTL_SECONDS` (604800), `AUTH_RATE_LIMIT` (5), `AUTH_RATE_LIMIT_TTL_SECONDS` (60), `CORS_ORIGINS` |
| First admin | `ADMIN_EMAIL`, `ADMIN_PASSWORD` |
| Geocoding | `GEOCODING_USER_AGENT`, `GEOCODING_TIMEOUT_MS` (3000), `GEOCODING_MAX_RETRIES` (2), `GEOCODING_CACHE_TTL_MS`, `GEOCODING_CACHE_MAX_ENTRIES` |
