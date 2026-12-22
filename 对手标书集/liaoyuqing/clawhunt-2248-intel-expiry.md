# Intel briefing expiry service

Sweep job and read models for the intelligence briefing module: items go offline
when their deadline passes (or when they age out), unpublished drafts lose them,
the published feed stops serving them, and a supervisor can put a wrongly
expired item back.

Stack: Python 3.11, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL 16, APScheduler.

## What it does

| Requirement | Where |
| --- | --- |
| Daily job at 00:30 Asia/Shanghai, idempotent, per-tenant counters | `intel_expiry/scheduler.py`, `intel_expiry/services/sweep.py` |
| Expiry rules (deadline kinds, 180-day age limit, configurable) | `intel_expiry/services/eligibility.py` |
| Draft eviction with a recorded reason, published issues frozen and badged | `intel_expiry/services/sweep.py`, `intel_expiry/services/queries.py` |
| `GET /api/intel/published-items` hides expired by default | `intel_expiry/api/routes.py` |
| Pending reminders of expired items are cancelled | `intel_expiry/services/sweep.py`, `intel_expiry/services/reminders.py` |
| Deadline edit re-decides at once, supervisor restores | `intel_expiry/services/restore.py` |
| Audit trail of every transition | `intel_expiry/models.py` (`audit_log`), `intel_expiry/services/audit.py` |

## Dependencies

Runtime: FastAPI, Uvicorn, SQLAlchemy 2, psycopg 3, Alembic, APScheduler, Pydantic.
Tests: pytest, httpx (FastAPI TestClient).

```
python -m pip install -r requirements.txt
```

Expected output: pip resolves the pinned versions and ends with
`Successfully installed ...` (no build step, all wheels).

## Configuration

Everything is read from the environment at start-up; there is no config file and
no credential in the repository. Values are parsed in `intel_expiry/config.py`.

| Variable | Meaning | Default |
| --- | --- | --- |
| `INTEL_DATABASE_URL` | SQLAlchemy URL of the PostgreSQL 16 database | none, required |
| `INTEL_REDIS_URL` | reserved for the reminder channel worker | none |
| `INTEL_EXPIRE_AGE_DAYS` | days after `published_on` before an undated item goes offline (alias: `INTEL_AGE_LIMIT_DAYS`) | `180` |
| `INTEL_EXPIRE_HOUR` / `INTEL_EXPIRE_MINUTE` | local time of the daily run | `0` / `30` |
| `INTEL_TIMEZONE` | business timezone of the schedule | `Asia/Shanghai` |
| `INTEL_SCHEDULE_ENABLED` | set to `false` to serve HTTP without the cron job | `true` |
| `INTEL_ALEMBIC_SCHEMA` | optional schema for a migration run | none (public) |

Set the URL for the current shell, for example:

```
$env:INTEL_DATABASE_URL = "postgresql+psycopg://<user>:<password>@<host>:<port>/<database>"
```

The test suite uses `INTEL_TEST_DATABASE_URL` and creates a throwaway schema per
run, so it never touches application tables.

## Database

Apply the schema with Alembic:

```
python -m alembic upgrade head
```

Expected output ends with `Running upgrade  -> 0001_intel_schema, intel briefing
schema`. Six tables are created: `intel_items`, `intel_briefings`,
`intel_briefing_items`, `intel_reminders`, `intel_expiry_runs`, `audit_log`.
Every one of them carries `id`, `org_id`, `site_id`, `created_at`, `created_by`,
`updated_at`, `deleted_at`. `downgrade base` removes them again.

## Running the service

```
python -m uvicorn intel_expiry.main:app --host <bind-host> --port <port>
```

On start-up the app registers `intel.expire_items` on a cron trigger at 00:30 in
`Asia/Shanghai`. The job takes a PostgreSQL advisory lock, so two workers never
sweep at the same time, and it is idempotent anyway.

Run one sweep by hand:

```
python scripts/run_sweep.py --as-of 2026-12-04 --trigger manual
```

Expected output: one JSON object per tenant with `expired_count`,
`reason_counts`, `draft_removed_count`, `reminder_cancelled_count`, then
`SUMMARY orgs=1 expired_total=2 as_of=2026-12-04`.

Inspect the registered job without serving traffic:

```
python scripts/show_schedule.py
```

