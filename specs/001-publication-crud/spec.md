# Feature Specification: Publication CRUD

**Feature Branch**: `phase-2-design`

**Created**: 2026-12-05

**Status**: Draft

**Input**: User description: "Publication CRUD (Phase 2 of PaperTrail): create, view, update and
delete research publications via the REST API. Based on PAPERTRAIL_SPEC.md requirements FR-001,
FR-003, FR-004, FR-005 and NFR-001, NFR-002, NFR-003, NFR-004 — keep these requirement IDs
exactly. Out of scope: FR-002 DOI import, FR-006 search / NFR-005 full-text, FR-007 AI keywords."

Source: `PAPERTRAIL_SPEC.md` (stakeholder input). Requirement IDs are kept identical to the
stakeholder IDs so traceability (Constitution VIII) runs stakeholder → spec → task → test.

## Clarifications

### Session 2026-12-05

- Q: If two publications list an author with the same name (or ORCID), are they the same author
  record? → A: No — authors are separate per publication and never merged.
- Q: What should happen when two people edit the same publication at the same time? → A: Version
  check — each publication carries a version number; an update with an outdated version is
  rejected with 409.
- Q: Should an ORCID be checked for the correct format? → A: Format check only — must match
  `NNNN-NNNN-NNNN-NNNX` (last character a digit or `X`), otherwise 400; no checksum check.
- Q: What is the earliest publication year the system accepts? → A: 1900.
- Q: Can the same author appear twice in one publication's author list? → A: A repeated ORCID
  is rejected with 400; repeated names are allowed.
- Q: When an optional field (DOI, journal name, abstract, ORCID) is sent as an empty string or
  only spaces, what should the system do? → A: Reject with 400 — an optional field is either
  left out or filled in.

## User Scenarios & Testing *(mandatory)*

The user is a researcher (or a client application acting for one) who keeps a personal
collection of research publications through the PaperTrail API.

### User Story 1 - Record a publication manually (Priority: P1)

A researcher enters a publication's details — title, abstract, authors in their published order,
DOI, year, journal and keywords — and the system stores it and returns it with a new identifier.

**Why this priority**: Without a way to add publications, nothing else (view, update, delete,
later search and import) has data to work on. This story alone is a usable MVP.

**Independent Test**: Submit a valid publication and check that the response contains the stored
publication with a generated identifier, the authors in the submitted order, and source MANUAL.

**Acceptance Scenarios**:

1. **Given** a valid publication (title, at least one author, year from 1900 to the current year),
   **When** the user creates it, **Then** the system responds 201 Created with the saved
   publication, including a generated ID, source `MANUAL`, and creation/update timestamps
   (FR-001, NFR-003).
2. **Given** a publication with a blank title, **When** the user creates it, **Then** the
   system responds 400 with a Problem Details body listing a violation for `title` (FR-001,
   NFR-004).
3. **Given** a publication with an empty author list, **When** the user creates it, **Then**
   the system responds 400 with a violation for `authors` (FR-001, NFR-004).
4. **Given** a publication whose year is later than the current year, **When** the user
   creates it, **Then** the system responds 400 with a violation for `publicationYear`
   (FR-001, NFR-004).
5. **Given** a stored publication with DOI `10.1234/test`, **When** the user creates another
   publication with DOI `https://doi.org/10.1234/TEST`, **Then** the system responds 409
   Conflict with a Problem Details body, and no second publication is stored (NFR-001).
6. **Given** a publication with DOI `HTTPS://DOI.ORG/10.1234/TEST`, **When** the user creates
   it, **Then** the DOI is stored and returned as `10.1234/test` (NFR-001).

---

### User Story 2 - View a publication (Priority: P1)

A researcher retrieves one publication by its identifier and sees all its details, with the
authors in their original order and its keywords.

**Why this priority**: Viewing is how the user (and every test) confirms that data was stored
correctly; it is needed together with Story 1 for a minimal working product.

**Independent Test**: Create a publication with three authors, retrieve it by ID, and check
that every field matches and the authors appear in the submitted order.

**Acceptance Scenarios**:

1. **Given** a stored publication with authors A, B, C (in that order), **When** the user
   retrieves it by ID, **Then** the system responds 200 with the full publication and the
   authors in the order A, B, C (FR-003, NFR-002).
2. **Given** no publication with ID 999, **When** the user retrieves ID 999, **Then** the
   system responds 404 with a Problem Details body (FR-003, NFR-004).

---

### User Story 3 - Update a publication (Priority: P2)

A researcher corrects or completes a publication by sending its full new content; the stored
publication is replaced with it.

**Why this priority**: Corrections matter, but a collection is useful even before edits are
possible.

**Independent Test**: Create a publication, update it with a different title, author list and
keywords, then retrieve it and check that only the new values are present.

