# API Guide

All 84 endpoints are documented with request and response schemas, auth and
error examples on the public API-Dog site:
**[5r4b2l6mhx.apidog.io](https://5r4b2l6mhx.apidog.io)**.

## Conventions

- **Versioning:** every endpoint is under `/api/v1/...`.
- **Resources:** plural nouns and nesting for owned data, e.g.
  `/villages/{villageId}/population-records/{id}`.
- **Methods:** `GET` reads, `POST` creates (`201`), `PATCH` updates (`200`),
  `DELETE` removes (`204`); `POST .../verify` and `POST .../reject` change a
  record's review status.
- **Lists:** `page`, `limit` (max 100), `sort`, `order`, plus filters per
  resource. Every list returns `{ "data": [...], "meta": { "page", "limit",
  "total", "totalPages" } }`.
- **Validation:** unknown fields and invalid values are rejected with `400`
  and a list of field errors; nothing is silently dropped.
- **Tracing:** send `x-correlation-id` to trace a request; it is echoed in the
  response header, the logs and error bodies.

## Status codes

| Code | Meaning |
| --- | --- |
| `200` / `201` / `204` | Success |
| `400` | Validation error (field details in `error.details`) |
| `401` | No access token, or an invalid or expired one |
| `403` | Valid token, but the role is not allowed |
| `404` | The id in the URL does not exist |
| `409` | Conflict with existing data (duplicate, already verified, already geocoded) |
| `422` | An id in the request body does not exist, or the request cannot be processed |
| `429` | Too many login or registration attempts |
| `502` / `503` | The external geocoding service failed or is unavailable |

## Error format

Every error, from any endpoint, has the same shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      { "field": "page", "messages": ["page must not be less than 1"] }
    ],
    "path": "/api/v1/villages?page=0",
    "timestamp": "2026-10-27T12:08:16.885Z",
    "correlationId": "88c9b01e-..."
  }
}
```

## Authentication flow

1. `POST /api/v1/auth/register` creates a `VIEWER` account, or
   `POST /api/v1/auth/login` with email and password.
2. Both return an `accessToken` (15 minutes) and a `refreshToken` (7 days).
3. Send `Authorization: Bearer <accessToken>` to protected endpoints.
4. `POST /api/v1/auth/refresh` exchanges a refresh token for a new pair; each
   refresh token works once.
5. `POST /api/v1/auth/logout` revokes the login.

Roles and rules: [Security and Audit](Security-and-Audit).

## Endpoints

"Token" means the endpoint needs `Authorization: Bearer <accessToken>` and a
suitable role. Public list endpoints for verifiable records return `VERIFIED`
records; sending an editor's, verifier's or admin's token there also allows
filtering by `PENDING` or `REJECTED`.


### Health (1)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/health` | Liveness and database connectivity check | Public |

### Villages (9)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/villages` | List villages with search, filter, sort, paging | Public |
| `POST` | `/api/v1/villages` | Create a village | Token |
| `GET` | `/api/v1/villages/search` | Search villages by Arabic, English and alternative names, ranked by relevance | Public |
| `GET` | `/api/v1/villages/{id}` | Get one village by id | Public |
| `PATCH` | `/api/v1/villages/{id}` | Update a village | Token |
| `DELETE` | `/api/v1/villages/{id}` | Delete a village that has no related records | Token |
| `GET` | `/api/v1/villages/{villageId}/names` | List alternative spellings, transliterations and historical names | Public |
| `POST` | `/api/v1/villages/{villageId}/names` | Add another name to a village | Token |
| `DELETE` | `/api/v1/villages/{villageId}/names/{nameId}` | Remove a name from a village | Token |

### Governorates (1)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/governorates` | List all Palestinian governorates | Public |

### Municipalities (2)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/municipalities` | List municipalities and village councils with filters | Public |
| `GET` | `/api/v1/municipalities/{id}` | Get one municipality or village council by id | Public |

### Sources (5)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/sources` | List sources with optional filters and pagination | Public |
| `POST` | `/api/v1/sources` | Create a source | Token |
| `GET` | `/api/v1/sources/{id}` | Get a source by ID | Public |
| `PATCH` | `/api/v1/sources/{id}` | Update a source | Token |
| `DELETE` | `/api/v1/sources/{id}` | Delete an unreferenced source | Token |

### Population (9)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{villageId}/population-records` | List population records for a village | Public |
| `POST` | `/api/v1/villages/{villageId}/population-records` | Create a population record | Token |
| `GET` | `/api/v1/villages/{villageId}/population-records/{id}` | Get a population record by ID for a village | Public |
| `PATCH` | `/api/v1/villages/{villageId}/population-records/{id}` | Update a population record | Token |
| `DELETE` | `/api/v1/villages/{villageId}/population-records/{id}` | Delete a population record | Token |
| `POST` | `/api/v1/villages/{villageId}/population-records/{id}/verify` | Verify a population record | Token |
| `POST` | `/api/v1/villages/{villageId}/population-records/{id}/reject` | Reject a population record | Token |
| `GET` | `/api/v1/villages/{villageId}/population-history` | Get verified population history for a village | Public |
| `GET` | `/api/v1/villages/{villageId}/population-conflicts` | List conflicting population records for a village | Public |

### History (7)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{villageId}/history` | List history records for a village | Public |
| `POST` | `/api/v1/villages/{villageId}/history` | Create a history record | Token |
| `GET` | `/api/v1/villages/{villageId}/history/{id}` | Get a verified history record | Public |
| `PATCH` | `/api/v1/villages/{villageId}/history/{id}` | Update a pending history record | Token |
| `DELETE` | `/api/v1/villages/{villageId}/history/{id}` | Delete a pending or rejected history record | Token |
| `POST` | `/api/v1/villages/{villageId}/history/{id}/verify` | Verify a history record | Token |
| `POST` | `/api/v1/villages/{villageId}/history/{id}/reject` | Reject a history record | Token |

