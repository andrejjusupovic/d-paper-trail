# Research: Publication CRUD

Phase 0 of [plan.md](plan.md). Technical Context had no `NEEDS CLARIFICATION` items; these are
the design decisions the spec leaves to the plan. Each lists the decision, why, and what was
rejected.

## R1 — Scope of the first migration

- **Decision**: `V1__create_schema.sql` creates only what this feature needs: `publication`,
  `author`, `keyword`, `publication_keyword`, their constraints and indexes. No
  `search_vector` column, trigger or GIN index.
- **Rationale**: Constitution I and III — nothing outside the spec. NFR-005 (full-text search)
  is explicitly out of scope; Phase 3 adds it in `V2__…`. The stakeholder's T016 already
  allows this ("only if the GIN index wasn't in V1").
- **Alternatives considered**: the stakeholder's full schema in V1 (T006). Rejected: it builds
  an untested search column and trigger before a spec for search exists.

## R2 — Author storage (per publication, never merged)

- **Decision**: one `author` table with `publication_id` (FK, `ON DELETE CASCADE`),
  `author_order`, `name`, `orcid`. Unique `(publication_id, author_order)`; partial unique
  index `(publication_id, orcid) WHERE orcid IS NOT NULL`.
- **Rationale**: clarification Q1 — authors belong to one publication. A direct FK is the
  simplest model for that, and the order and the repeated-ORCID rule (Q5) become database
  constraints, not only application checks.
- **Alternatives considered**: the stakeholder's `author` + `publication_author` join table.
  Rejected: a join table exists to share authors between publications, which Q1 rules out; it
  would add a table and a second insert per author for no benefit. Phase 3's author search
  works equally well on the single table (B-tree index on `name` added then).

## R3 — Keyword storage

- **Decision**: `keyword(id, value UNIQUE)` stored lowercase, plus `publication_keyword` join
  table. On create/update the service lowercases, removes duplicates, and finds or creates each
  keyword. Unused keywords are not deleted. Responses list keywords sorted alphabetically.
- **Rationale**: matches the spec's Keyword entity ("the same keyword can describe many
  publications") and the stakeholder model, and Phase 3's exact keyword filter. Sorting makes
  responses deterministic, so tests can compare whole lists.
- **Alternatives considered**: a keyword text array column on `publication`. Rejected: the
  shared-keyword entity in the spec and the stakeholder model.

## R4 — Optimistic version check (clarification Q2)

- **Decision**: `publication.version BIGINT NOT NULL DEFAULT 0`, mapped with JPA `@Version`.
  The update request body carries `version`. The service compares it with the stored version
  and throws `VersionConflictException` (409) if they differ; `@Version` additionally catches a
  race between two concurrent transactions (`ObjectOptimisticLockingFailureException` → 409).
  The service always sets `updatedAt`, so every successful update makes the entity dirty and
  increments the version, even if only authors or keywords changed.
- **Rationale**: JPA's built-in mechanism; one numeric field in JSON is easy to use from
  Swagger UI and tests.
- **Alternatives considered**: HTTP `ETag` / `If-Match` headers. Rejected: harder to use from
  Swagger UI and less visible to a reader of the JSON; can be added later without a schema
  change.

## R5 — DOI normalization and uniqueness (NFR-001)

- **Decision**: `DoiNormalizer` lowercases the value and removes a leading `https://doi.org/`
  (any letter case). `@ValidDoi` normalizes, then requires the result to start with `10.` and
  contain `/`. The service stores the normalized value, checks
  `existsByDoi` / `existsByDoiAndIdNot` first (409 `DuplicateDoiException`), and the database
  enforces `UNIQUE (doi)` plus `CHECK (doi = lower(doi))`. A unique violation that slips past
  the check (two concurrent creates) is mapped to 409 as well.
- **Rationale**: SC-004 requires uniqueness even for direct database writes; the CHECK stops a
  direct insert of an un-normalized variant from bypassing the unique index.
- **Alternatives considered**: a unique index on `lower(doi)`. Rejected: the stored value must
  itself be normalized (NFR-001), so the CHECK + plain unique constraint states the rule more
  directly.

## R6 — Validation rules and empty optional values (clarification Q6)

- **Decision**: Jakarta Validation on the request records:
  `@NotBlank @Size(max=500)` title; `@NullOrNotBlank @Size(max=10000)` abstract;
  `@NotEmpty @Valid` authors with `@UniqueOrcids`; author `@NotBlank @Size(max=300)` name and
  `@NullOrNotBlank @Pattern("\d{4}-\d{4}-\d{4}-\d{3}[\dX]")` ORCID; `@NullOrNotBlank @ValidDoi`
  DOI; `@NotNull @Min(1900) @NotFutureYear` year; `@NullOrNotBlank @Size(max=500)` journal;
  keyword items `@NotBlank @Size(max=200)`; `@NotNull` version on update. Path IDs are `Long`
  (a non-number → 400).
