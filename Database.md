# Database

PostgreSQL 16 with 16 application tables, built only through versioned
migrations (TypeORM `synchronize` is off). Data rules live in the database as
constraints, so they hold no matter which code path writes the data.

## Entity relationship diagram

The village is the centre of the schema. Every fact about a village is its
own record that points to the village, to the source it came from, and to the
user who reviewed it. `created_at` / `updated_at` columns are omitted below.

```mermaid
erDiagram
    governorates {
        uuid id PK
        varchar(100) name_ar
        varchar(100) name_en
    }

    municipalities {
        uuid id PK
        varchar(150) name_ar
        varchar(150) name_en
        municipality_type type
        uuid governorate_id FK
    }

    villages {
        uuid id PK
        varchar(150) name_ar
        varchar(150) name_en
        uuid governorate_id FK
        uuid municipality_id FK
        text name_origin
        float8 latitude
        float8 longitude
        text location_description
        integer elevation_m
        float8 area_km2
    }

    village_names {
        uuid id PK
        uuid village_id FK
        varchar(150) name
        village_name_type type
        varchar(2) language
        varchar(100) period
        text note
        uuid source_id FK
    }

    sources {
        uuid id PK
        varchar(255) title
        source_type type
        varchar(255) author
        text url
        integer year
    }

    users {
        uuid id PK
        varchar(255) email
        varchar(255) password_hash
        varchar(100) display_name
        user_role role
        boolean is_active
    }

    economic_activities {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        varchar(150) name
        economic_activity_category category
        text description
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    economic_statistics {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        varchar(100) indicator
        numeric(18,4) value
        varchar(50) unit
        integer reference_year
        economic_statistic_period_type period_type
        integer period_number
        text description
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    facilities {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        varchar(150) name
        facility_type type
        text description
        text address
        float8 latitude
        float8 longitude
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    village_services {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        village_service_type service_type
        service_availability availability
        varchar(100) coverage
        varchar(100) quality
        text description
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    refresh_tokens {
        uuid id PK
        uuid user_id FK
        char(64) token_hash
        uuid family_id
        timestamptz expires_at
        timestamptz revoked_at
    }

    audit_logs {
        uuid id PK
        varchar(63) table_name
        uuid record_id
        audit_action action
        uuid actor_id
        varchar(64) correlation_id
        jsonb old_data
        jsonb new_data
        text[] changed_columns
    }

    population_records {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        integer value
        integer reference_year
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    history_records {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        history_record_type type
        varchar(255) title
        text description
        integer start_year
        integer end_year
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    landmarks {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        varchar(255) name
        landmark_type type
        text description
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    cultural_traits {
        uuid id PK
        uuid village_id FK
        uuid source_id FK
        cultural_trait_type type
        varchar(255) name
        text description
        verification_status status
        timestamptz reviewed_at
        uuid reviewed_by_id FK
        text review_note
    }

    villages ||--o{ economic_activities : has
    villages ||--o{ economic_statistics : has
    villages ||--o{ facilities : has
    villages ||--o{ village_services : has
    sources ||--o{ economic_activities : supports
    sources ||--o{ economic_statistics : supports
    sources ||--o{ facilities : supports
    sources ||--o{ village_services : supports
    users o|--o{ economic_activities : reviews
    users o|--o{ economic_statistics : reviews
    users o|--o{ facilities : reviews
    users o|--o{ village_services : reviews
    users ||--o{ refresh_tokens : owns
    governorates ||--o{ municipalities : governs
    governorates ||--o{ villages : governs
    municipalities o|--o{ villages : groups
    villages ||--o{ village_names : has
    villages ||--o{ population_records : has
    villages ||--o{ history_records : has
    villages ||--o{ landmarks : has
    villages ||--o{ cultural_traits : has
    sources o|--o{ village_names : documents
    sources ||--o{ population_records : supports
    sources ||--o{ history_records : supports
    sources ||--o{ landmarks : supports
    sources ||--o{ cultural_traits : supports
    users o|--o{ population_records : reviews
    users o|--o{ history_records : reviews
    users o|--o{ landmarks : reviews
    users o|--o{ cultural_traits : reviews
```

## Tables

| Table | Purpose |
| --- | --- |
| `governorates` | The 16 Palestinian governorates |
| `municipalities` | Municipalities and village councils |
| `villages` | Village identity and location: names, name origin, governorate, municipality, coordinates, location description, elevation, area |
| `village_names` | Alternative spellings, transliterations, former and historical names |
| `sources` | Books, reports, websites and other references |
| `population_records` | Population per year, with source |
| `history_records` | One overview per village and dated events |
| `landmarks` | Heritage sites, springs, religious sites and other landmarks |
| `cultural_traits` | Crafts, foods, agricultural practices and traditions |
| `economic_activities` | Crops, crafts and industries |
| `economic_statistics` | Economic indicators by year, quarter or month |
| `facilities` | Schools, clinics, libraries, parks and similar |
| `village_services` | Water, electricity, sewage, waste collection, internet, public transport |
| `users` | Accounts and roles |
| `refresh_tokens` | Hashed refresh tokens for login sessions |
| `audit_logs` | Every insert, update and delete, written by triggers |

Every fact table (population, history, landmarks, cultural traits, economic
activities and statistics, facilities, village services) carries the same
verification fields: `status` (`PENDING`, `VERIFIED`, `REJECTED`),
`reviewed_by_id`, `reviewed_at` and `review_note`, plus a required
`source_id`.

## Important constraints

- **Uniqueness:** governorate names; villages by `(governorate_id, name_ar)`;
  alternative names per village; user emails (lowercase).
- **Consistent administration:** a composite foreign key
  `(municipality_id, governorate_id)` forces a village's municipality to
  belong to the same governorate.
- **Valid values:** population is never negative; years are between 1 and
  2100; coordinates are both set and in range, or both empty; elevation is
  between −500 and 2000 m; land area is positive; a history event's
  `start_year` is not after its `end_year`.
- **One trusted value:** partial unique indexes allow at most one `VERIFIED`
  population record per village and year, one verified statistic per
  indicator and period, and one history overview per village. Pending and
  rejected records may still disagree; that is how conflicts are kept.
- **Safe deletes:** foreign keys use `ON DELETE RESTRICT`, except a village's
  alternative names and a user's refresh tokens, which are removed with their
  parent.

## Indexes

- **GIN trigram indexes** (`pg_trgm`) on normalized village names and
  alternative names power fuzzy, ranked search
  ([Performance](Performance)).
- B-tree indexes on foreign keys and on the filters used by list endpoints,
  such as `(village_id, status, name)` for heritage lists.

## Migrations

- Every schema change is a timestamp-named migration in
  `src/database/migrations/`; migrations run automatically when the API
  starts, so laptops, CI and Docker always have the same schema.
- A merged migration is never edited; changes come as a new migration.
- Constraint and index names are written explicitly in both the migration and
  the entity, so TypeORM never sees false differences.

Full details: [docs/erd.md](https://github.com/qaryati-Org/qaryati/blob/main/docs/erd.md).
