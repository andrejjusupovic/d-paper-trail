# PaperTrail — Architecture (as built)

Status: as built after Phase 1 · 2026-12-04

This page shows only what exists in the code and configuration today. The target design
(layers, data model, API, request flows) is defined in Spec Kit (`specs/`) and is added here
after each `phase-N-design` PR, never ahead of it.

| Fact | Value | Source |
|---|---|---|
| Runtime | Java 21, Spring Boot 3.5.16 | `pom.xml` |
| Build | Maven Wrapper (`./mvnw`, `.\mvnw.cmd`) | `mvnw`, `.mvn/` |
| Database | PostgreSQL 16, schema owned by Flyway (`ddl-auto: validate`) | `docker-compose.yml`, `application.yml` |
| Package root | `com.papertrail` | `src/main/java` |

---

## 1. Runtime: local stack

What `docker compose up` starts. During development the app usually runs from IntelliJ or
`.\mvnw.cmd spring-boot:run` instead, against the same `db` container on `localhost:5432`.

```mermaid
flowchart LR
    DEV(["Developer<br/>browser / requests.http"])

    subgraph COMPOSE["docker compose"]
        subgraph APP["app · eclipse-temurin:21-jre · port 8080"]
            direction TB
            BOOT["Spring Boot 3.5<br/>PaperTrailApplication"]
            ACT["Actuator<br/>/actuator/health"]
            DOC["springdoc-openapi<br/>/v3/api-docs · /swagger-ui"]
            FLY["Flyway<br/>classpath:db/migration<br/>(no migrations yet)"]
            JPA["Spring Data JPA<br/>ddl-auto: validate"]
            CFG["CrossrefProperties<br/>papertrail.crossref.*<br/>(bound, used from Phase 4)"]
            BOOT --- ACT & DOC & FLY & JPA & CFG
        end
        DB[("db · postgres:16<br/>port 5432<br/>volume pgdata")]
    end

    DEV -->|HTTP 8080| APP
    FLY -->|"migrates schema<br/>at startup"| DB
    JPA -->|"JDBC<br/>DB_URL / DB_USERNAME / DB_PASSWORD"| DB
    APP -.->|"depends_on:<br/>db healthy (pg_isready)"| DB

    classDef app fill:#e3f2fd,stroke:#1e88e5,color:#0d1b2a
    classDef data fill:#fff8e1,stroke:#f9a825,color:#0d1b2a
    classDef later fill:#f5f5f5,stroke:#9e9e9e,stroke-dasharray:5 4,color:#424242
    class BOOT,ACT,DOC,FLY,JPA app
    class DB data
    class CFG later
```

The image is built by the multi-stage `Dockerfile`: stage 1 (`maven:3.9-eclipse-temurin-21`)
packages `papertrail.jar` without tests, stage 2 runs it on a JRE as a non-root user. Tests do
not run inside the image build; they need Docker themselves (Testcontainers).

---

## 2. Test setup

What `./mvnw verify` runs, locally and in CI.

```mermaid
flowchart LR
    MVN["./mvnw verify"] --> JAC["JaCoCo agent<br/>prepare-agent"]
    JAC --> SB["@SpringBootTest<br/>RANDOM_PORT<br/>PaperTrailApplicationTests"]
    SB --> TC["TestcontainersConfiguration<br/>@ServiceConnection"]
    TC -->|"starts a throwaway"| PG[("postgres:16<br/>container")]
    SB -->|"full context:<br/>Flyway + JPA validate"| PG
    SB --> CHK{"JaCoCo check<br/>line coverage ≥ 80%"}
    CHK -->|pass| OK(["BUILD SUCCESS"])
    CHK -->|fail| BAD(["BUILD FAILURE"])
    WM["WireMock<br/>(dependency only,<br/>used from Phase 4)"]

    classDef step fill:#e3f2fd,stroke:#1e88e5,color:#0d1b2a
    classDef gate fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#0d1b2a
    classDef good fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#0d1b2a
    classDef bad fill:#ffebee,stroke:#e53935,stroke-width:2px,color:#0d1b2a
    classDef later fill:#f5f5f5,stroke:#9e9e9e,stroke-dasharray:5 4,color:#424242
    class MVN,JAC,SB,TC step
    class PG,CHK gate
    class OK good
    class BAD bad
    class WM later
```

Tests never touch the developer's local database: `@ServiceConnection` points the datasource
at the container automatically. `PaperTrailApplication` is excluded from coverage (only `main()`).

---

## 3. Change flow: branch → PR → main

How every change reaches `main` (ruleset `protect-main`, see `docs/engineering-plan.md`).

```mermaid
flowchart LR
    BR["Feature branch<br/>e.g. phase-2-crud"] --> LV["Local gate<br/>.\mvnw.cmd verify"]
    LV --> PUSH["git push<br/>(SSH)"]
    PUSH --> PR["Pull request<br/>PR template checklist"]
    PR --> CI

    subgraph CI["GitHub Actions · ubuntu-latest"]
        direction TB
        S1["checkout + JDK 21 Temurin<br/>Maven cache"] --> S2["./mvnw -B verify"]
        S2 -.->|always| S3["upload jacoco-report"]
    end

    CI --> RS{"protect-main<br/>build ✓ and PR"}
    RS -->|"squash merge<br/>PR title = commit"| MAIN["main"]
    RS -->|"build ✗"| BR
    MAIN -->|"push to main"| CI2["CI runs again on main"]

    classDef step fill:#e3f2fd,stroke:#1e88e5,color:#0d1b2a
    classDef gate fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#0d1b2a
    classDef good fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#0d1b2a
    class BR,LV,PUSH,PR,S1,S2,S3,CI2 step
    class RS gate
    class MAIN good
```

---

## 4. Code layout today

```text
src/main/java/com/papertrail/
├── PaperTrailApplication.java      Spring Boot entry point
└── config/CrossrefProperties.java  typed settings for the Crossref client (Phase 4)
src/main/resources/
├── application.yml                 datasource, JPA validate, Flyway, Crossref settings
└── db/migration/                   empty until the first Flyway migration
src/test/java/com/papertrail/
├── PaperTrailApplicationTests.java smoke tests: context, health, OpenAPI, Swagger, config
└── TestcontainersConfiguration.java throwaway PostgreSQL for tests
```

## 5. Not designed yet

Added here from `specs/` after the matching design PR is merged:

- Layers and packages (controller → service → repository, DTOs, error handling)
- Data model (ER diagram) and Flyway migrations
- API endpoints and request flows (e.g. import by DOI)
- External clients (Crossref, keyword suggestions)
