# Implementation Plan: Publication CRUD

**Branch**: `phase-2-design` (implementation: `phase-2-crud`) | **Date**: 2026-12-05 |
**Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-publication-crud/spec.md`

## Summary

Create, view, update and delete research publications through a REST/JSON API (FR-001,
FR-003, FR-004, FR-005), with normalized unique DOIs (NFR-001), ordered authors (NFR-002),
source and timestamps (NFR-003), and RFC 7807 Problem Details for every error (NFR-004).
Clarifications add an optimistic version check on update, an ORCID format check, a 1900 lower
year bound, no repeated ORCID per publication, and rejection of empty optional values.

Technical approach: one Flyway migration (`V1__create_schema.sql`) creates the CRUD schema;
JPA entities map it (`ddl-auto: validate`); a layered controller → service → repository design
with `record` DTOs and Jakarta Validation; a single `@RestControllerAdvice` produces all
Problem Details. Details and alternatives are in [research.md](research.md).

## Technical Context

**Language/Version**: Java 21

**Primary Dependencies**: Spring Boot 3.5.16 (Web, Validation, Data JPA, Actuator), Flyway,
springdoc-openapi 2.10.0 — all already in `pom.xml` from Phase 1; no new dependencies

**Storage**: PostgreSQL 16; schema owned by Flyway (`src/main/resources/db/migration`)

**Testing**: JUnit 5, Mockito, AssertJ, Spring MockMvc (`@WebMvcTest`), `@SpringBootTest` with
Testcontainers `postgres:16` (`TestcontainersConfiguration`); JaCoCo ≥ 80% line coverage in
`./mvnw verify`

**Target Platform**: Linux container (Docker), developed on Windows; CI on GitHub
`ubuntu-latest`

**Project Type**: web-service (single Spring Boot REST API)

**Performance Goals**: no target for CRUD in the spec; single-publication operations are
indexed primary-key or unique-key lookups (the 500 ms target in the stakeholder spec belongs to
search, FR-006, Phase 3)

**Constraints**: no new infrastructure (Constitution III); tests never call real external
services (Constitution VI); `ddl-auto: validate` stays unchanged

**Scale/Scope**: one resource (`/api/publications`), 4 endpoints, 3 user-visible entities;
tens of thousands of publications (the stakeholder's search target is 10,000)

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| # | Principle | How this plan complies | Pre | Post |
|---|---|---|---|---|
| I | Spec First | Plan covers only spec.md (FR-001, FR-003–005, NFR-001–004 + 6 clarifications); nothing is built before tasks.md is approved | ✅ | ✅ |
| II | Test-First | Every acceptance scenario and edge case maps to a test (controller, integration, unit); JaCoCo ≥ 80% in `verify` | ✅ | ✅ |
| III | Simplicity | One service, no new dependencies, no search/import/AI code; search vector and GIN index deferred to Phase 3 (research R1) | ✅ | ✅ |
| IV | API Quality | REST/JSON; all errors via one `@RestControllerAdvice` as Problem Details; Jakarta Validation on every request body and path ID; OpenAPI from code (springdoc) | ✅ | ✅ |
| V | Security | No new configuration or secrets; datasource still from environment variables | ✅ | ✅ |
| VI | AI-Assisted Development | No AI or external API in this feature; CI gate unchanged | ✅ | ✅ |
| VII | Observability | SLF4J logging of create/update/delete (ID only) and of unexpected errors (500); health endpoint unchanged | ✅ | ✅ |
| VIII | Traceability | Every test name or comment carries its FR/NFR ID; tasks.md will reference IDs | ✅ | ✅ |
| — | Technology Constraints | Java 21, Spring Boot, Maven Wrapper, PostgreSQL with Flyway, Testcontainers (no H2) | ✅ | ✅ |

Result: **PASS** — no violations, Complexity Tracking not needed.

## Project Structure

### Documentation (this feature)

```text
specs/001-publication-crud/
├── spec.md              # Feature specification (/speckit-specify, /speckit-clarify)
├── plan.md              # This file
├── research.md          # Phase 0: design decisions
├── data-model.md        # Phase 1: tables, entities, validation rules
├── quickstart.md        # Phase 1: how to verify the feature by hand
├── contracts/
│   └── publications-api.md   # Phase 1: REST contract
├── checklists/
│   └── requirements.md  # Spec quality checklist
└── tasks.md             # Phase 2 output (/speckit-tasks — not created by /speckit-plan)
```

### Source Code (repository root)

New files only; Phase 1 files stay as they are.

```text
src/main/java/com/papertrail/
├── controller/
│   └── PublicationController.java        # POST/GET/PUT/DELETE /api/publications
├── service/
│   ├── PublicationService.java           # create, findById, update, delete; @Transactional
│   └── DoiNormalizer.java                # lowercase + strip https://doi.org/ prefix
├── repository/
│   ├── PublicationRepository.java        # Spring Data JPA
│   └── KeywordRepository.java            # find keyword by value
├── entity/
│   ├── Publication.java                  # @Entity, @Version
│   ├── Author.java                       # @Entity, belongs to one publication
│   ├── Keyword.java                      # @Entity, shared between publications
│   └── PublicationSource.java            # enum MANUAL, CROSSREF
├── dto/
│   ├── CreatePublicationRequest.java     # record + validation annotations
│   ├── UpdatePublicationRequest.java     # record, same fields + version
│   ├── AuthorRequest.java                # record
│   ├── PublicationResponse.java          # record
│   └── AuthorResponse.java               # record
├── validation/
│   ├── ValidDoi.java / ValidDoiValidator.java
│   ├── NotFutureYear.java / NotFutureYearValidator.java
│   ├── NullOrNotBlank.java / NullOrNotBlankValidator.java
│   └── UniqueOrcids.java / UniqueOrcidsValidator.java
├── exception/
│   ├── PublicationNotFoundException.java
│   ├── DuplicateDoiException.java
│   ├── VersionConflictException.java
│   └── GlobalExceptionHandler.java       # @RestControllerAdvice → Problem Details
└── config/
    └── ClockConfig.java                  # Clock bean (testable "current year" and timestamps)

src/main/resources/db/migration/
└── V1__create_schema.sql                 # publication, author, keyword, publication_keyword

src/test/java/com/papertrail/
├── controller/PublicationControllerTest.java          # @WebMvcTest, service mocked
├── service/PublicationServiceTest.java                # unit, repositories mocked
├── service/DoiNormalizerTest.java                     # unit
├── validation/*ValidatorTest.java                     # unit, one per validator
├── PublicationCrudIntegrationTest.java                # @SpringBootTest + Testcontainers
└── PublicationSchemaIntegrationTest.java              # DB constraints via JdbcTemplate (SC-004)
```

**Structure Decision**: single Spring Boot project, package-by-layer under `com.papertrail`
(controller → service → repository, as required by CLAUDE.md), so Phase 3 and 4 add classes to
the same layers. Integration tests are named `*IntegrationTest` so Surefire runs them in
`verify` (there is no Failsafe plugin).

## Complexity Tracking

Not needed — the Constitution Check has no violations.