### Landmarks (7)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{villageId}/landmarks` | List landmarks for a village | Public |
| `POST` | `/api/v1/villages/{villageId}/landmarks` | Create a landmark | Token |
| `GET` | `/api/v1/villages/{villageId}/landmarks/{id}` | Get a verified landmark | Public |
| `PATCH` | `/api/v1/villages/{villageId}/landmarks/{id}` | Update a pending landmark | Token |
| `DELETE` | `/api/v1/villages/{villageId}/landmarks/{id}` | Delete a pending or rejected landmark | Token |
| `POST` | `/api/v1/villages/{villageId}/landmarks/{id}/verify` | Verify a landmark | Token |
| `POST` | `/api/v1/villages/{villageId}/landmarks/{id}/reject` | Reject a landmark | Token |

### Cultural-traits (7)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{villageId}/cultural-traits` | List cultural traits for a village | Public |
| `POST` | `/api/v1/villages/{villageId}/cultural-traits` | Create a cultural trait | Token |
| `GET` | `/api/v1/villages/{villageId}/cultural-traits/{id}` | Get a verified cultural trait | Public |
| `PATCH` | `/api/v1/villages/{villageId}/cultural-traits/{id}` | Update a pending cultural trait | Token |
| `DELETE` | `/api/v1/villages/{villageId}/cultural-traits/{id}` | Delete a pending or rejected cultural trait | Token |
| `POST` | `/api/v1/villages/{villageId}/cultural-traits/{id}/verify` | Verify a cultural trait | Token |
| `POST` | `/api/v1/villages/{villageId}/cultural-traits/{id}/reject` | Reject a cultural trait | Token |

### Economic activities (7)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/economic-activities` | List economic activities | Public |
| `POST` | `/api/v1/economic-activities` | Create an economic activity | Token |
| `GET` | `/api/v1/economic-activities/{id}` | Get an economic activity by ID | Public |
| `PATCH` | `/api/v1/economic-activities/{id}` | Update a pending economic activity | Token |
| `DELETE` | `/api/v1/economic-activities/{id}` | Delete a pending or rejected economic activity | Token |
| `POST` | `/api/v1/economic-activities/{id}/verify` | Verify an economic activity | Token |
| `POST` | `/api/v1/economic-activities/{id}/reject` | Reject an economic activity | Token |

### Economic statistics (7)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/economic-statistics` | List economic statistics | Public |
| `POST` | `/api/v1/economic-statistics` | Create an economic statistic | Token |
| `GET` | `/api/v1/economic-statistics/{id}` | Get an economic statistic by ID | Public |
| `PATCH` | `/api/v1/economic-statistics/{id}` | Update a pending economic statistic | Token |
| `DELETE` | `/api/v1/economic-statistics/{id}` | Delete a pending or rejected economic statistic | Token |
| `POST` | `/api/v1/economic-statistics/{id}/verify` | Verify an economic statistic | Token |
| `POST` | `/api/v1/economic-statistics/{id}/reject` | Reject an economic statistic | Token |

### Facilities (7)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{villageId}/facilities` | List facilities for a village | Public |
| `POST` | `/api/v1/villages/{villageId}/facilities` | Create a facility | Token |
| `GET` | `/api/v1/villages/{villageId}/facilities/{id}` | Get a facility by ID | Public |
| `PATCH` | `/api/v1/villages/{villageId}/facilities/{id}` | Update a pending facility | Token |
| `DELETE` | `/api/v1/villages/{villageId}/facilities/{id}` | Delete a pending or rejected facility | Token |
| `POST` | `/api/v1/villages/{villageId}/facilities/{id}/verify` | Verify a facility | Token |
| `POST` | `/api/v1/villages/{villageId}/facilities/{id}/reject` | Reject a facility | Token |

### Village services (7)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/villages/{villageId}/services` | List village services for a village | Public |
| `POST` | `/api/v1/villages/{villageId}/services` | Create a village service | Token |
| `GET` | `/api/v1/villages/{villageId}/services/{id}` | Get a village service by ID | Public |
| `PATCH` | `/api/v1/villages/{villageId}/services/{id}` | Update a pending village service | Token |
| `DELETE` | `/api/v1/villages/{villageId}/services/{id}` | Delete a pending or rejected village service | Token |
| `POST` | `/api/v1/villages/{villageId}/services/{id}/verify` | Verify a village service | Token |
| `POST` | `/api/v1/villages/{villageId}/services/{id}/reject` | Reject a village service | Token |

### Geography (2)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `POST` | `/api/v1/geography/villages/{id}/geocode` | Geocode a village and save its coordinates | Token |
| `GET` | `/api/v1/geography/villages/{id}/nearby` | Find villages within a radius of a reference village | Public |

### Auth (5)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `POST` | `/api/v1/auth/register` | Create an account (always role VIEWER) | Public |
| `POST` | `/api/v1/auth/login` | Log in and get an access + refresh token | Public |
| `POST` | `/api/v1/auth/refresh` | Exchange a refresh token for new tokens | Public |
| `POST` | `/api/v1/auth/logout` | Revoke the refresh tokens of this login | Public |
| `GET` | `/api/v1/auth/me` | The user the access token belongs to | Token |

### Audit (1)

| Method | Path | Description | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/v1/audit-logs` | Who changed what and when (ADMIN only) | Token |
