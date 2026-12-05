---
description: "Task list for Publication CRUD (Phase 2)"
---

# Tasks: Publication CRUD

**Input**: Design documents from `specs/001-publication-crud/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [contracts/publications-api.md](contracts/publications-api.md),
[quickstart.md](quickstart.md)

**Tests**: Required — Constitution II (Test-First, JaCoCo ≥ 80%) and VIII (every test name or
comment references its FR/NFR ID). Within each story, write the tests first and see them fail.

**Organization**: Tasks are grouped by user story so each story can be implemented and tested
on its own.

**Task numbering**: IDs continue the project-wide sequence. Phase 1 (project setup, already
merged) used T001–T005 in code comments, so this feature starts at T006 to keep every ID unique.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies on incomplete tasks)
- **[Story]**: User story from spec.md (US1 Create, US2 View, US3 Update, US4 Delete)
- Paths: `src/main/java/com/papertrail/…` (main code), `src/test/java/com/papertrail/…` (tests)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Configuration the whole feature relies on. No new Maven dependencies (plan.md).

- [ ] T006 Enable Spring's RFC 7807 support: add `spring.mvc.problemdetails.enabled: true` to `src/main/resources/application.yml` (research.md R8; NFR-004)
- [ ] T007 [P] Create `ClockConfig` exposing a `java.time.Clock` bean (`Clock.systemUTC()`) in `src/main/java/com/papertrail/config/ClockConfig.java`, used for the current year and timestamps (research.md R6, R9)

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Schema, entities, repositories, response DTOs and the error handler that every
story needs.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

- [ ] T008 Write `PublicationSchemaIntegrationTest` (`@SpringBootTest` + `@Import(TestcontainersConfiguration.class)`, `JdbcTemplate` inserts) in `src/test/java/com/papertrail/PublicationSchemaIntegrationTest.java`: the database rejects a duplicate DOI (data-model.md `Publication.doi`, NFR-001, SC-004), an upper-case DOI (`Publication.doi` CHECK), year 1899 (`Publication.publication_year`), an unknown source (`Publication.source`), two authors with the same ORCID in one publication (`Author.orcid`, FR-001), two authors with the same position (`Author.author_order`, NFR-002), an upper-case keyword (`Keyword.value`); deleting a publication removes its authors and keyword links (`Author.publication_id`, `publication_keyword`, FR-005). Test names carry the IDs.
- [ ] T009 Create Flyway migration `src/main/resources/db/migration/V1__create_schema.sql` with the tables `publication`, `author`, `keyword`, `publication_keyword` and all constraints from data-model.md (`Publication.id`, `.title`, `.abstract_text`, `.doi`, `.publication_year`, `.journal_name`, `.source`, `.created_at`, `.updated_at`, `.version`; `Author.id`, `.publication_id`, `.author_order`, `.name`, `.orcid`; `Keyword.id`, `.value`; `publication_keyword` keys). No `search_vector`, trigger or GIN index (research.md R1). Remove `src/main/resources/db/migration/.gitkeep`. T008 must now pass.
- [ ] T010 [P] Create enum `PublicationSource { MANUAL, CROSSREF }` in `src/main/java/com/papertrail/entity/PublicationSource.java` (data-model.md `Publication.source`, NFR-003)
- [ ] T011 [P] Create JPA entity `Keyword` in `src/main/java/com/papertrail/entity/Keyword.java` mapping data-model.md `Keyword.id`, `Keyword.value`
- [ ] T012 [P] Create JPA entity `Author` in `src/main/java/com/papertrail/entity/Author.java` mapping data-model.md `Author.id`, `Author.publication_id` (`@ManyToOne(fetch = LAZY)`), `Author.author_order`, `Author.name`, `Author.orcid`
- [ ] T013 Create JPA entity `Publication` in `src/main/java/com/papertrail/entity/Publication.java` mapping data-model.md `Publication.id`, `.title`, `.abstract_text`, `.doi`, `.publication_year`, `.journal_name`, `.source` (`@Enumerated(STRING)`), `.created_at`/`.updated_at` (`Instant`), `.version` (`@Version`); `authors` as `@OneToMany(mappedBy, cascade = ALL, orphanRemoval = true) @OrderBy("authorOrder") List<Author>`; `keywords` as `@ManyToMany @JoinTable(name = "publication_keyword") Set<Keyword>` (data-model.md JPA entities; depends on T010–T012). The existing `PaperTrailApplicationTests` must still pass (JPA `validate` against V1).
- [ ] T014 [P] Create `PublicationRepository extends JpaRepository<Publication, Long>` with `existsByDoi(String)` and `existsByDoiAndIdNot(String, Long)` in `src/main/java/com/papertrail/repository/PublicationRepository.java` (research.md R5)
- [ ] T015 [P] Create `KeywordRepository extends JpaRepository<Keyword, Long>` with `Optional<Keyword> findByValue(String)` in `src/main/java/com/papertrail/repository/KeywordRepository.java` (research.md R3)
- [ ] T016 [P] Create response records `AuthorResponse(name, orcid)` in `src/main/java/com/papertrail/dto/AuthorResponse.java` and `PublicationResponse` (all fields of the contract's publication response, incl. `version`) with a static `from(Publication)` factory that keeps author order and sorts keywords alphabetically in `src/main/java/com/papertrail/dto/PublicationResponse.java` (contracts/publications-api.md; NFR-002, NFR-003; research.md R3)
- [ ] T017 Create `PublicationNotFoundException` in `src/main/java/com/papertrail/exception/PublicationNotFoundException.java` and `GlobalExceptionHandler` (`@RestControllerAdvice`, extends `ResponseEntityExceptionHandler`) in `src/main/java/com/papertrail/exception/GlobalExceptionHandler.java`: 400 `Validation failed` with `violations[]` (`field` incl. paths like `authors[1].orcid`, `message`); 400 for unreadable JSON and path type mismatch; 404 for `PublicationNotFoundException`; 500 `Unexpected error` logged via SLF4J with stack trace but not returned (research.md R8; NFR-004; Constitution VII)

**Checkpoint**: `.\mvnw.cmd verify` passes; schema and entities are in place.

---

## Phase 3: User Story 1 - Record a publication manually (Priority: P1) 🎯 MVP

**Goal**: `POST /api/publications` stores a valid publication and returns 201 with the saved
publication; invalid input gets 400, a duplicate DOI 409.

**Independent Test**: Post the contract's create example; the response has an `id`, source
`MANUAL`, `version` 0, normalized DOI, lowercase keywords and authors in the submitted order.

### Tests for User Story 1 ⚠️ write first, see them fail

- [ ] T018 [P] [US1] Write `DoiNormalizerTest` in `src/test/java/com/papertrail/service/DoiNormalizerTest.java`: lowercasing, removing `https://doi.org/` in any letter case, `null` stays `null` (NFR-001, spec edge case "DOI variants")
- [ ] T019 [P] [US1] Write validator unit tests in `src/test/java/com/papertrail/validation/`: `ValidDoiValidatorTest` (`10.1234/abc`, prefixed form valid; `abc`, `10.1234`, `http://doi.org/10.1234/abc`, `doi:10.1234/abc` invalid), `NotFutureYearValidatorTest` (fixed `Clock`: current year valid, current year + 1 invalid), `NullOrNotBlankValidatorTest` (`null`, `"x"` valid; `""`, `"   "` invalid), `UniqueOrcidsValidatorTest` (repeated ORCID invalid, repeated names and missing ORCIDs valid) (FR-001, NFR-001; spec Clarifications Q3–Q6)
- [ ] T020 [P] [US1] Write create cases in `PublicationControllerTest` (`@WebMvcTest(PublicationController.class)`, `@MockitoBean PublicationService`, a `@TestConfiguration` fixed `Clock`) in `src/test/java/com/papertrail/controller/PublicationControllerTest.java`: 201 + `Location`; 400 with a violation for blank title, empty authors, year current + 1, year 1899, missing year, abstract > 10,000, `"doi": ""`, `"journalName": "   "`, invalid ORCID, repeated ORCID, blank author name, blank keyword; 400 for malformed JSON; 409 when the service throws `DuplicateDoiException`, and also 409 when it throws a `DataIntegrityViolationException` for the DOI unique constraint (concurrent creates, research.md R5); 500 Problem Details without internal details when the service throws a `RuntimeException`. Each test name references FR-001 / NFR-001 / NFR-004.
- [ ] T021 [P] [US1] Write create cases in `PublicationServiceTest` (Mockito, fixed `Clock`) in `src/test/java/com/papertrail/service/PublicationServiceTest.java`: DOI stored normalized; existing DOI → `DuplicateDoiException`; source `MANUAL`; `createdAt` = `updatedAt` = clock time; authors get `authorOrder` 0, 1, 2 in submitted order; keywords lowercased, duplicates removed, existing keywords reused (FR-001, NFR-001, NFR-002, NFR-003)
- [ ] T022 [P] [US1] Write create cases in `PublicationCrudIntegrationTest` (`@SpringBootTest(webEnvironment = RANDOM_PORT)`, Testcontainers, `TestRestTemplate`) in `src/test/java/com/papertrail/PublicationCrudIntegrationTest.java`: contract example → 201 with `version` 0; `HTTPS://DOI.ORG/10.1234/TEST` stored as `10.1234/test` and a second create with `10.1234/test` → 409; two publications without DOI both succeed; a create that also sends `"id": 99999`, `"source": "CROSSREF"`, `"createdAt": "2000-01-01T00:00:00Z"`, `"version": 7` → 201 with a generated ID (not 99999), source `MANUAL`, `version` 0 and a current `createdAt` (FR-001, NFR-001, NFR-003, NFR-004; research.md R10)

