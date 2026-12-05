# Quickstart: Verify Publication CRUD

How to prove the feature works once `phase-2-crud` is implemented. Contract:
[contracts/publications-api.md](contracts/publications-api.md). Data rules:
[data-model.md](data-model.md).

## Prerequisites

- JDK 21, Docker Desktop running (Testcontainers and the local database)
- Branch with the implementation checked out

## 1. Automated gate (must pass first)

```powershell
.\mvnw.cmd verify
```

Expected: `BUILD SUCCESS` and JaCoCo `All coverage checks have been met.` Every test name or
comment carries its FR/NFR ID (Constitution VIII).

## 2. Run the app locally

```powershell
docker compose up -d db
```

```powershell
.\mvnw.cmd spring-boot:run
```

- Health: http://localhost:8080/actuator/health → `{"status":"UP"}`
- Flyway: the log shows `V1__create_schema.sql` applied; the app starts (JPA validate passes)
- Swagger UI: http://localhost:8080/swagger-ui.html → the 4 publication endpoints are listed

## 3. Manual scenarios (Swagger UI or `requests.http`)

| # | Action | Expected | Spec |
|---|---|---|---|
| 1 | `POST` the create example from the contract | 201, `Location` header, `id`, `source: MANUAL`, `version: 0`, DOI `10.5555/3295222.3295349`, keywords lowercase | FR-001, NFR-001, NFR-003 |
| 2 | `GET /api/publications/{id}` | 200, authors Vaswani then Shazeer | FR-003, NFR-002 |
| 3 | `POST` the same body again | 409 Problem Details (duplicate DOI) | NFR-001 |
| 4 | `POST` with `"title": ""`, `"authors": []`, `"publicationYear": 1899` | 400 with three `violations` | FR-001, NFR-004 |
| 5 | `POST` with `"doi": ""` | 400, violation for `doi` | FR-001 |
| 6 | `PUT /api/publications/{id}` with new title and `"version": 0` | 200, `version: 1`, `createdAt` unchanged, `updatedAt` later | FR-004, NFR-003 |
| 7 | Repeat step 6 unchanged (still `"version": 0`) | 409 Problem Details (outdated version) | FR-004 |
| 8 | `DELETE /api/publications/{id}` | 204 | FR-005 |
| 9 | `GET /api/publications/{id}` | 404 Problem Details | FR-003, NFR-004 |
| 10 | `GET /api/publications/abc` | 400 Problem Details | NFR-004 |

## 4. Clean up

```powershell
docker compose down
```

(Add `-v` to also delete the local database volume.)