Expected output includes `cron=cron[hour='0', minute='30']`,
`timezone=Asia/Shanghai` and a `next_run` on the following midnight-plus-30.

## HTTP surface

Tenant and actor come from the gateway headers `X-Org-Id`, `X-Site-Id`,
`X-User-Id` and `X-Role` (`supervisor` or `admin` may confirm a restore).

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/intel/published-items` | feed for other modules; `include_expired=true` gives history |
| GET | `/api/intel/briefings/{id}/draft` | draft members plus the removal log |
| GET | `/api/intel/briefings/{id}/candidates` | live "this week" pool |
| POST | `/api/intel/tasks/expire-items` | run the sweep now (`as_of` override for replays) |
| GET | `/api/intel/tasks/expire-items/runs` | recent run records and counters |
| PATCH | `/api/intel/items/{id}/deadline` | edit the deadline, immediate re-decision |
| POST | `/api/intel/items/{id}/restore` | supervisor confirmation |
| GET | `/api/intel/items/{id}/audit` | transition history of one item |

## Expiry reasons

Every transition stores one `expire_reason`; the rows of `intel_expiry_runs`
carry the distribution in `reason_counts`.

| Reason | Rule | Restorable |
| --- | --- | --- |
| `submission_deadline` | `deadline_type='submission'` and `deadline < as_of` | yes, once the deadline is in the future and a supervisor confirms |
| `effective_until` | `deadline_type='effective_until'` and `deadline < as_of` | same as above |
| `age_limit` | no deadline and `published_on + age_limit_days <= as_of` | no: the item has no deadline to move, so it stays offline |

## Tests

```
python -m pytest -v
```

Expected tail: `45 passed` and exit code 0. The suite needs a reachable
PostgreSQL 16 (`select version()` must start with `PostgreSQL 16`); it creates and
drops its own schema. Nothing is written to the schema the service uses.

## Verification of the acceptance criteria

```
python scripts/verify_ac.py --schema intel_ac_2248 --out docs/checks/ac-states.log
```

Writes one `AC | check | expected | actual | evidence | PASS` line per assertion,
seeds a demo tenant, runs the sweep twice and prints `SUMMARY checks=28
failures=0`; the exit code is 0 only when nothing failed.

## Layout

```
intel_expiry/            application package (config, models, scheduler, api, services)
alembic/versions/        schema migrations
scripts/                 ops CLI: run_sweep, show_schedule, seed_demo, verify_ac, inspect_schema
tests/                   pytest suite on a real PostgreSQL 16
docs/checks/             raw evidence produced by the commands above
```

## Design notes

* **Boundary.** An item expires when `deadline < as_of`: a deadline equal to the
  business date is still due today. The undated rule is `published_on +
  age_limit_days <= as_of`.
* **Idempotency.** A run is keyed by `(org_id, business date, trigger)` and each
  item is compared with its target state before it is written, so a second run on
  the same day writes nothing and reports zero in every counter.
* **History is frozen.** A published briefing keeps exactly the items it was sent
  with; the workbench derives the "expired" badge from the item's current status.
  Only drafts and the live candidate pool are edited.
* **Reminders.** A pending reminder of an item that just went offline is
  cancelled inside the same transaction; the dispatcher re-reads the item under
  `FOR UPDATE`, so a reminder cannot slip out after the expiry commits.
* **Restore.** An employee extending a deadline only raises a restore request;
  the item returns to `approved` once a supervisor confirms it.

## Integration points

* Tenant headers are produced by the platform gateway; this module only consumes
  them and never mints identities.
* `GET /api/intel/published-items` is the contract other modules call; the shape
  is fixed by `Money`-free, date-ISO strings and stable keys.
* The reminder channel worker is external. It must call `claim_and_send` from
  `intel_expiry/services/reminders.py` instead of sending directly, otherwise the
  guard between "expire" and "send" is bypassed.

## Known limits

* One sweep covers all tenants in a single transaction batch per tenant; at the
  scale of this deployment (about a hundred member companies) that is a few
  thousand rows, and no batching is implemented.
* The advisory lock is a single global key: workers do not sweep tenants in
  parallel on purpose, which keeps the counters easy to reason about.
* `intel_expiry_runs` keeps one row per tenant per business date; a replay of an
  older date overwrites that day's counters by design.
