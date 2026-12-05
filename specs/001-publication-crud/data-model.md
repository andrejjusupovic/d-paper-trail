# Data Model: Publication CRUD

Phase 1 of [plan.md](plan.md). Decisions behind this model: [research.md](research.md) R1–R5,
R9. Created by Flyway `V1__create_schema.sql`; JPA only validates it.

```mermaid
erDiagram
    publication ||--|{ author : "has (ordered)"
    publication ||--o{ publication_keyword : ""
    keyword ||--o{ publication_keyword : ""

    publication {
        bigserial id PK
        varchar title "NOT NULL, ≤500"
        varchar abstract_text "≤10000"
        varchar doi "UNIQUE, lowercase"
        smallint publication_year "NOT NULL, ≥1900"
        varchar journal_name "≤500"
        varchar source "MANUAL | CROSSREF"
        timestamptz created_at
        timestamptz updated_at
        bigint version "starts at 0"
    }
    author {
        bigserial id PK
        bigint publication_id FK
        smallint author_order "0-based"
        varchar name "NOT NULL, ≤300"
        varchar orcid "≤50"
    }
    keyword {
        bigserial id PK
        varchar value "UNIQUE, lowercase, ≤200"
    }
    publication_keyword {
        bigint publication_id PK, FK
        bigint keyword_id PK, FK
    }
```

## Tables

### `publication`

| Column | Type | Rules | Requirement |
|---|---|---|---|
| `id` | `BIGSERIAL` PK | generated | FR-001 |
| `title` | `VARCHAR(500) NOT NULL` | | FR-001 |
| `abstract_text` | `VARCHAR(10000)` | | FR-001 |
| `doi` | `VARCHAR(255)` | `UNIQUE`; `CHECK (doi = lower(doi))` | NFR-001 |
| `publication_year` | `SMALLINT NOT NULL` | `CHECK (publication_year >= 1900)`; upper bound (current year) checked by the application | FR-001 |
| `journal_name` | `VARCHAR(500)` | | FR-001 |
| `source` | `VARCHAR(20) NOT NULL DEFAULT 'MANUAL'` | `CHECK (source IN ('MANUAL','CROSSREF'))` | NFR-003 |
| `created_at` | `TIMESTAMPTZ NOT NULL` | never changes after insert | NFR-003 |
| `updated_at` | `TIMESTAMPTZ NOT NULL` | set on every update | NFR-003 |
| `version` | `BIGINT NOT NULL DEFAULT 0` | +1 per successful update | FR-004 |

### `author`

| Column | Type | Rules | Requirement |
|---|---|---|---|
| `id` | `BIGSERIAL` PK | | |
| `publication_id` | `BIGINT NOT NULL` | FK → `publication(id) ON DELETE CASCADE` | FR-005 |
| `author_order` | `SMALLINT NOT NULL` | `UNIQUE (publication_id, author_order)` | NFR-002 |
| `name` | `VARCHAR(300) NOT NULL` | | FR-001 |
| `orcid` | `VARCHAR(50)` | partial unique index `(publication_id, orcid) WHERE orcid IS NOT NULL` | FR-001 (Q5) |

### `keyword`

| Column | Type | Rules | Requirement |
|---|---|---|---|
| `id` | `BIGSERIAL` PK | | |
| `value` | `VARCHAR(200) NOT NULL` | `UNIQUE`; `CHECK (value = lower(value))` | FR-001 |

### `publication_keyword`

| Column | Type | Rules |
|---|---|---|
| `publication_id` | `BIGINT` | FK → `publication(id) ON DELETE CASCADE` |
| `keyword_id` | `BIGINT` | FK → `keyword(id) ON DELETE CASCADE` |
| | | PK `(publication_id, keyword_id)` |

Indexes: primary keys and unique constraints above; `author(publication_id)` is covered by the
unique `(publication_id, author_order)`. Search indexes (GIN, year, author name) come with
Phase 3.

## JPA entities

| Entity | Table | Notes |
|---|---|---|
| `Publication` | `publication` | `@Version Long version`; `@Enumerated(STRING) PublicationSource source`; `Instant createdAt/updatedAt`; `@OneToMany(mappedBy="publication", cascade=ALL, orphanRemoval=true) @OrderBy("authorOrder") List<Author> authors`; `@ManyToMany @JoinTable(publication_keyword) Set<Keyword> keywords` |
| `Author` | `author` | `@ManyToOne(fetch=LAZY) Publication publication`; `int authorOrder`; `name`; `orcid` |
| `Keyword` | `keyword` | `value` (lowercase); no back-reference to publications |
| `PublicationSource` | — | enum `MANUAL`, `CROSSREF` |

Entities never leave the service layer; controllers use DTOs only (CLAUDE.md).

## Validation rules (request DTOs)

| Field | Rule | Error |
|---|---|---|
| `title` | required, not blank, ≤ 500 | 400 |
| `abstractText` | absent/`null`, or not blank and ≤ 10,000 | 400 |
| `authors` | at least one; ORCIDs not repeated within the list | 400 |
| `authors[i].name` | required, not blank, ≤ 300 | 400 |
| `authors[i].orcid` | absent/`null`, or matches `NNNN-NNNN-NNNN-NNNX` (X = digit or `X`) | 400 |
| `doi` | absent/`null`, or after normalization starts with `10.` and contains `/`, ≤ 255 | 400 |
| `publicationYear` | required, 1900 ≤ year ≤ current year | 400 |
| `journalName` | absent/`null`, or not blank and ≤ 500 | 400 |
| `keywords[i]` | not blank, ≤ 200 | 400 |
| `version` (update only) | required | 400 |

Business rules checked in the service: DOI already used by another publication → 409; update
`version` ≠ stored version → 409; unknown ID → 404.

## Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Stored: create (version 0, source MANUAL)
    Stored --> Stored: update with current version (version + 1)
    Stored --> Stored: update with outdated version → 409, unchanged
    Stored --> [*]: delete (authors and keyword links removed)
```
