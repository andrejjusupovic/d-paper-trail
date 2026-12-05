# Contract: Publications REST API (Phase 2)

Base path: `/api/publications`. JSON (`application/json`) in and out; errors as
`application/problem+json` (RFC 7807). The live OpenAPI document is generated from the code by
springdoc (`/v3/api-docs`, Swagger UI at `/swagger-ui.html`) and must match this contract.

| Method | Path | Requirement | Success | Errors |
|---|---|---|---|---|
| `POST` | `/api/publications` | FR-001 | 201 + `Location: /api/publications/{id}` + body | 400, 409 |
| `GET` | `/api/publications/{id}` | FR-003 | 200 + body | 400, 404 |
| `PUT` | `/api/publications/{id}` | FR-004 | 200 + body | 400, 404, 409 |
| `DELETE` | `/api/publications/{id}` | FR-005 | 204, no body | 400, 404 |

`{id}` is a whole number. A value that is not a number (e.g. `abc`) → 400; a number with no
publication behind it (including `0` or negative numbers) → 404.

## Create request — `POST /api/publications`

```json
{
  "title": "Attention Is All You Need",
  "abstractText": "The dominant sequence transduction models...",
  "authors": [
    { "name": "Ashish Vaswani" },
    { "name": "Noam Shazeer", "orcid": "0000-0001-1234-5678" }
  ],
  "doi": "https://doi.org/10.5555/3295222.3295349",
  "publicationYear": 2017,
  "journalName": "Advances in Neural Information Processing Systems",
  "keywords": ["Attention", "transformer", "neural machine translation"]
}
```

| Field | Type | Required | Notes |
|---|---|---|---|
| `title` | string | yes | not blank, ≤ 500 |
| `abstractText` | string | no | leave out or `null` if unknown; `""` → 400; ≤ 10,000 |
| `authors` | array of author | yes | ≥ 1; order is kept |
| `authors[].name` | string | yes | not blank, ≤ 300 |
| `authors[].orcid` | string | no | `NNNN-NNNN-NNNN-NNNX`; not repeated in one publication |
| `doi` | string | no | may include `https://doi.org/`; stored lowercase without prefix |
| `publicationYear` | integer | yes | 1900 … current year |
| `journalName` | string | no | ≤ 500 |
| `keywords` | array of string | no | stored lowercase, duplicates removed |

Optional fields are either left out / `null` or filled in: empty or whitespace-only strings are
rejected with 400. Properties not listed (e.g. `id`, `source`, `createdAt`) are ignored.

## Update request — `PUT /api/publications/{id}`

Same fields and rules as create, plus:

| Field | Type | Required | Notes |
|---|---|---|---|
| `version` | integer | yes | the `version` from the last response; outdated → 409 |

Full replacement, not a partial patch: send the whole publication every time.

- Required fields (`title`, `authors`, `publicationYear`, `version`) left out → 400, as on create.
- Optional fields (`abstractText`, `doi`, `journalName`, `keywords`) left out or `null` → cleared
  (no value, empty keyword list).
- `authors` and `keywords` replace the stored lists completely; nothing is merged.

## Publication response (create, get, update)

```json
{
  "id": 1,
  "title": "Attention Is All You Need",
  "abstractText": "The dominant sequence transduction models...",
  "authors": [
    { "name": "Ashish Vaswani", "orcid": null },
    { "name": "Noam Shazeer", "orcid": "0000-0001-1234-5678" }
  ],
  "doi": "10.5555/3295222.3295349",
  "publicationYear": 2017,
  "journalName": "Advances in Neural Information Processing Systems",
  "keywords": ["attention", "neural machine translation", "transformer"],
  "source": "MANUAL",
  "createdAt": "2026-11-20T10:30:00Z",
  "updatedAt": "2026-11-20T10:30:00Z",
  "version": 0
}
```

- `authors` in the submitted order (NFR-002); `keywords` lowercase, sorted alphabetically.
- `source` is `MANUAL` for everything created through this API (NFR-003).
- Timestamps are ISO-8601 UTC.

## Error response (all errors, NFR-004)

```json
{
  "type": "about:blank",
  "title": "Bad Request",
  "status": 400,
  "detail": "Validation failed",
  "instance": "/api/publications",
  "violations": [
    { "field": "title", "message": "must not be blank" },
    { "field": "authors[1].orcid", "message": "must match NNNN-NNNN-NNNN-NNNX" }
  ]
}
```

| Status | When | `violations` |
|---|---|---|
| 400 | invalid field values, malformed JSON, non-numeric ID, missing `version` on update | for field errors |
| 404 | no publication with that ID | — |
| 409 | DOI already used by another publication; outdated `version` | — |
| 500 | unexpected error; no internal details in the body | — |
