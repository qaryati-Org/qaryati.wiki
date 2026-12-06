# Data Quality and Provenance

Historical, demographic and geographic information about villages comes from
different references that sometimes disagree. Qaryati treats data quality as
part of the domain: every fact cites its source, is reviewed before it is
trusted, and is never silently overwritten.

## Sources

`sources` holds the references: a title and type, with optional author, URL
and year. Population, history, landmarks, cultural traits, economic
activities and statistics, facilities and village services **require** a
`sourceId`; alternative village names may cite one. A source that is still
referenced cannot be deleted (`ON DELETE RESTRICT`). Responses include the
source, so a reader always sees where a fact came from.

## Verification workflow

```mermaid
stateDiagram-v2
    [*] --> PENDING: EDITOR creates
    PENDING --> VERIFIED: VERIFIER verifies
    PENDING --> REJECTED: VERIFIER rejects (with note)
    VERIFIED --> REJECTED: VERIFIER rejects later
    REJECTED --> [*]
```

- New records start as `PENDING`. The reviewer, time and review note are
  stored on the record.
- `REJECTED` is final. An invalid transition returns `409 Conflict`.
- Only `PENDING` records can be edited. A `VERIFIED` record cannot be deleted;
  `PENDING` and `REJECTED` ones can.
- Landmark and cultural trait updates check the expected status in the same
  database statement, so two reviewers acting at once cannot both succeed.
- Public lists and details show `VERIFIED` records. Editors, verifiers and
  admins can filter by `PENDING` or `REJECTED` with a token.

## Conflicting data

When two sources disagree, both records are kept as separate rows. Nothing
is overwritten.

- The database allows **at most one `VERIFIED` population figure per village
  and year** (a partial unique index). The public population history therefore
  shows one trusted number per year.
- `GET /api/v1/villages/{villageId}/population-conflicts` (editors, verifiers,
  admins) lists every year where records hold different values, with their
  statuses and sources, so a verifier can decide.
- The same rule protects economic statistics (one verified value per
  indicator and period) and history (one overview per village).
- The system does not pick a "correct" value automatically; that is a
  reviewer's decision, recorded with their name.

## Incomplete data

Optional fields (English name, name origin, coordinates, elevation, area,
source author and year) are nullable instead of filled with guesses. When
they are set, database constraints check them: coordinates in range and
both-or-neither, elevation between −500 and 2000 m, positive area, years
between 1 and 2100.

## Change history

Every change is recorded by database triggers in the audit log, with the user
and request that made it: see [Security and Audit](Security-and-Audit#audit-log).

Decision: [ADR-003](Architecture-Decisions#adr-003-conflict-handling-and-data-provenance).