### Implementation for User Story 1

- [ ] T023 [P] [US1] Implement `DoiNormalizer` (lowercase, strip leading `https://doi.org/` case-insensitively, `null`-safe) in `src/main/java/com/papertrail/service/DoiNormalizer.java` (data-model.md `Publication.doi`; research.md R5). T018 passes.
- [ ] T024 [P] [US1] Implement `@ValidDoi` + `ValidDoiValidator` (normalize, then starts with `10.` and contains `/`; `null` is valid) in `src/main/java/com/papertrail/validation/ValidDoi.java` and `ValidDoiValidator.java` (data-model.md `Publication.doi`)
- [ ] T025 [P] [US1] Implement `@NotFutureYear` + `NotFutureYearValidator` (constructor-injected `Clock`; `null` is valid, `@NotNull` handles it) in `src/main/java/com/papertrail/validation/NotFutureYear.java` and `NotFutureYearValidator.java` (data-model.md `Publication.publication_year`; narrows it with the application-side upper bound)
- [ ] T026 [P] [US1] Implement `@NullOrNotBlank` + `NullOrNotBlankValidator` in `src/main/java/com/papertrail/validation/NullOrNotBlank.java` and `NullOrNotBlankValidator.java` (spec Clarifications: empty optional values → 400; research.md R6)
- [ ] T027 [P] [US1] Implement `@UniqueOrcids` + `UniqueOrcidsValidator` for a `List<AuthorRequest>` in `src/main/java/com/papertrail/validation/UniqueOrcids.java` and `UniqueOrcidsValidator.java` (data-model.md `Author.orcid` uniqueness per publication). T019 passes.
- [ ] T028 [US1] Create request records with Jakarta Validation per the data-model.md validation table: `AuthorRequest(name, orcid)` in `src/main/java/com/papertrail/dto/AuthorRequest.java` (data-model.md `Author.name`, `Author.orcid`) and `CreatePublicationRequest(title, abstractText, authors, doi, publicationYear, journalName, keywords)` in `src/main/java/com/papertrail/dto/CreatePublicationRequest.java` (data-model.md `Publication.title`, `.abstract_text`, `.doi`, `.publication_year`, `.journal_name`; `Keyword.value`) (depends on T024–T027)
- [ ] T029 [US1] Create `DuplicateDoiException` in `src/main/java/com/papertrail/exception/DuplicateDoiException.java` and map it to 409 in `GlobalExceptionHandler`, together with a `DataIntegrityViolationException` on the DOI unique constraint (concurrent creates) (research.md R5, R8; NFR-001, NFR-004)
- [ ] T030 [US1] Implement `PublicationService.create(CreatePublicationRequest)` (`@Service`, `@Transactional`, constructor injection of repositories, `DoiNormalizer`, `Clock`) in `src/main/java/com/papertrail/service/PublicationService.java`: normalize DOI, check `existsByDoi`, source `MANUAL`, timestamps from the clock, authors with `authorOrder` 0…n, keywords lowercased/deduplicated/find-or-create, log the new ID at INFO; return `PublicationResponse` (FR-001, NFR-001–NFR-003). T021 passes.
- [ ] T031 [US1] Implement `PublicationController` with `POST /api/publications` (`@Valid @RequestBody`, 201 + `Location`) in `src/main/java/com/papertrail/controller/PublicationController.java` (contracts/publications-api.md; FR-001). T020 and T022 pass.

