# External API: Nominatim geocoding

Qaryati uses **OpenStreetMap Nominatim** to fill in a village's coordinates
from its name and governorate. The integration is built to survive a slow or
failing service: it never hangs the API and never saves bad data.

## How it is used

`POST /api/v1/geography/villages/{id}/geocode` (EDITOR or ADMIN):

1. The API builds the address `<village name>, <governorate>, Palestine`.
2. It asks Nominatim `GET /search` with `format=jsonv2`, `limit=5` and
   `countrycodes=ps` (Palestine only).
3. It saves the first valid coordinates on the village, only if the village
   has none yet (a conditional update, so two editors cannot overwrite each
   other).

The coordinates then power `GET /api/v1/geography/villages/{id}/nearby?radius=10`,
which finds villages within a distance in kilometres using a distance
calculation in SQL.

## Isolation behind an interface

```mermaid
flowchart LR
    G[GeographyService] --> I["GeocodingProvider<br/>(interface, GEOCODING_PROVIDER token)"]
    I -.implemented by.-> N[NominatimGeocodingProvider]
    N --> C[GeocodingCacheService]
    N --> R[GeocodingRetryService<br/>+ NominatimRetryPolicy]
    R --> H["FetchHttpClient<br/>timeout · rate limiter"]
    H --> X[(Nominatim)]
```

The geography module depends only on the `GeocodingProvider` interface.
Replacing Nominatim with another provider means one new class and one changed
binding in `GeocodingModule`; nothing else changes. The geocoding module has
no controller and no database table.

## Reliability

| Concern | What we did | Default |
| --- | --- | --- |
| Timeout | Each attempt is aborted with `AbortSignal.timeout` | 3 s (`GEOCODING_TIMEOUT_MS`) |
| Retry | Network errors and HTTP 500, 502, 503, 504 are retried with exponential backoff | 2 retries: wait 1 s, then 2 s (`GEOCODING_MAX_RETRIES`) |
| Server rate limit (429) | Retried only when `Retry-After` is 10 s or less (seconds or HTTP date) | — |
| Our rate limit | Requests are queued so at least 1 s passes between them, as Nominatim's usage policy requires | 1 request per second |
| Cache | Successful results cached by a normalized key (trimmed, single spaces, lowercase); empty results and failures are not cached | 24 h, 1,000 entries, oldest removed first |
| Identification | A `User-Agent` with a contact address is required at startup, as the usage policy asks | `GEOCODING_USER_AGENT` |

The cache is in memory and per process. We chose it over Redis because one
API instance does not need a shared cache; Redis is the next step if the API
is scaled horizontally ([ADR-004](Architecture-Decisions#adr-004-geocoding-caching-strategy)).

## Failure handling

| Situation | API response |
| --- | --- |
| Village does not exist | `404`, Nominatim not called |
| Village already has coordinates | `409`, Nominatim not called |
| Nominatim finds no match | `422`, coordinates unchanged |
| Timeout or network failure after all retries | `503 Service Unavailable` |
| `429` with a long or exhausted `Retry-After` | `503 Service Unavailable` |
| Invalid response or out-of-range coordinates | `502 Bad Gateway`, nothing saved |
| Other upstream failures, including exhausted 5xx | `502 Bad Gateway` |

All errors use the standard API error format. Retries and failures are
logged as warnings.

## Testing

The tests never call the real Nominatim. Unit tests cover the request format,
the response parser, the retry policy and backoff, `Retry-After` handling,
the rate limiter and the cache. The end-to-end geography tests run against a
real PostgreSQL with a mock provider.

Full details: [docs/geocoding.md](https://github.com/qaryati-Org/qaryati/blob/main/docs/geocoding.md).