**Acceptance Scenarios**:

1. **Given** a stored publication, **When** the user updates it with valid new content,
   **Then** the system responds 200 with the updated publication; authors and keywords are
   fully replaced by the submitted lists, the update timestamp changes, and the ID, source and
   creation timestamp stay unchanged (FR-004, NFR-003).
2. **Given** a stored publication, **When** the user updates it with invalid content (e.g.
   blank title, no authors, future year), **Then** the system responds 400 with violations, the
   same as on create, and the stored publication is unchanged (FR-004, NFR-004).
3. **Given** no publication with ID 999, **When** the user updates ID 999, **Then** the
   system responds 404 with a Problem Details body (FR-004, NFR-004).
4. **Given** two stored publications P1 and P2 with different DOIs, **When** the user updates
   P2 with P1's DOI, **Then** the system responds 409 Conflict and P2 is unchanged (FR-004,
   NFR-001).
5. **Given** a stored publication at version 0, **When** user X updates it sending version 0
   and afterwards user Y updates it also sending version 0, **Then** X's update succeeds and
   returns version 1, and Y's update responds 409 Conflict with a Problem Details body and does
   not change the publication (FR-004, NFR-004).

---

### User Story 4 - Delete a publication (Priority: P2)

A researcher removes a publication that no longer belongs in the collection.

**Why this priority**: Needed to keep the collection clean, but not needed to add or read data.

**Independent Test**: Create a publication, delete it, then retrieve it and get 404.

**Acceptance Scenarios**:

1. **Given** a stored publication, **When** the user deletes it, **Then** the system responds
   204 No Content, and a following retrieval of that ID responds 404 (FR-005).
2. **Given** no publication with ID 999, **When** the user deletes ID 999, **Then** the system
   responds 404 with a Problem Details body (FR-005, NFR-004).

---

### Edge Cases

- **Abstract too long**: an abstract over 10,000 characters is rejected with 400 and a
  violation for `abstractText` (FR-001).
- **Author without name**: an author entry with a blank name is rejected with 400 (FR-001).
- **ORCID format**: `0000-0001-1234-567X` is accepted; `1234`, `0000-0001-1234-567Y` and
  `0000000112345678` are rejected with 400 and a violation for that author's ORCID (FR-001).
- **Repeated author**: two authors with the same name in one publication are accepted and kept
  as two entries; two authors with the same ORCID in one publication are rejected with 400
  (FR-001).
- **Missing year**: a publication without a year is rejected with 400 (FR-001).
- **Year boundary**: 1900 and the current year are accepted; 1899 and current year + 1 are
  rejected with 400 (FR-001).
- **DOI variants**: `10.1234/ABC`, `https://doi.org/10.1234/abc` and
  `HTTPS://DOI.ORG/10.1234/ABC` are the same DOI (NFR-001). Only the `https://doi.org/` prefix
  is removed; other forms such as `http://doi.org/…`, `https://dx.doi.org/…`, `doi.org/…` or
  `doi:…` are not recognized and are rejected with 400 by the DOI format check (FR-001).
- **Empty optional value**: DOI `""`, journal name `"   "`, abstract `""` or ORCID `""` is
  rejected with 400 and a violation for that field; leaving the field out or sending `null` is
  accepted (FR-001).
- **No DOI**: several publications without a DOI may exist; uniqueness applies only to
  publications that have one (FR-001, NFR-001).
- **Update keeps own DOI**: updating a publication with its own (unchanged) DOI is not a
  conflict (FR-004, NFR-001).
- **Update without version**: an update that omits the version number is rejected with 400
  (FR-004).
- **Keyword case**: keywords differing only in letter case (e.g. `Attention`, `attention`)
  are treated as the same keyword and returned in lowercase (FR-001).
- **Malformed request**: a request body that is not valid JSON, or an ID that is not a number,
  is rejected with 400 and a Problem Details body (NFR-004).
- **Unexpected failure**: any unexpected internal error responds 500 with a Problem Details
  body that does not expose internal details (NFR-004).

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001** (Create publication manually): The system MUST let a user create a publication
  with: title (required, not blank), abstract (optional, max 10,000 characters), authors (at
  least one; each with a required name and an optional ORCID in the format
  `NNNN-NNNN-NNNN-NNNX`, where N is a digit and X a digit or `X`, not repeated within the same
  publication; kept in the submitted order), DOI (optional, unique if provided), publication
  year (required, whole number from 1900 up to and including the current year), journal name
  (optional) and keywords (optional list of strings). The system MUST return the saved
  publication with a generated ID (201 Created). An optional field is either left out (or
  `null`) or filled in: an empty or whitespace-only value for DOI, journal name, abstract or
  ORCID MUST be rejected with 400. Invalid input MUST be rejected with 400 and one violation
  per invalid field.
