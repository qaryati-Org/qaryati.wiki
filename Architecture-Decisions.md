# Architecture Decisions

We recorded the important decisions as Architecture Decision Records (ADRs).
Each one states the context, the decision, the alternatives we rejected and
the consequences. The full texts are in
[docs/adr](https://github.com/qaryati-Org/qaryati/tree/main/docs/adr).

## ADR-001: Modular monolith

**Decision:** one NestJS application and one PostgreSQL database, with one
module per feature. Modules talk only through exported services; TypeORM for
entities and migrations, native SQL where it is clearer or faster.

| Alternative | Why not |
| --- | --- |
| Microservices | Network calls, distributed transactions and deployment overhead with no benefit at this scale |
| Classic layered monolith (`controllers/`, `services/` at the top) | Every feature touches every folder, so four developers would edit the same directories |
| Prisma instead of TypeORM | TypeORM's raw-query support is simpler to use alongside the ORM |

**Consequences:** each member owns a folder, so merge conflicts were rare; one
transaction scope keeps multi-step operations consistent; boundaries depend
on code review discipline.
[Full ADR](https://github.com/qaryati-Org/qaryati/blob/main/docs/adr/001-modular-monolith.md)

## ADR-002: Authentication and token strategy

**Decision:** argon2id passwords (12 to 128 characters, no complexity rules,
following NIST SP 800-63B); stateless JWT access tokens (HS256, 15 minutes);
opaque refresh tokens (256 bits, 7 days) stored only as SHA-256 hashes,
single use with rotation and reuse detection; per-IP rate limiting on login
and registration.

**Why:** short access tokens limit the damage of a leaked token without a
database lookup on every request; hashed, rotating refresh tokens make a
database leak or a stolen token useless.
[Full ADR](https://github.com/qaryati-Org/qaryati/blob/main/docs/adr/002-auth-and-token-strategy.md)

## ADR-003: Conflict handling and data provenance

**Decision:** facts reference a shared `sources` table; records go through
`PENDING → VERIFIED / REJECTED`; claims from different sources are kept as
separate records instead of overwriting each other; at most one `VERIFIED`
population figure per village and year; a conflicts endpoint lists
disagreements for reviewers.

**Why:** historical and demographic data disagree between references; the
system must keep the evidence and let a person decide, with a record of who
decided.
[Full ADR](https://github.com/qaryati-Org/qaryati/blob/main/docs/adr/003-conflict-handling-and-provenance.md)

## ADR-004: Geocoding caching strategy

**Decision:** an in-memory cache for successful geocoding results: 24 hours,
1,000 entries, oldest removed first, keys normalized (trimmed, single spaces,
lowercase); empty results and failures are not cached.

| Alternative | Why not |
| --- | --- |
| No cache | More calls to a rate-limited free service and slower responses |
| Redis | Extra infrastructure; a shared cache is not needed with one API instance |

[Full ADR](https://github.com/qaryati-Org/qaryati/blob/main/docs/adr/004-geocoding-caching-strategy.md)

## ADR-005: Audit log with database triggers

**Decision:** a PostgreSQL trigger `audit_log_row()` records every insert,
update and delete on audited tables; before each write the API sets the
current user and correlation id on the database connection with
`set_config`, and the trigger reads them.

| Alternative | Why not |
| --- | --- |
| TypeORM entity subscribers only | Miss bulk `update(where)`, `delete(where)` and raw SQL writes |
| An audit call in every service | A forgotten call in one write path silently loses history |
| An HTTP interceptor logging write requests | Knows the user, but not the values before and after or which rows changed |
| Triggers with `SET LOCAL` per transaction | Most writes do not run in a transaction, so every write request would need wrapping |

**Consequences:** no write path can skip the audit; measured cost about 16%
higher p95 on writes ([Performance](Performance#cost-of-the-audit-log)).
[Full ADR](https://github.com/qaryati-Org/qaryati/blob/main/docs/adr/005-audit-log-with-database-triggers.md)
