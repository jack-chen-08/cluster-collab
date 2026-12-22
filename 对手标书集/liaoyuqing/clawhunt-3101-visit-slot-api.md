# Visit appointment back-office API

Back-office endpoints for visit slot scheduling and booking queries at a member
space: batch slot generation, slot closure with automatic booking cancellation,
a masked listing query, a roster CSV export and a manual check-in fallback.

Stack: Python 3.11+, FastAPI, SQLAlchemy 2, Alembic, SQLite for the runnable
demo and the test suite. The production target is PostgreSQL 16; the schema
module is dialect-neutral and the Alembic chain is the authoritative migration
path, so the same models run on either backend. No external service, no network
call and no third-party SDK is involved.

## Layout

```
app/
  config.py     environment-only settings
  db.py         engine, session factory, declarative base
  models.py     visit_slots / visit_bookings / visit_events / audit_logs / staff_accounts
  schemas.py    request and response models (the masking boundary)
  security.py   staff token resolution and the site_admin gate
  masking.py    name and phone masking rules
  services.py   domain logic for all five endpoints
  routers/visit_admin.py   the five HTTP routes
  migrations.py            SQLite bootstrap helper
migrations/     Alembic environment and the initial revision
scripts/        seed_demo.py, dump_openapi.py, check_ac.sh
tests/          pytest suite covering every acceptance criterion
docs/           API summary, evidence logs, check outputs
```

## Install and run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# optional: seed two fictional staff accounts and one slot with two bookings
python scripts/seed_demo.py

# serve (uvicorn default port 8000; see the console for the bound address)
uvicorn app.main:app --reload
```

OpenAPI is served at `/openapi.json` and the interactive docs at `/docs`.
A copy generated at build time lives in `docs/api/openapi.json`; the readable
summary is `docs/api/openapi-summary.md`.

Configuration comes only from environment variables:

| Variable | Default | Meaning |
| --- | --- | --- |
| `VISIT_DATABASE_URL` | `sqlite:///./var/visit_admin.db` | SQLAlchemy URL; point at PostgreSQL 16 in production |
| `VISIT_AUTO_MIGRATE` | `1` | create missing tables on startup (tests and demo only) |
| `VISIT_ADMIN_ROLE` | `site_admin` | role name that satisfies the permission gate |
| `VISIT_IAM_MODE` | `stub` | `stub` reads `staff_accounts`; `header` delegates to S2-IAM |
| `VISIT_DEFAULT_ORG_ID` | UUID literal | org scope used by the demo seed |
| `VISIT_DEFAULT_SITE_ID` | UUID literal | site scope used by the demo seed |

## Authentication and permission

Every route under `/api/site-admin/visit` resolves the caller from the
`X-Staff-Token` header. An unknown or disabled token is `401` with
`detail.code = unauthenticated` or `invalid_credential`. A known staff account
without the `site_admin` role is `403` with `detail.code = forbidden`.

`app/security.py` is the only place that reads the credential, and the role gate
is a FastAPI dependency (`require_site_admin`), so a new route cannot be added
without opting into the gate. This is the **S2-IAM integration point**: replace
`get_principal` with a call to the IAM introspection endpoint and keep the
`Principal` shape, and every route keeps working unchanged.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/site-admin/visit/slots/batch` | generate slots for a date window |
| POST | `/api/site-admin/visit/slots/{id}/close` | close a slot, cancel confirmed bookings |
| GET | `/api/site-admin/visit/bookings` | filtered, paginated booking list (masked) |
| POST | `/api/site-admin/visit/bookings/export` | roster CSV for one day, audit-logged |
| POST | `/api/site-admin/visit/bookings/{booking_no}/mark` | confirmed -> checked_in / no_show |

### Batch generation semantics

A *candidate* is one (in-range date whose weekday is selected) x (one template).
A candidate is *skipped* — never an error — when an identical
`(site_id, slot_date, start_time, end_time)` row already exists, including a row
created earlier in the same request. Dates in `skip_dates` produce no candidates
and are echoed in `skipped_dates`. The response therefore always satisfies
`created + skipped == total_candidates`. A unique constraint plus a savepoint
per insert keeps this true under concurrent writers: a lost race becomes a
skip, not a 500.

### Slot closure semantics

Closing sets `status=closed`, `close_reason`, `closed_by`, `closed_at`. Every
`confirmed` booking in that slot moves to `cancelled` with
`cancelled_reason = "时段关闭：<reason>"`, and exactly one `visit_events` row of
type `booking.cancelled` is inserted per booking. Bookings already
`checked_in`, `no_show` or `cancelled` are untouched. A repeated close is
idempotent: no new cancellations, no new events, and the original reason is
preserved.

### Masking

`visitor_name` keeps its first character and replaces the rest with `*`.
`visitor_phone` keeps only the last four digits, with the rest replaced by `*`
(an 11-digit mobile renders as `*******5678`). Masking is applied in the
serialisation layer, so storage keeps the real value while every response is
already masked. The CSV export has **no phone column at all** and uses the
masked name — a roster sheet left on a front desk cannot leak a number.

### Export and audit

Each export call writes one `audit_logs` row with action
`visit.bookings.export`, the operator, the date, the requested statuses, the
row count and the encoding. Rows can be written to disk safely with
`encoding=utf-8-sig` (default) so spreadsheet software opens Chinese text
without mojibake.

## Tests

```bash
python -m pytest tests -q
```

The suite creates a fresh SQLite file per test, seeds two staff accounts (one
`site_admin`, one without it) and asserts each acceptance criterion directly
against the database as well as the HTTP layer.

| File | Covers |
| --- | --- |
| `tests/test_ac1_batch.py` | AC-1: repeat runs skip, exact `skipped` count, skip_dates, in-request duplicates |
| `tests/test_ac2_close.py` | AC-2: two confirmed -> two cancelled + two events, idempotent re-close, no-booking close |
| `tests/test_ac3_masking.py` | AC-3: no full phone in list or CSV, helper boundaries, audit rows, pagination |
| `tests/test_ac4_permission.py` | AC-4: all five routes 403 without `site_admin`, 200 with it, no side effect on denial |
| `tests/test_extra_edges.py` | 60-day window boundary, validation, state machine, OpenAPI shape |

Captured output lives in `docs/checks/`. `scripts/check_ac.sh` regenerates the
JUnit XML, the summary log and the OpenAPI document in one go.

## Migrations

```bash
export VISIT_DATABASE_URL="postgresql+psycopg://user:pass@dbhost:5432/visit"
alembic upgrade head
```

`VISIT_AUTO_MIGRATE=0` in any environment where Alembic is the authority.

## Known limits

- The IAM integration is a stub table (`staff_accounts`). Real SSO, token
  rotation and refresh are out of scope for this ticket; `get_principal` is the
  single seam to replace.
- Cancellation events are written to an outbox table and not yet dispatched to a
  real notification channel; a dispatcher reading `visit_events` where
  `dispatched = false` is the intended follow-up.
- `POST /bookings/export` returns the CSV body in the JSON response as
  `csv_text`. A deployment behind a real file store should stream it to object
  storage and return a signed link; the row selection and masking logic would
  not change.
- Capacity is stored per slot but this ticket does not enforce a booking-time
  capacity check, because booking creation belongs to the member-facing
  mini-program endpoints, not to this back office.
