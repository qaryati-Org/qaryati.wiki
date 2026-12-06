# Performance

We load-tested the API with **k6** and changed the system only where a
measurement showed a bottleneck. Every result below compares the same data
before and after one change.

| Scenario | Script | Change | Result |
| --- | --- | --- | --- |
| Read-heavy: village search | `k6/search-read-heavy.js` | Trigram indexes | p95 470 ms → 21.8 ms (22× faster) |
| Write: authenticated creates and updates | `k6/authenticated-write.js` | Cheaper existence checks | p95 170 ms → 147 ms, +9% throughput |
| Read-heavy: heritage lists | `k6/heritage-read-heavy.js` | Composite indexes | p95 19.2 ms → 11.6 ms (one run) |
| Cost of the audit log | `k6/authenticated-write.js` | Audit triggers on vs off | p95 +16%, throughput −15% |

## Test data

`npm run seed:perf` creates 50,000 synthetic villages (English names start
with `PERF `), generated the same way on every run, so before and after
measurements use identical data. It refuses to run in production. Tests ran
with 50 virtual users against the production build.

## Village search (read-heavy)

`GET /api/v1/villages/search?q=...&limit=20`, 50 users, 50,000 villages.

**Bottleneck:** search matches `normalized(name) LIKE '%text%'` over Arabic,
English and alternative names. A pattern that starts with `%` cannot use a
normal index, and `EXPLAIN ANALYZE` showed three sequential scans of about
50,000 rows each on every request.

**Change:** GIN trigram indexes (`pg_trgm`) on the normalized names, used by
the same ranked SQL query.

| | Before | After | Change |
| --- | ---: | ---: | ---: |
| Requests per second | 78.8 | 205.2 | 2.6× more |
| Average response time | 355 ms | 11.6 ms | 31× faster |
| Median (p50) | 376 ms | 1.7 ms | 220× faster |
| p95 | 470 ms | 21.8 ms | 22× faster |
| p99 | 644 ms | 240.5 ms | 2.7× faster |
| Failed requests | 0% | 0% | |

| Search type (share of requests) | Before p95 | After p95 |
| --- | ---: | ---: |
| Exact name, e.g. `برقة` (30%) | 450 ms | 4.2 ms |
| Start of a name (30%) | 448 ms | 5.2 ms |
| Middle of a name (20%) | 451 ms | 7.1 ms |
| Very broad, e.g. `دير` (10%) | 669 ms | 251.9 ms |
| No match (10%) | 443 ms | 1.9 ms |

Very broad queries stay slower because they match thousands of names that
must all be ranked. After the change the API was no longer the limit: the
test's own pauses capped it at about 240 requests per second.

## Authenticated writes

50 editors creating sources and landmarks and updating landmarks, plus 2
logins per second. Median of three runs each.

**Bottleneck:** writes loaded the whole village with its joins only to check
that it exists.

**Change:** `VillageService.ensureExists()` runs one indexed query instead.

| | Before | After | Change |
| --- | ---: | ---: | ---: |
| Requests per second | 286.0 | 311.0 | +8.7% |
| Average response time | 85.6 ms | 73.5 ms | −14% |
| p95 | 170.3 ms | 146.9 ms | −14% |
| p99 | 208.3 ms | 179.7 ms | −14% |
| Failed requests | 0% | 0% | |
| API CPU per 100 requests/s | 0.55 cores | 0.48 cores | −13% |

`POST /sources` has no village check and did not change, which confirms the
gain came from this change.

## Heritage lists

Public landmark and cultural trait lists, 50 users, 20,000 verified records,
with and without four composite indexes on `(village_id, status, ...)`:
p95 fell from 19.2 ms to 11.6 ms and throughput rose 1.5%. This is a single
run per side, so we report it as an observation, not a proven improvement.

## Cost of the audit log

The same write test with the audit triggers on and off, median of three runs:

| | Without audit | With audit | Change |
| --- | ---: | ---: | ---: |
| Requests per second | 298.0 | 253.1 | −15% |
| p95 | 188.0 ms | 219.0 ms | +16% |
| Failed requests | 0% | 0% | |

We accepted this cost: a complete, tamper-resistant change history is a
requirement, and the API still handles about 250 requests per second with 50
concurrent editors.

## Running the tests

```bash
npm run seed:perf
npm run build && node dist/main
k6 run k6/search-read-heavy.js
k6 run -e ADMIN_EMAIL=... -e ADMIN_PASSWORD=... k6/authenticated-write.js
```

The write test needs a high `AUTH_RATE_LIMIT`, because all virtual users share
one IP. Full reports:
[docs/performance](https://github.com/qaryati-Org/qaryati/tree/main/docs/performance).
