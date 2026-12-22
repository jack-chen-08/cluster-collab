# Academy Learning Record Correction API

Back-office service for the member-space platform: operators correct a single
academy learning record, or backfill a whole class in one call. Every accepted
change re-syncs the member profile, and every change is written to an
append-only audit trail with the before and after values.

Ticket: S6-ACAD-028 (membership space platform, back-office learning-record
backfill and correction).

## Contents

- [Endpoints](#endpoints)
- [Business rules](#business-rules)
- [Layout](#layout)
- [Requirements and setup](#requirements-and-setup)
- [Running the service](#running-the-service)
  - [Signed identity](#signed-identity)
- [Database migrations](#database-migrations)
- [Tests and the expected output](#tests-and-the-expected-output)
- [Acceptance criteria, one by one](#acceptance-criteria-one-by-one)
- [Integration points for neighbouring tickets](#integration-points-for-neighbouring-tickets)
- [Configuration](#configuration)
- [Scope boundaries](#scope-boundaries)

## Endpoints

| Method | Path | Permission | Purpose |
| --- | --- | --- | --- |
| PATCH | `/api/admin/academy/learning-records/{record_id}` | `academy.learning.correct` | Correct status, attended minutes and the mandatory note on one record. |
| POST | `/api/admin/academy/sessions/{session_id}/learning-records/backfill` | `academy.learning.correct` | Mark up to 200 records of one class as completed. |
| GET | `/api/admin/academy/learning-records/{record_id}` | `academy.learning.read` | Read one record inside the caller's data scope. |
| GET | `/api/admin/academy/learning-records/{record_id}/audit-trail` | `academy.learning.audit.read` | Read the audit entries of one record, oldest first. |
| GET | `/healthz` | none | Liveness probe. |

The two mutations are the delivered scope; the two reads exist so the result
of a correction (and its audit trail) can be inspected from outside without a
database console.

### Correction request

```json
{
  "status": "absent",
  "duration_min": 0,
  "correction_note": "Sign-in terminal was offline; the member confirmed absence."
}
```

`status` and `duration_min` are optional (omit to keep the stored value),
`correction_note` is always required and holds at most 200 characters.
Unknown fields are rejected, so a typo in a field name cannot silently do
nothing.

### Correction response

```json
{
  "record": { "id": "...", "status": "absent", "duration_min": 0, "corrected_by": "...", "corrected_at": "..." },
  "changed_fields": ["status", "duration_min"],
  "profile_sync": "revoke",
  "audit_log_id": "...",
  "audit_action": "academy.learning_record.correct",
  "audit_before": { "status": "completed", "duration_min": 90 },
  "audit_after": { "status": "absent", "duration_min": 0 }
}
```

### Backfill request and response

```json
{ "enrollment_ids": ["...", "..."], "correction_note": "Optional shared note" }
```

```json
{
  "session_id": "...",
  "requested": 2,
  "completed": 1,
  "skipped": 1,
  "audit_log_ids": ["..."],
  "items": [
    { "enrollment_id": "...", "outcome": "completed", "code": "completed", "profile_sync": "grant", "audit_log_id": "..." },
    { "enrollment_id": "...", "outcome": "skipped", "code": "already_completed", "profile_sync": "none", "audit_log_id": null }
  ]
}
```

The batch is all-or-nothing. Every id is checked before a single row is
written: an id that is not a learning record of this session and scope fails
the call with `422` and `code: enrollment_not_in_session` (the response lists
`missing_enrollment_ids`), and an id repeated inside one request fails it with
`422` and `code: duplicate_enrollment_id` (`duplicate_enrollment_ids`). In both
cases the transaction rolls back, so no record changes, no audit entry is
written and no profile write is attempted.

Records that are already completed are reported as `skipped` with
`already_completed` and are left untouched (no second audit entry, no second
profile write); the rest of the batch is still applied.

## Business rules

1. **The note is mandatory.** A missing, null, blank, or over-200-character
   `correction_note` is rejected with `422` before any business rule runs. The
   error body carries `code: validation_error`, the offending field names and
   the pydantic error type (`missing`, `string_too_long`, `string_too_short`).
2. **Three states, any direction.** `enrolled`, `completed` and `absent` can be
   corrected into each other; any other spelling is a `422`.
3. **Attended minutes.** `duration_min` must be between `0` and twice the
   planned length of the class. Outside that range the API answers `422` with
   `code: duration_out_of_range` and the computed bounds in `details`.
4. **Nothing to correct is an error.** If the submitted values equal the stored
   ones, the API answers `422` with `code: no_effective_change` rather than
   writing an audit entry that says nothing changed.
5. **Who wrote it and when.** Every accepted correction sets `corrected_by` and
   `corrected_at` from the resolved caller, not from the request body.
6. **Profile re-sync.** Leaving `completed` withdraws the attendance
   interaction and the `academy_attendee` / `course_completed` behaviour tags
   (`revoke`); entering `completed` writes them (`grant`); every other move
   leaves the member profile alone (`none`). The intent is returned in the
   response so a caller can see what was asked of the profile service.
7. **Thirty-day window.** Corrections stay open while the class ended at most
   30 days ago. After that an operations specialist gets `409` with
   `code: correction_window_closed` and the deadline in `details`; an
   operations supervisor is exempt and may still correct. The deadline itself
   is inclusive, and the rule applies to the backfill call as well.
8. **Audit trail.** Each accepted correction appends one entry with
   `before_snapshot` and `after_snapshot` (status, attended minutes, note,
   corrected_by, corrected_at), the actor, the role, the action name and an
   optional request id. Entries carry a per-record `sequence`, so the order
   stays correct even when several entries share a timestamp.
9. **Data scope.** Every read and write is filtered by the caller's org and
   site. A record that exists in another clubhouse answers `403` with
   `code: out_of_site_scope`; a record that does not exist answers `404`, so a
   typo is distinguishable from a wrong clubhouse without leaking the other
   site's data.
10. **One transaction per request.** The record change, the audit entry and the
    profile-sync intent are committed together or not at all; if the profile
    adapter raises, the whole call fails and nothing is persisted.
11. **Signed identity.** Requests are authenticated by an HMAC-SHA256
    signature over the identity payload (see *Signed identity* above). The
    role sits inside the signed payload, so a specialist cannot present itself
    as a supervisor by editing a header; an unverifiable request answers `401`
    before any rule or query runs.
12. **The batch is all-or-nothing.** A backfill call validates every id before
    writing, then applies the whole batch in the request's transaction. One
    unknown, out-of-scope or repeated id fails the call with `422` and leaves
    the database exactly as it was.

## Layout

```
app/
  api/            routers (learning records, audit trail, health) and dependencies
  ports/          ProfileSyncPort: the CRM seam (revoke / grant)
  config.py       settings, all values from the environment
  clock.py        Clock protocol, SystemClock, FixedClock for tests
  db.py           engine and session factory
  errors.py       ApiError hierarchy mapped to stable codes
  iam.py          principal, roles, permissions, data scope (S2-IAM seam)
  models.py       orgs, sites, members, academy_sessions, learning_records, audit_logs, profile_sync_jobs
  repositories.py data access, incl. the per-target audit sequence
  schemas.py      wire contract and its validation
  services.py     the business rules above
  factory.py      application factory with injected clock, adapter and settings
migrations/       Alembic environment and the initial revision
scripts/          generate_evidence.py: writes docs/checks/ac-evidence.log
tests/            63 tests over SQLite, the same suite runs on PostgreSQL
docs/checks/      captured output of every verification run
```

## Requirements and setup

- Python 3.11 or newer (developed and verified on 3.11.9).
- PostgreSQL 16 as the production database; SQLite is enough to run the tests.
- No other service is required to develop or test this slice.

```bash
python -m venv .venv
.venv/Scripts/activate
pip install -r requirements-dev.txt
```

`requirements.txt` pins the runtime dependencies (FastAPI, SQLAlchemy 2,
Alembic, psycopg 3, pydantic 2, uvicorn); `requirements-dev.txt` adds pytest,
httpx, ruff and mypy.

## Running the service

```bash
export ACADEMY_DB_URL="postgresql+psycopg://<credentials>@<host>:<port>/<database>"
export ACADEMY_IDENTITY_SECRET="<signing key from the secret store>"
python -m alembic upgrade head
python -m uvicorn app.main:app
```

### Signed identity

Callers do not assert who they are; they prove it. Every request carries two
headers:

| Header | Content |
| --- | --- |
| `x-identity-payload` | base64url of the canonical JSON payload |
| `x-identity-signature` | `sha256=` + HMAC-SHA256 of the canonical payload |

The payload holds `actor_id`, `org_id`, `site_id` and `role`; the canonical
encoding is JSON with sorted keys, no spaces and UTF-8 bytes, so the signature
is reproducible on any platform. The key is read from
`ACADEMY_IDENTITY_SECRET` and never stored in the repository or the database.

`app.iam.identity_headers(actor_id, org_id, site_id, role, secret)` builds the
pair for a caller that already holds the key. Verification happens before any
authorisation rule, and `hmac.compare_digest` is used so a wrong signature
cannot be found by timing. A missing header, an undecodable payload, a payload
signed with another key, or a payload whose role was edited after signing all
answer `401 unauthenticated`; a correctly signed actor whose role lacks the
required permission answers `403 permission_denied`.

Because the role is inside the signed payload, a caller holding a specialist
key cannot promote itself to `ops_supervisor` by editing the header: the
edit invalidates the signature.

## Database migrations

```bash
python -m alembic upgrade head
python -m alembic downgrade base
```

Revision `0001_academy_learning` creates `orgs`, `sites`, `members`,
`academy_sessions`, `learning_records`, `audit_logs` and `profile_sync_jobs`
with their indexes and the two uniqueness rules (one record per member per
class, one sequence number per audit target). Downgrade drops them again, so
the migration is reversible in both directions.

## Tests and the expected output

```bash
python -m pytest -q tests
```

Expected on SQLite (the default backend):

```
.......................................................                  [100%]
63 passed in 2.31s
```

The same suite also runs against a real PostgreSQL 16 server:

```bash
export ACADEMY_TEST_DB_URL="postgresql+psycopg://<credentials>@<host>:<port>/<database>"
python -m pytest -q tests
```

```
.......................................................                  [100%]
63 passed in 198.66s (0:03:18)
```

Static checks:

```bash
python -m ruff check app tests scripts migrations
python -m ruff format --check app tests scripts migrations
python -m mypy app
```

```
All checks passed!
33 files already formatted
Success: no issues found in 19 source files
```

The evidence script drives the API through a real test client and writes one
line per acceptance check:

```bash
python scripts/generate_evidence.py
```

```
checks: 40  pass: 40  fail: 0
written: docs/checks/ac-evidence.log
```

Captured runs live in `docs/checks/`:

| File | What it holds |
| --- | --- |
| `dev-pytest-sqlite.log` | the full suite on SQLite |
| `dev-pytest-pg16.log` | the same suite on PostgreSQL 16 |
| `ac-evidence.log` | 40 checks (31 across the four ACs, 9 for signed identity and batch atomicity) with expected, actual and verdict |
| `alembic-sqlite.log` | upgrade and downgrade on SQLite |
| `alembic-pg16.log` | upgrade, current, downgrade, upgrade again on PostgreSQL 16 |
| `lint-ruff.log` | ruff check and format |
| `typecheck-mypy.log` | mypy over the application package |

## Acceptance criteria, one by one

| AC | Requirement | Where it is proved |
| --- | --- | --- |
| 1 | A correction without a note answers `422` | `tests/test_ac1_correction_note.py` (8 cases: missing, null, blank, 201 characters, the accepted lengths 1/199/200, and the rejected-patch case); evidence lines `AC1` |
| 2 | `completed` to `absent` calls the profile-sync revoke | `tests/test_ac2_profile_sync.py` (6 cases) asserts `revoke.call_count == 1`, `grant.call_count == 0` and the payload; evidence lines `AC2` |
| 3 | Day 31: specialist `409`, supervisor succeeds | `tests/test_ac3_correction_window.py` (9 cases incl. day 0, day 30, one second past the deadline); evidence lines `AC3` |
| 4 | The audit entry holds the before and after status | `tests/test_ac4_audit_log.py` (5 cases, both through the repository and through the audit-trail endpoint); evidence lines `AC4` |

Two behaviours the review asked for are proved alongside the ACs:
`tests/test_identity_signature.py` (7 cases: a correctly signed control, a
wrong key, a re-signed escalated role, a missing signature, the old unsigned
headers, an undecodable payload, and the absence of a hard-coded key) and the
batch tests in `tests/test_rules_and_permissions.py` (a rejected id and a
repeated id both leave every record and the audit table untouched); evidence
lines `SAFE`.

Every evidence line is produced by an HTTP call against the assembled
application, not by calling a helper directly.

## Integration points for neighbouring tickets

Three seams are stubbed here and each is a single place to swap:

| Seam | File | Contract | Becomes |
| --- | --- | --- | --- |
| Identity, roles, data scope | `app/iam.py` | `resolve_principal(request) -> Principal`, `verify_identity(headers, secret)` and `identity_headers(...)`; permissions `academy.learning.correct`, `academy.learning.read`, `academy.learning.audit.read`; roles `ops_specialist`, `ops_supervisor` | S2-IAM: verify the platform bearer token instead of the signed payload, keep the same `Principal`, the same permission names and the same 401/403 split |
| Member-profile re-sync | `app/ports/profile_sync.py` | `revoke(ProfileRevoke)` and `grant(ProfileGrant)`, both carrying org, site, member, record, session, actor and the interaction kind `academy_attendance` | S2-CRM: call the profile service; the domain never learns how tags are stored |
| Audit sink | `app/repositories.py` (`AuditLogRepository`) | append-only rows with before and after snapshots and a per-target sequence | S2-AUDIT: forward the same entry to the central trail |

The `profile_sync_jobs` table is the outbox for the profile calls: one row per
intent is written in the same transaction as the record change, so a failed
remote call can be replayed instead of lost. Tests inject a mock through
`create_app(profile_sync=...)`, which is how the AC 2 assertion on the call
itself is possible.

## Configuration

Nothing is hard-coded; every value is read from the environment.

| Variable | Default | Meaning |
| --- | --- | --- |
| `ACADEMY_DB_URL` | local SQLite file | SQLAlchemy URL of the database |
| `ACADEMY_CORRECTION_WINDOW_DAYS` | `30` | Days after the class end during which a specialist may correct |
| `ACADEMY_BACKFILL_BATCH_LIMIT` | `200` | Maximum ids per backfill call |
| `ACADEMY_NOTE_MAX_LENGTH` | `200` | Maximum length of a correction note |
| `ACADEMY_AUTO_CREATE_SCHEMA` | `0` | Create tables at start-up (development only; migrations own the schema) |
| `ACADEMY_IDENTITY_SECRET` | none (required) | HMAC-SHA256 key that signs the identity payload; the service refuses every request with `401` while it is unset |

Credential material is never stored in the repository: the database URL comes
from the environment, and no token, account or address of an internal service
appears in the code, the tests or these notes.

## Scope boundaries

- This slice owns the two mutations and their audit and profile hooks. Class
  scheduling, enrolment, member management and the member-profile service
  itself belong to other tickets and appear here only as tables or ports.
- Authentication is implemented at the IAM seam described above against an
  HMAC-SHA256 key held in the environment. The platform's own token issuer
  (S2-IAM) replaces key distribution and rotation, not the verification logic
  or the `401`/`403` error contract. Key rotation, revocation lists and
  per-device credentials stay out of scope.
- All fixtures use invented org, site, member and actor identifiers, and the
  sample outputs above are from those fixtures.
- Redelivery of queued profile-sync jobs (the outbox drain) is not part of this
  ticket; the rows are written here and consumed by the CRM integration.
