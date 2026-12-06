# Security and Audit

## Roles

| Role | Can do |
| --- | --- |
| Anonymous or `VIEWER` | Read every public `GET` endpoint |
| `EDITOR` | Create and update records; new records start as `PENDING` |
| `VERIFIER` | Verify or reject records |
| `ADMIN` | Everything above, plus delete records and read the audit log |

| Endpoint kind | Required role |
| --- | --- |
| `GET` (lists, details, history, search) | None, public |
| `POST` / `PATCH` (create, update) | `EDITOR` or `ADMIN` |
| `DELETE` | `ADMIN` (deleting a village's alternative name: `EDITOR` or `ADMIN`) |
| `POST .../verify`, `POST .../reject` | `VERIFIER` or `ADMIN` |
| `GET /audit-logs` | `ADMIN` |

Roles are not hierarchical: each endpoint lists every role it allows, for
example `@Roles(Role.EDITOR, Role.ADMIN)`. Two global guards enforce this:
no or invalid token returns `401`, a role that is not listed returns `403`.
Public sign-up always creates a `VIEWER`; other roles are given by an admin.
The first admin is created at startup from `ADMIN_EMAIL` and
`ADMIN_PASSWORD`.

## Authentication

| Part | Decision |
| --- | --- |
| Passwords | argon2id (64 MiB memory, 3 passes); 12 to 128 characters; the hash is never selected by default or returned |
| Access token | JWT, HS256 only, 15 minutes; claims `sub`, `email`, `role`; checked without a database lookup |
| Refresh token | Random 256-bit token, 7 days, stored only as a SHA-256 hash |
| Rotation | Each refresh token works once; `POST /auth/refresh` returns a new pair. Reusing an old token revokes the whole login |
| Logout | `POST /auth/logout` revokes the login's refresh tokens |

## Security measures

- **Account enumeration:** the same `401 Invalid email or password` for an
  unknown email, a wrong password and a deactivated account. An unknown email
  is checked against a dummy hash, so response time does not reveal which
  emails exist.
- **Brute force:** login and registration are rate limited per IP (5 requests
  per 60 seconds by default), returning `429`.
- **Privilege escalation:** unknown body fields such as `role` or
  `reviewedById` are rejected with `400`; the reviewer of a record is always
  the token's user.
- **CORS:** off by default; only origins listed in `CORS_ORIGINS` may call the
  API from a browser.
- **Secrets:** only in environment variables, validated at startup; only
  `.env.example` is in Git. In production `JWT_ACCESS_SECRET` is required.
- **Logs:** request bodies and headers are never logged; `500` error details
  are logged but never returned to the client.

## Audit log

Every insert, update and delete of village data and users is recorded in
`audit_logs`:

| Column | Meaning |
| --- | --- |
| `table_name`, `record_id` | Which record changed |
| `action` | `INSERT`, `UPDATE` or `DELETE` |
| `actor_id` | The user who made the change (empty for system writes) |
| `correlation_id` | The request that made it |
| `old_data`, `new_data` | The row before and after (password hashes removed) |
| `changed_columns` | Which columns changed |
| `created_at` | When |

How it works:

1. A PostgreSQL trigger `audit_log_row()` runs after every insert, update and
   delete on each audited table. Because it lives in the database, it also
   records writes made with raw SQL or bulk `update(where)` calls.
2. Before each write, the API tells PostgreSQL who is writing:
   `set_config('qaryati.actor_id', ...)` and
   `set_config('qaryati.correlation_id', ...)` run on the same connection, and
   the trigger reads both. The values are overwritten before every write, so
   a pooled connection never carries an earlier user into another request.
3. Admins read the log with `GET /api/v1/audit-logs`, filtered by table,
   record, user, action and time, newest first.

Audited: villages, alternative names, sources, population, history,
landmarks, cultural traits, economic activities and statistics, facilities,
village services and users. Not audited: refresh tokens, the audit log
itself, and the governorate and municipality reference data.

The measured cost of the triggers is in [Performance](Performance#cost-of-the-audit-log).
Decisions: [ADR-002](Architecture-Decisions#adr-002-authentication-and-token-strategy)
and [ADR-005](Architecture-Decisions#adr-005-audit-log-with-database-triggers).
