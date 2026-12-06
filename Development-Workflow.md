# Development Workflow

All work went through Git and reviewed pull requests: 48 pull requests and
223 commits from all four members between 27 October and 6 December 2026.

## Branches and pull requests

```mermaid
flowchart LR
    B[feature branch] --> PR[pull request]
    PR --> CI{"CI (GitHub Actions)<br/>lint · typecheck · build<br/>unit · e2e on PostgreSQL<br/>docker build"}
    CI -- green --> R[review by another member]
    R -- approved --> M[merge commit into main]
```

- `main` is protected: no direct pushes. A pull request needs **one approval
  and a green CI run**.
- Branch names: `feature/<module>-<short-desc>`, `fix/<module>-<desc>`,
  `docs/<topic>`.
- Small pull requests (one feature), with the template filled in: what
  changed, why (design decisions and trade-offs), which tests were added, and
  a checklist (own module only, fresh migration, no secrets, Swagger docs).
- Merged with **merge commits, never squash**, so each member's commits stay
  visible.

## Commits

Focused commits with a type and module scope:

```
feat(village): add native SQL village search
perf(village): trigram indexes for search, with k6 before/after
fix(swagger): send the bearer token to protected endpoints
docs(adr): add ADR-002 token strategy
```

## Module ownership

Each member works inside their own folder, `src/modules/<module>/`. Shared
files have one owner; changing them needs a small separate pull request.

| Shared area | Owner |
| --- | --- |
| `package.json`, Docker files, `.github/`, `src/common/`, `src/config/`, app bootstrap | Rashad Hindi |
| Security configuration (guards, roles, rate limiting, CORS) | Lina Shakhshir |
| `src/modules/source/` (provenance used by other modules) | Ahmad Said |
| Geocoding provider interface | Yahya Jaraa |

## Migrations

- A merged migration is never edited; changes come as a new migration.
- Generated migrations get a timestamp, so two people never collide.
- Each migration touches only its module's tables.
- `migration:generate --dryrun` should report no changes, which shows that
  the entities and the database agree.

## Testing

| Level | Tool | What it covers | Count |
| --- | --- | --- | --- |
| Unit | Jest | Services with mocked repositories, DTO validation, guards, retry policy, cache, parsers | 987 tests in 55 suites |
| End-to-end | Jest + Supertest | The real app (same `setupApp` as production) over HTTP against a real PostgreSQL: status codes, error format, constraints, triggers, SQL search | 469 tests in 29 suites |
| Load | k6 | Read-heavy and write scenarios before and after each optimization | 4 studies |

The tests never call real external services: the geocoding provider is
mocked.

## Continuous integration

GitHub Actions runs on every push and pull request: `npm ci`, lint, type
check (including test files), build, unit tests, end-to-end tests against a
PostgreSQL 16 service container, and a Docker image build. All 48 CI runs on
`main` passed.

## Secrets

`.env` is never committed. New variables go into `.env.example` with a
placeholder value and into the startup validation.

## Contributions

| Member | Pull requests | Commits | Approvals given |
| --- | ---: | ---: | ---: |
| Rashad Hindi | 18 | 57 | 26 |
| Ahmad Said | 16 | 70 | 10 |
| Lina Shakhshir | 9 | 43 | 11 |
| Yahya Jaraa | 5 | 53 | 1 |
