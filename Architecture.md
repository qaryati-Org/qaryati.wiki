# Architecture

Qaryati is a **modular monolith**: one NestJS application and one PostgreSQL
database, split into feature modules with strict boundaries. The decision and
the alternatives we compared are in
[ADR-001](Architecture-Decisions#adr-001-modular-monolith).

## System overview

```mermaid
flowchart LR
    subgraph Clients
        A[API-Dog / Swagger UI]
        K[k6 load tests]
    end
    subgraph Docker["docker compose"]
        API["Qaryati API<br/>NestJS · Node 22<br/>/api/v1"]
        DB[("PostgreSQL 16<br/>pg_trgm")]
    end
    N["OpenStreetMap Nominatim<br/>(external geocoding)"]
    A -- HTTPS / JSON --> API
    K -- HTTP --> API
    API -- "TypeORM + native SQL" --> DB
    API -- "HTTPS · timeout · retry · 1 req/s · cache" --> N
```

- **One deployable unit.** A two-stage Dockerfile compiles TypeScript, then
  ships only production dependencies and runs as a non-root user.
  `docker compose up` starts the API with PostgreSQL; the API waits for the
  database health check.
- **Schema only through migrations**, run automatically on startup.
- **Configuration** from environment variables, validated at startup.

## Modules

Each feature lives in `src/modules/<feature>/` and is owned by one team
member. Arrows mean "uses the exported service of".

```mermaid
flowchart TB
    subgraph Rashad
        VIL[village<br/>villages · names · governorates<br/>municipalities · search]
    end
    subgraph Ahmad
        SRC[source<br/>sources · verification rules]
        POP[population<br/>records · history]
        HIS[history<br/>overview · timeline]
        HER[heritage<br/>landmarks · cultural traits]
    end
    subgraph Lina
        AUTH[auth<br/>JWT login · roles · guards]
        USR[users]
        AUD[audit<br/>audit_logs · triggers]
    end
    subgraph Yahya
        GEO[geocoding<br/>Nominatim provider]
        GEOG[geography<br/>geocode · nearby villages]
        ECO[economy<br/>activities · statistics]
        FAC[facilities<br/>facilities · village services]
    end
    VIL --> SRC
    POP --> VIL
    POP --> SRC
    HIS --> VIL
    HIS --> SRC
    HER --> VIL
    HER --> SRC
    AUTH --> USR
    AUD --> AUTH
    GEOG --> GEO
    GEOG --> VIL
    ECO --> VIL
    ECO --> SRC
    FAC --> VIL
    FAC --> SRC
```

Every module also uses `src/common/` (error format, pagination, logging, base
entity). The `auth` module registers its guards globally, so every route is
protected by default without other modules importing them.

### Boundary rules (checked in code review)

- A module uses another module only through its **exported service**. It
  never injects another module's repository or queries its tables.
- Relations between modules' entities are declared by entity **name**
  (`@ManyToOne('Village')`), so no module imports another module's entity
  class. The foreign key still exists in the database.
- Shared code that is not a feature lives in `src/common/`.

These rules kept merge conflicts rare, and a module could later be extracted
into a separate service.

## Layers inside a module

```mermaid
flowchart LR
    C["Controller<br/>routes · Swagger · @Roles"] --> S["Service<br/>business rules · status codes"]
    S --> R["Repository (TypeORM)<br/>or DataSource.query (native SQL)"]
    R --> DB[(PostgreSQL)]
    D["DTOs<br/>class-validator"] -.-> C
```

| Layer | Responsibility |
| --- | --- |
| Controller | HTTP only: route, parameters, status code, Swagger docs, required roles |
| Request DTO | Shape and validation of input; trimming and normalizing |
| Service | Business rules, cross-module checks, mapping database errors to HTTP errors |
| Repository / native SQL | TypeORM for CRUD; native SQL where it is clearer or faster |
| Response DTO | What the client sees, built with `from()` so entities never leak |

Data rules (unique names, valid years, foreign keys) are enforced **in
PostgreSQL as constraints**, and services translate violations: a duplicate
becomes `409`, an unknown referenced id in the body becomes `422`.

## Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant MW as Middleware
    participant G as Guards
    participant P as ValidationPipe
    participant Ctl as Controller
    participant Svc as Service
    participant DB as PostgreSQL
    participant F as Exception filter
    C->>MW: HTTP request
    MW->>MW: reuse x-correlation-id or create one
    MW->>G: next()
    G->>G: verify Bearer token, check @Roles
    G->>P: allowed
    P->>P: reject unknown fields, transform types
    P->>Ctl: typed DTO
    Ctl->>Svc: create(...)
    Svc->>DB: check references, INSERT
    DB-->>Svc: row, or constraint error
    Svc-->>Ctl: response DTO
    Ctl-->>C: 201 + JSON
    G--)F: 401 no or invalid token / 403 role not allowed
    P--)F: 400 validation error
    Svc--)F: 404 / 409 / 422
    F-->>C: { error: { code, message, details?, path, timestamp, correlationId } }
```

- **Tracing:** the correlation id is in the response header, every log line,
  every error body and the audit log.
- **Logging:** one line per request (method, path, status, duration,
  correlation id). Bodies and headers are never logged, so passwords and
  tokens stay out of the logs.
- **Errors:** details of `500` errors are logged but never returned to the
  client.

## Native SQL

Used where a query is clearer or faster in SQL:

| Query | Why SQL |
| --- | --- |
| Village search | Ranking across three name columns with trigram similarity; Arabic letter folding (أ/إ/آ/ا, ة/ه, ى/ي) done in SQL so it can be indexed |
| Population history | Window function `LAG` to compare each year with the previous one |
| Nearby villages | Haversine distance computed in the database |

Full description: [docs/architecture.md](https://github.com/qaryati-Org/qaryati/blob/main/docs/architecture.md).
