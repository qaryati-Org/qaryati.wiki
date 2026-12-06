# Qaryati – Palestinian Villages Knowledge Platform

Qaryati is a backend REST API that stores structured, sourced and verifiable
information about Palestinian villages: names and their origins,
administration, geography, population over time, history, heritage, economy
and facilities.

- **84 endpoints** under `/api/v1`, documented publicly on
  [API-Dog](https://5r4b2l6mhx.apidog.io)
- **NestJS · TypeScript · PostgreSQL 16 · TypeORM · Docker**
- **987 unit tests and 469 end-to-end tests**, run in CI on every push
- Every fact cites a **source**, is **verified** before it is trusted, and
  every change is recorded in an **audit log**

## Links

| | |
| --- | --- |
| Source code | [github.com/qaryati-Org/qaryati](https://github.com/qaryati-Org/qaryati) |
| API documentation | [5r4b2l6mhx.apidog.io](https://5r4b2l6mhx.apidog.io) |
| Detailed technical docs | [`docs/` folder](https://github.com/qaryati-Org/qaryati/tree/main/docs) |

## Wiki pages

1. [Getting Started](Getting-Started): run the system with Docker, seed data, tests
2. [Architecture](Architecture): modular monolith, modules, layers, request lifecycle
3. [Database](Database): schema, constraints, indexes, migrations
4. [API Guide](API-Guide): conventions, pagination, error format, endpoint groups
5. [Security and Audit](Security-and-Audit): authentication, roles, audit log
6. [Data Quality and Provenance](Data-Quality-and-Provenance): sources, verification, conflicting data
7. [External API](External-API): Nominatim geocoding with timeout, retry, rate limit and cache
8. [Performance](Performance): k6 load tests and the optimizations they led to
9. [Architecture Decisions](Architecture-Decisions): the five ADRs
10. [Development Workflow](Development-Workflow): Git rules, reviews, CI, testing

## Team

| Member | Area |
| --- | --- |
| Rashad Hindi | Village core, search, project infrastructure |
| Lina Shakhshir | Authentication, users, roles, audit log, security configuration |
| Ahmad Said | Sources and provenance, verification, population, history, heritage |
| Yahya Jaraa | External geocoding API, geography, economy, facilities |

Advanced Software Engineering, Fall 2026, Dr. Amjad AbuHassan.