- **Rationale**: one violation per invalid field (FR-001), all reported in a single 400.
  `@NullOrNotBlank` (custom) expresses "left out or filled in"; standard `@NotBlank` would
  reject `null`. The current year comes from an injected `Clock`, so year-boundary tests are
  stable.
- **Alternatives considered**: validation in the service. Rejected: it would stop at the first
  error and duplicate what Jakarta Validation already reports per field.

## R7 — Full replacement of authors on update

- **Decision**: `Publication.authors` is `@OneToMany(mappedBy, cascade = ALL,
  orphanRemoval = true) @OrderBy("authorOrder")`. On update the service clears the list,
  flushes, then adds the new authors with `author_order` 0, 1, 2…
- **Rationale**: Hibernate executes inserts before deletes within one flush, so replacing
  authors without the intermediate flush would violate the unique `(publication_id,
  author_order)` and ORCID indexes.
- **Alternatives considered**: deferrable constraints. Rejected: a partial unique index cannot
  be deferred in PostgreSQL.

## R8 — Error handling (NFR-004)

- **Decision**: `spring.mvc.problemdetails.enabled: true` plus one
  `GlobalExceptionHandler extends ResponseEntityExceptionHandler` (`@RestControllerAdvice`):

  | Cause | Status | `detail` |
  |---|---|---|
  | `MethodArgumentNotValidException` | 400 | `Validation failed` + `violations[]` |
  | Unreadable JSON, wrong path type | 400 | short reason, no stack trace |
  | `PublicationNotFoundException` | 404 | `Publication {id} not found` |
  | `DuplicateDoiException`, DOI unique violation | 409 | `DOI {doi} already exists` |
  | `VersionConflictException`, optimistic lock failure | 409 | `Publication {id} was changed by someone else` |
  | anything else | 500 | `Unexpected error` (logged with stack trace, not returned) |

  Violation `field` uses the request path, e.g. `title`, `authors[1].orcid`.
- **Rationale**: Spring's built-in `ProblemDetail` type produces RFC 7807 bodies; extending
  `ResponseEntityExceptionHandler` gives the framework's own 400 cases the same format.
- **Alternatives considered**: a custom error class. Rejected: reimplements `ProblemDetail`.

## R9 — Timestamps and source (NFR-003)

- **Decision**: `created_at` / `updated_at` as `TIMESTAMP WITH TIME ZONE`, mapped to `Instant`,
  set by the service from the injected `Clock`; returned as ISO-8601 UTC
  (`2026-11-20T10:30:00Z`). `source VARCHAR(20) NOT NULL CHECK (source IN
  ('MANUAL','CROSSREF'))`, `@Enumerated(STRING)`; create always sets `MANUAL`.
- **Rationale**: `Instant` has no time-zone ambiguity; the `Clock` makes timestamp tests exact.
- **Alternatives considered**: plain `TIMESTAMP` from the stakeholder model; JPA
  `@CreationTimestamp`. Rejected: zone-less values and untestable time.

## R10 — Fields the client must not set

- **Decision**: request records have no `id`, `source`, `createdAt` or `updatedAt`; such JSON
  properties are ignored (Spring Boot's default `FAIL_ON_UNKNOWN_PROPERTIES = false`).
- **Rationale**: the server owns these values (NFR-003); ignoring is the framework default and
  needs no code.
- **Alternatives considered**: rejecting unknown properties with 400. Rejected: not required by
  the spec; can be tightened later.

## R11 — Test strategy

- **Decision**:
  - `PublicationControllerTest` (`@WebMvcTest`, service as `@MockitoBean`): all status codes
    and Problem Details bodies (stakeholder T014 list + clarification cases).
  - Validator and `DoiNormalizer` unit tests: boundary values (1899/1900, current year ± 1,
    ORCID with `X`, DOI variants, empty strings).
  - `PublicationServiceTest` (Mockito): DOI conflict, version conflict, author replacement.
  - `PublicationCrudIntegrationTest` (`@SpringBootTest`, Testcontainers): create → get →
    update → delete round trips, author order, DOI normalization, outdated-version conflict.
    The two race-only paths (DOI unique violation, optimistic-lock failure) are tested in
    `PublicationControllerTest` by letting the mocked service throw those exceptions, because
    a real race cannot be reproduced reliably in a test.
  - `PublicationSchemaIntegrationTest` (`JdbcTemplate`): direct duplicate DOI insert, direct
    upper-case DOI insert, repeated ORCID, year 1899 — all rejected by the database (SC-004).
- **Rationale**: fast slice tests for HTTP behaviour, real PostgreSQL for constraints
  (Constitution II, Technology Constraints: no H2).
- **Alternatives considered**: only `@SpringBootTest`. Rejected: slower and harder to
  pinpoint failures.

## Defaults for points the spec did not clarify

Recorded in spec.md Assumptions, which is the source of truth; repeated here for context.

- Leading/trailing spaces are kept as sent (no trimming), except that the DOI check fails if
  spaces make it not start with `10.`.
- No maximum number of authors or keywords per publication.
- Delete has no version check; deleting a publication someone is editing makes their update
  return 404.