**Checkpoint**: Create works end to end; `.\mvnw.cmd verify` passes.

---

## Phase 4: User Story 2 - View a publication (Priority: P1)

**Goal**: `GET /api/publications/{id}` returns the full publication with authors in order.

**Independent Test**: Create a publication with authors A, B, C; GET it and see A, B, C; GET
an unknown ID and get 404.

### Tests for User Story 2 ⚠️

- [ ] T032 [P] [US2] Add view cases to `src/test/java/com/papertrail/controller/PublicationControllerTest.java`: 200 with authors in order; 404 Problem Details when the service throws `PublicationNotFoundException`; 400 for `/api/publications/abc` (FR-003, NFR-002, NFR-004)
- [ ] T033 [P] [US2] Add `findById` cases to `src/test/java/com/papertrail/service/PublicationServiceTest.java`: found → response; missing → `PublicationNotFoundException` (FR-003)
- [ ] T034 [P] [US2] Add view cases to `src/test/java/com/papertrail/PublicationCrudIntegrationTest.java`: create with three authors, GET returns them in submitted order with all fields and lowercase sorted keywords; GET 999 → 404 Problem Details (FR-003, NFR-002, NFR-004, SC-002, SC-003)

### Implementation for User Story 2

- [ ] T035 [US2] Implement `PublicationService.findById(Long)` (`@Transactional(readOnly = true)`) in `src/main/java/com/papertrail/service/PublicationService.java` (FR-003)
- [ ] T036 [US2] Add `GET /api/publications/{id}` to `src/main/java/com/papertrail/controller/PublicationController.java` (contracts/publications-api.md; FR-003). T032–T034 pass.

