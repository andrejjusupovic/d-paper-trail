# PaperTrail — Process

How PaperTrail is developed (the SDLC), in four views. What the app itself looks like is in
`docs/architecture.md`.

1. **SW lifecycle**: the phases, what each one produces, and the automotive equivalent.
2. **SW gates**: the exit criteria that must pass before the next phase starts.
3. **CI/CD pipeline**: what GitHub Actions runs on every push and pull request.
4. **Change flow**: the route every change takes from a feature branch to `main`.

---

## 1. SW lifecycle

```mermaid
flowchart TD
    P1["<b>1 · Setup</b><br/>specify init --here --ai claude --script ps<br/>(Spec Kit 1.4.3, PowerShell scripts)"]

    P2["<b>2 · Rules and spec</b> · ~2 h<br/>/speckit-constitution → /speckit-specify → /speckit-clarify<br/>out: constitution.md, spec.md<br/><i>≈ MISRA / ASPICE rules · DOORS requirements · requirements review</i>"]
    P3["<b>3 · Plan and tasks</b> · ~2 h<br/>/speckit-plan → /speckit-tasks → /speckit-analyze<br/>out: plan.md, data-model.md, API contracts, tasks.md<br/><i>≈ SW architecture (ARXML) · detailed design as Jira items · traceability check</i>"]
    P4["<b>4 · Implement</b> · ~6–8 h<br/>/speckit-implement in small steps:<br/>① skeleton + health check<br/>② add / read / update / delete<br/>③ search<br/>④ validation and errors<br/>review every change<br/><i>≈ DI = RTE wiring · repository = NvM · REST = UDS · errors = NRC</i>"]
    P5["<b>5 · Testing</b> (inside phase 4)<br/>JUnit 5 unit tests<br/>Testcontainers + real PostgreSQL<br/>JaCoCo coverage ≥ 80%<br/><i>≈ SWE.4 · CANoe-style real environment</i>"]
    P6["<b>6 · Docker</b> · ~1–2 h<br/>Dockerfile + docker-compose.yml (app + PostgreSQL)<br/><i>≈ reproducible toolchain + flashable ECU image · compose = test bench</i>"]
    P7["<b>7 · Pipeline</b> · ~2 h<br/>GitHub Actions: build → test → coverage gate<br/>(Docker image step: planned, not in ci.yml)<br/><i>≈ Jenkins · coverage gate = PC-Lint / coverage quality gate</i>"]
    P8["<b>8 · Write it up</b> · ~2 h<br/>README: architecture, SDD workflow, what Claude got wrong<br/><i>≈ lessons learned / retrospective</i>"]
    OPT["<b>Optional</b><br/>AI keyword suggestion (LLM) · deploy to AWS"]

    P1 --> P2
    P2 -->|commit| P3
    P3 -->|commit| P4
    P4 <-->|"./mvnw verify<br/>after every step"| P5
    P5 -->|commit| P6
    P6 -->|commit| P7
    P7 -->|commit| P8
    P8 -.-> OPT
    P4 -.->|"needs rework?<br/>update the spec first,<br/>then regenerate the code"| P2

    classDef spec fill:#e3f2fd,stroke:#1e88e5,color:#0d1b2a
    classDef build fill:#e8f5e9,stroke:#43a047,color:#0d1b2a
    classDef deliver fill:#fff3e0,stroke:#fb8c00,color:#0d1b2a
    classDef neutral fill:#f5f5f5,stroke:#757575,color:#0d1b2a
    classDef opt fill:#fafafa,stroke:#9e9e9e,stroke-dasharray:5 4,color:#424242
    class P2,P3 spec
    class P4,P5 build
    class P6,P7 deliver
    class P1,P8 neutral
    class OPT opt
```

---

## 2. SW gates

Each gate is the phase's "done when" criterion. A failed gate sends you back into the same
phase; a passed gate is committed to GitHub before the next phase starts.

