# PaperTrail Constitution

## Core Principles

### I. Spec First

- No production code is written without an approved spec and plan in `specs/`.
- If behaviour needs to change, the spec is updated first, then the code.
- `specs/` is the source of truth; `PAPERTRAIL_SPEC.md` is stakeholder input from which
  requirements are extracted and never overrides `specs/`.

Rationale: the spec is the contract that implementation, tests and reviews are checked against.

### II. Test-First (NON-NEGOTIABLE)

- Every feature has automated tests.
- Line coverage MUST be at least 80%, enforced by JaCoCo in the Maven `verify` phase
  (`./mvnw verify`; `.\mvnw.cmd verify` on Windows).
- A test is never weakened to make it pass; the code is fixed instead. If a test is genuinely
  wrong, the reason is stated before it is changed.

Rationale: AI-generated code is only trustworthy when a deterministic gate checks it.

### III. Simplicity

- One deployable service. No premature abstractions and no unused features.
- Out of scope: Kafka, Redis, microservices, a login/authentication system, and anything not
  described in `specs/`.

Rationale: the smallest design that satisfies the spec is the easiest to verify and maintain.

### IV. API Quality

- The API is RESTful and uses JSON.
- All errors use one consistent format: RFC 7807 Problem Details.
- Every endpoint validates its input.
- OpenAPI documentation is generated from the code (springdoc-openapi).

Rationale: clients get predictable behaviour and documentation that cannot drift from the code.

### V. Security

- No secrets are committed to the repository (the repository is public).
- Configuration comes from environment variables.
- `.gitignore` MUST cover at least `.env`, `target/` and `.idea/`.

Rationale: anything committed to a public repository must be treated as published.

### VI. AI-Assisted Development

- AI may generate code and tests, but every change MUST pass CI.
- The developer reviews all generated code before it is merged.
- AI features (keyword suggestions) sit behind an interface, so tests use a deterministic fake
  and never call a real LLM. Tests never call real external APIs.

Rationale: AI speeds up the work; CI and human review keep the responsibility with the developer.

### VII. Observability

- Logging is structured, via SLF4J/Logback.
- The service exposes a health check at `/actuator/health`.

Rationale: a running service must be diagnosable without a debugger.

### VIII. Traceability

- Every requirement has an ID (FR-001, NFR-001, …).
- Every task references the requirement IDs it implements.
- Every test name or comment references the requirement it verifies.

Rationale: ASPICE-style traceability from requirement → task → test, so coverage of each
requirement can be shown.

## Technology Constraints

- Java 21, Spring Boot, Maven via the Maven Wrapper (`mvnw`) only; never a globally installed
  `mvn`.
- PostgreSQL is the only database. Flyway owns the schema; JPA validates it and never generates
  it.
- Tests run against PostgreSQL in Testcontainers. No H2 or other in-memory database, because
  full-text search relies on PostgreSQL features (tsvector + GIN).

## Development Workflow & Quality Gates

- Work follows the Spec Kit flow: spec → plan → tasks → implementation, one phase at a time.
- Every change reaches `main` through a pull request; direct commits to `main` are not allowed.
- A pull request is merged only when the CI `build` check (`./mvnw -B verify`: compile, all
  tests, JaCoCo ≥ 80%) is green.
- Pull requests are merged with a merge commit, so every branch commit stays in history.

## Governance

- This constitution supersedes all other project practices. `CLAUDE.md` and
  `docs/engineering-plan.md` describe how the work is done and MUST NOT contradict it.
- Amendments are made only through a pull request that edits this file, explains the change and
  bumps the version (semantic versioning: MAJOR for removed or redefined principles, MINOR for
  added principles or sections, PATCH for wording and clarifications).
- Compliance is checked in every `/speckit-plan` Constitution Check and in every pull request
  review. Any deviation MUST be justified in the plan's Complexity Tracking section.

**Version**: 1.0.0 | **Ratified**: 2026-12-05 | **Last Amended**: 2026-12-05