**Checkpoint**: Create + view work; this is the MVP (spec: P1 stories).

---

## Phase 5: User Story 3 - Update a publication (Priority: P2)

**Goal**: `PUT /api/publications/{id}` fully replaces a publication when the client sends the
current `version`.

**Independent Test**: Create, update with `version` 0 → 200 with `version` 1; repeat with
`version` 0 → 409; GET shows only the new values.

### Tests for User Story 3 ⚠️

- [ ] T037 [P] [US3] Add update cases to `src/test/java/com/papertrail/controller/PublicationControllerTest.java`: 200; 400 for invalid content (same rules as create) and for missing `version`; 404; 409 for `DuplicateDoiException`, for `VersionConflictException`, and for `ObjectOptimisticLockingFailureException` (concurrent updates, research.md R4) (FR-004, NFR-004)
- [ ] T038 [P] [US3] Add update cases to `src/test/java/com/papertrail/service/PublicationServiceTest.java`: outdated version → `VersionConflictException`; own unchanged DOI is not a conflict; another publication's DOI → `DuplicateDoiException`; authors and keywords fully replaced; `source` and `createdAt` unchanged, `updatedAt` = clock time; missing ID → `PublicationNotFoundException` (FR-004, NFR-001, NFR-003)
- [ ] T039 [P] [US3] Add update cases to `src/test/java/com/papertrail/PublicationCrudIntegrationTest.java`: update with new title, authors and keywords → 200, `version` 1, GET shows only new values in order; second update with `version` 0 → 409 and data unchanged; update P2 with P1's DOI → 409; update of a publication that has a DOI, journal and keywords with those fields left out → 200 and GET shows them cleared (FR-004, NFR-001, NFR-002, NFR-003; spec US3 scenarios 1–5; contracts/publications-api.md "Update request")

### Implementation for User Story 3

- [ ] T040 [P] [US3] Create `UpdatePublicationRequest` (same fields and validation as `CreatePublicationRequest` plus `@NotNull Long version`) in `src/main/java/com/papertrail/dto/UpdatePublicationRequest.java` (data-model.md `Publication.version` and the validation table)
- [ ] T041 [P] [US3] Create `VersionConflictException` in `src/main/java/com/papertrail/exception/VersionConflictException.java` and map it, plus `ObjectOptimisticLockingFailureException`, to 409 in `src/main/java/com/papertrail/exception/GlobalExceptionHandler.java` (research.md R4, R8)
- [ ] T042 [US3] Implement `PublicationService.update(Long, UpdatePublicationRequest)` in `src/main/java/com/papertrail/service/PublicationService.java`: 404 if missing; compare `version` (data-model.md `Publication.version`) → `VersionConflictException`; `existsByDoiAndIdNot` → `DuplicateDoiException`; replace fields; clear authors, `flush()`, add new authors 0…n (research.md R7); replace keywords; set `updatedAt` from the clock so the version always increments (research.md R4); log the ID at INFO (FR-004, NFR-001–NFR-003)
- [ ] T043 [US3] Add `PUT /api/publications/{id}` to `src/main/java/com/papertrail/controller/PublicationController.java` (contracts/publications-api.md; FR-004). T037–T039 pass.

**Checkpoint**: Create, view and update work independently.

---

## Phase 6: User Story 4 - Delete a publication (Priority: P2)

**Goal**: `DELETE /api/publications/{id}` removes a publication.

**Independent Test**: Create, delete → 204, GET → 404; delete an unknown ID → 404.

### Tests for User Story 4 ⚠️