```mermaid
flowchart TD
    P2["Phase 2 · Rules and spec"] --> G1{{"<b>G1 · Requirements baseline</b><br/>constitution.md + spec.md in the repo<br/>clarify questions answered<br/><i>≈ SWE.1 requirements review</i>"}}
    G1 -->|fail| P2
    G1 -->|"pass · commit"| P3["Phase 3 · Plan and tasks"]

    P3 --> G2{{"<b>G2 · Design review</b><br/>plan.md, data-model.md, API contracts, tasks.md read and corrected<br/>/speckit-analyze shows no traceability gaps<br/><i>≈ SWE.2 / SWE.3 design review</i>"}}
    G2 -->|fail| P3
    G2 -->|"pass · commit"| P4["Phase 4 + 5 · Implement and test<br/>one small step at a time"]
    G2 -.-> CV[/"<b>CV milestone</b><br/>repo shows a real spec, plan and task list<br/>project marked 'in progress'"/]

    P4 --> G3{{"<b>G3 · Step gate</b> (after every step)<br/>every change reviewed and understood<br/>./mvnw verify green"}}
    G3 -->|"fail · fix the code,<br/>never weaken the test"| P4
    G3 -->|"pass · next step"| P4
    G3 -->|"all steps done"| G4{{"<b>G4 · Implementation exit</b><br/>Swagger UI works · all tests pass<br/>JaCoCo ≥ 80% · coverage report generated<br/><i>≈ SWE.4 unit + SWE.5 integration verification</i>"}}
    G4 -->|fail| P4
    G4 -->|"pass · commit"| P6["Phase 6 · Docker"]

    P6 --> G5{{"<b>G5 · System runs</b><br/>docker compose up starts app + PostgreSQL<br/><i>≈ ECU image flashed and running on the bench</i>"}}
    G5 -->|fail| P6
    G5 -->|"pass · commit"| P7["Phase 7 · Pipeline"]

    P7 --> G6{{"<b>G6 · CI gate</b><br/>GitHub Actions green: build, test, coverage ≥ 80%<br/>(Docker image: planned)<br/>badge shows green<br/><i>≈ Jenkins quality gate</i>"}}
    G6 -->|fail| P7
    G6 -->|"pass · commit"| P8["Phase 8 · Write it up"]

    P8 --> G7{{"<b>G7 · Close-out</b><br/>README published: architecture, SDD workflow,<br/>what Claude got wrong and how it was caught<br/><i>≈ lessons-learned review</i>"}}
    G7 -->|fail| P8
    G7 -->|pass| DONE(["Project complete"])

    classDef phase fill:#e3f2fd,stroke:#1e88e5,color:#0d1b2a
    classDef gate fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#0d1b2a
    classDef milestone fill:#f3e5f5,stroke:#8e24aa,color:#0d1b2a
    classDef done fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#0d1b2a
    class P2,P3,P4,P6,P7,P8 phase
    class G1,G2,G3,G4,G5,G6,G7 gate
    class CV milestone
    class DONE done
```

---

## 3. CI/CD pipeline (GitHub Actions)

```mermaid
flowchart LR
    TRG(["push to main<br/>or pull request"]) --> CO["Checkout<br/>actions/checkout"]
    CO --> JDK["Set up JDK 21<br/>Temurin + Maven cache"]
    JDK --> BLD

    subgraph MVN["./mvnw -B verify · stops at the first failure"]
        BLD["Build<br/>compile"] --> TST["Test<br/>JUnit 5 unit tests<br/>Testcontainers + PostgreSQL"]
        TST --> COV{"JaCoCo<br/>≥ 80%?"}
    end

    COV -->|yes| OK(["build check green<br/>PR can merge"])
    OK -.->|"planned,<br/>not in ci.yml"| DKR["Build Docker image<br/>multi-stage Dockerfile"]
    COV -->|no| FAIL(["Red build · merge blocked<br/>compile error, failing test<br/>or coverage below 80%"])

    MVN -.->|always| REP["Upload JaCoCo report<br/>artifact: jacoco-report"]

    classDef step fill:#e3f2fd,stroke:#1e88e5,color:#0d1b2a
    classDef gate fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#0d1b2a
    classDef planned fill:#e3f2fd,stroke:#1e88e5,stroke-dasharray:5 4,color:#0d1b2a
    classDef good fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#0d1b2a
    classDef bad fill:#ffebee,stroke:#e53935,stroke-width:2px,color:#0d1b2a
    class TRG,CO,JDK,BLD,TST,REP step
    class COV gate
    class DKR planned
    class OK good
    class FAIL bad
```

Automotive equivalents: GitHub Actions ≈ Jenkins pipeline · JaCoCo gate ≈ PC-Lint / coverage
quality gate · Maven ≈ make plus dependency management.

> **Note:** the dashed *Build Docker image* step comes from the original project plan (phase 7).
> The real `.github/workflows/ci.yml` ends after `./mvnw -B verify` and the report upload. The
> Docker step needs to be in `specs/` before it is implemented (`PAPERTRAIL_SPEC.md` is
> stakeholder input only).

---

## 4. Change flow: branch → PR → main

How every change reaches `main` today (ruleset `protect-main`, see `docs/engineering-plan.md`).
Section 3 shows what CI runs; this shows the whole route a change takes around it.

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
    RS -->|"merge commit<br/>branch commits kept"| MAIN["main"]
    RS -->|"build ✗"| BR
    MAIN -->|"push to main"| CI2["CI runs again on main"]

    classDef step fill:#e3f2fd,stroke:#1e88e5,color:#0d1b2a
    classDef gate fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#0d1b2a
    classDef good fill:#e8f5e9,stroke:#43a047,stroke-width:2px,color:#0d1b2a
    class BR,LV,PUSH,PR,S1,S2,S3,CI2 step
    class RS gate
    class MAIN good
```