- **FR-003** (View publication): The system MUST return a publication by its ID with all
  fields, its authors in order and its keywords (200). An unknown ID MUST respond 404.
- **FR-004** (Update publication): The system MUST let a user replace a publication by ID
  with the same fields and the same validation as FR-001, and return the updated publication
  (200). Authors and keywords are fully replaced by the submitted lists. An unknown ID MUST
  respond 404. Every publication carries a version number, returned on create, view and
  update; an update MUST include the version the user last saw. If it is not the current
  version, the update MUST be rejected with 409 Conflict and the stored publication left
  unchanged; a successful update increases the version by one. A missing version MUST be
  rejected with 400.
- **FR-005** (Delete publication): The system MUST let a user delete a publication by ID and
  respond 204 No Content. An unknown ID MUST respond 404.

### Non-Functional Requirements

- **NFR-001**: The DOI MUST be stored normalized — lowercase, with any `https://doi.org/`
  prefix (in any letter case) removed — and MUST be unique among stored publications,
  enforced by the data store itself and not only by the application. Creating or updating a
  publication with a DOI that already belongs to another publication MUST respond 409
  Conflict.
- **NFR-002**: The order of a publication's authors MUST be preserved exactly as submitted
  and returned in that order.
- **NFR-003**: Each publication MUST record its source (`MANUAL` or `CROSSREF`) and its
  creation timestamp; publications created through this feature have source `MANUAL`. The
  creation timestamp and source MUST NOT change on update; an update timestamp MUST reflect
  the last change.
- **NFR-004**: All error responses MUST use the RFC 7807 Problem Details format with a
  consistent structure (`type`, `title`, `status`, `detail`, `instance`); validation errors
  MUST additionally list `violations` as `field` + `message` pairs.

### Key Entities

- **Publication**: a research work in the collection. Attributes: ID, title, abstract, DOI,
  publication year, journal name, source (`MANUAL`/`CROSSREF`), creation and update
  timestamps, version number (starts at 0, +1 per successful update). Has an ordered list of
  authors and a set of keywords.
- **Author**: a person credited on a publication. Attributes: name, optional ORCID. Author
  entries belong to one publication and are never merged across publications, even when name
  or ORCID match; creating, updating or deleting one publication never changes another
  publication's authors. Its position in the author list is part of that publication.
- **Keyword**: a lowercase term describing a publication; the same keyword can describe many
  publications.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Every acceptance scenario in this spec has at least one automated test that
  references its requirement ID, and all of them pass (Constitution II, VIII).
- **SC-002**: A publication created and then retrieved returns 100% of submitted field values
  unchanged, apart from the documented normalizations (DOI, keyword case).
- **SC-003**: Authors are returned in the submitted order in 100% of create/retrieve and
  update/retrieve round trips.
- **SC-004**: It is impossible to end up with two stored publications sharing the same
  normalized DOI, including when the data store is written to directly.
- **SC-005**: 100% of error responses (400, 404, 409, 500) follow the same Problem Details
  structure.
- **SC-006**: A user can complete create → view → update → delete for one publication through
  the interactive API documentation in under 5 minutes without reading the code.

## Assumptions

- **Scope**: only FR-001, FR-003, FR-004, FR-005 and NFR-001 to NFR-004. DOI import (FR-002),
  search (FR-006, NFR-005) and AI keyword suggestions (FR-007) are later features. The
  `CROSSREF` source value exists now so later features need no data change, but nothing in
  this feature sets it.
- **No authentication**: there is no login or user separation (Constitution III); every
  client sees and edits the same collection.
- **Full replacement on update**: update is a full replacement (all fields sent), not a
  partial patch.
- **Field limits**: title max 500 characters, journal name max 500, author name max 300,
  keyword max 200 (from the stakeholder data model). An ORCID's length is fixed by its format
  (19 characters).
- **DOI format**: after normalization, a DOI must start with `10.` and contain a `/`;
  anything else is rejected with 400.
- **Keywords**: stored and returned in lowercase; duplicates in one request collapse into one
  keyword; blank keywords are rejected with 400.
- **Delete**: deleting a publication removes its authors and its keyword links; keywords are
  not visible on their own, so no separate keyword cleanup behaviour is specified. Delete has
  no version check: if someone deletes a publication another user is editing, that user's
  update responds 404.
- **No trimming**: text values are stored exactly as sent, including leading or trailing
  spaces (SC-002); a DOI with surrounding spaces fails the DOI format check.
- **No list limits**: there is no maximum number of authors or keywords per publication.
- **Server-owned fields**: `id`, `source`, timestamps and `version` sent by the client on
  create are ignored; the system sets them.
- **Dependencies**: the Phase 1 setup (running service, database, health check, interactive
  API documentation) is in place.