- [ ] T044 [P] [US4] Add delete cases to `src/test/java/com/papertrail/controller/PublicationControllerTest.java`: 204 with no body; 404 Problem Details (FR-005, NFR-004)
- [ ] T045 [P] [US4] Add delete cases to `src/test/java/com/papertrail/service/PublicationServiceTest.java`: existing → deleted; missing → `PublicationNotFoundException` (FR-005)
- [ ] T046 [P] [US4] Add delete cases to `src/test/java/com/papertrail/PublicationCrudIntegrationTest.java`: delete → 204, then GET → 404; its authors are gone and the keyword rows remain (FR-005; spec Assumptions "Delete")

### Implementation for User Story 4

- [ ] T047 [US4] Implement `PublicationService.delete(Long)` in `src/main/java/com/papertrail/service/PublicationService.java`: 404 if missing, delete, log the ID at INFO (FR-005; data-model.md `Author.publication_id` cascade)
- [ ] T048 [US4] Add `DELETE /api/publications/{id}` returning 204 to `src/main/java/com/papertrail/controller/PublicationController.java` (contracts/publications-api.md; FR-005). T044–T046 pass.

**Checkpoint**: All four stories work; full CRUD available.

---

## Phase 7: Polish & Cross-Cutting Concerns

- [ ] T049 [P] Create `requests.http` at the repository root with a CRUD section: create (contract example), get, update with `version`, delete, plus one invalid create and one outdated-version update (quickstart.md §3)
- [ ] T050 [P] Update `docs/architecture.md` as built: layers (controller → service → repository), the ER diagram from data-model.md, the CRUD request flow; move these out of "Not designed yet" (docs/engineering-plan.md PR 4 rule)
- [ ] T051 Run `.\mvnw.cmd verify`: `BUILD SUCCESS` and `All coverage checks have been met.` (≥ 80% line coverage, Constitution II); check every new test name or comment carries an FR/NFR ID (Constitution VIII)
- [ ] T052 Run the quickstart.md manual scenarios 1–10 against `docker compose up -d db` + `.\mvnw.cmd spring-boot:run`, including the Swagger UI listing the 4 endpoints (SC-006)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: none
- **Foundational (Phase 2)**: after Setup; blocks all stories
- **US1 (Phase 3)** → **US2 (Phase 4)** → **US3 (Phase 5)** → **US4 (Phase 6)**: each after
  Foundational. US2–US4 share `PublicationController`, `PublicationService` and their test
  classes with US1, so on one branch they run in this order.
- **Polish (Phase 7)**: after all stories

### User Story Dependencies

- **US1 (P1)**: Foundational only
- **US2 (P1)**: Foundational only for code; its integration test uses the create endpoint (US1)
  to set up data
- **US3 (P2)**: reuses the US1 validators and `DoiNormalizer`
- **US4 (P2)**: Foundational only for code; its integration test uses create (US1)

### Within Each Story

Tests first and failing → DTOs/validators → service → controller → tests pass.

### Parallel Opportunities

- T007 alongside T006
- T010, T011, T012 together; T014, T015, T016 together after T013
- US1: T018–T022 together; T023–T027 together
- Each later story: its three test tasks together; T040 and T041 together

---

## Parallel Example: User Story 1

```text
Task: "Write DoiNormalizerTest in src/test/java/com/papertrail/service/DoiNormalizerTest.java"
Task: "Write validator unit tests in src/test/java/com/papertrail/validation/"
Task: "Write create cases in PublicationControllerTest"
Task: "Write create cases in PublicationServiceTest"
Task: "Write create cases in PublicationCrudIntegrationTest"

Task: "Implement DoiNormalizer"
Task: "Implement @ValidDoi"
Task: "Implement @NotFutureYear"
Task: "Implement @NullOrNotBlank"
Task: "Implement @UniqueOrcids"
```

---

## Implementation Strategy

### MVP First (US1 + US2, both P1)

1. Phase 1 Setup → Phase 2 Foundational (`verify` green)
2. Phase 3 US1 → validate create on its own
3. Phase 4 US2 → validate create + view (**MVP**)

### Incremental Delivery

4. Phase 5 US3 (update with version check)
5. Phase 6 US4 (delete)
6. Phase 7 Polish → open PR `phase-2-crud` titled
   `feat: publication CRUD with validation and error handling`

Commit after each phase with a conventional-commit message (`feat:`, `test:`), so every commit
on the branch is meaningful (CLAUDE.md Git rules).

---

## Notes

- [P] = different files, no dependency on unfinished tasks
- Never weaken a test to make it pass; fix the code (Constitution II)
- Entities never leave the service layer; controllers return DTOs only
- `ddl-auto: validate` stays; all schema changes go through Flyway
