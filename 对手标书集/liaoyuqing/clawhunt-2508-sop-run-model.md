# SOP run / task / step-feedback model (work item 2508)

Reference implementation of the SOP execution model for a membership-space platform:
three tables (`sop_run`, `sop_task`, `sop_feedback`), one Alembic migration, a thin
domain service, and an acceptance suite that drives the migrated schema.

Stack: Python 3.11+, SQLAlchemy 2.0, Alembic, PostgreSQL 16 (verified against 15.19),
FastAPI for the thin HTTP surface. Everything is fictional test data.

---

## 1. Dependencies and how to run it

### What you need

* Python **3.11+** (developed and verified on 3.11.9)
* A database: **PostgreSQL 13+** is the target; **SQLite is supported** so the project can
  be run with no server at all
* The packages in `requirements.txt`

Nothing else. No external service, no API key, no network access at run time. The S2-CRM
dependency is a stub (see §5).

### Install

```bash
python -m venv .venv
. .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Configure (environment variables only)

The only setting is the database URL. It is read from the environment and has **no
default in the code** — a migration run without it fails immediately rather than
connecting somewhere unexpected:

```bash
# PostgreSQL (target platform)
export DATABASE_URL="postgresql+psycopg://<user>:<password>@<host>:5432/<dbname>"

# or SQLite, no server needed
export DATABASE_URL="sqlite+pysqlite:///./sop.db"
```

`TEST_DATABASE_URL` overrides `DATABASE_URL` for the test suite; point it at a
**disposable** database, because the test session downgrades and upgrades the schema.

### Apply the migration

```bash
python -m alembic upgrade head      # create the three tables
python -m alembic downgrade base    # drop them again
```

Expected tail of `upgrade head`:

```
INFO  [alembic.runtime.migration] Running upgrade  -> 04a0d9c4ecba, sop run task feedback
```

### Run the tests

```bash
python -m pytest -q
```

Expected tail:

```
73 passed in 32.82s
```

### One command that runs everything

```bash
python scripts/verify_all.py
```

It performs downgrade → upgrade → downgrade → upgrade, then the test suite, then the
reverse control (§4), and writes the raw output of each step into `docs/checks/`.
It never prints the connection string: every captured line is scrubbed of inline
credentials before being written. Expected tail:

```
database: postgresql
  downgrade    exit=0
  upgrade      exit=0
  downgrade2   exit=0
  upgrade2     exit=0
  pytest       exit=0
  reverse      exit=0
VERIFY-OK: all steps exited 0
```

### Optional: exercise the model without tests

```bash
python scripts/seed_demo.py
```

Prints two runs against the same business object: the first completed, the second started
afterwards (criterion 4 in one screen).

### Optional: the HTTP surface

```bash
uvicorn app.api:app --reload
```

`POST /sop/runs` returns 201 with the new run, or **409** when a running instance already
exists for that lineage and object. `GET /sop/tasks?assignee_id=...` serves the work-queue
read path the composite index is built for.

---

## 2. Data model

### Shared columns

Every business table carries the platform-wide column set: `id` (UUID),
`org_id`, `site_id`, `created_at`, `created_by`, `updated_at`, `deleted_at`
(soft delete). Rows are never physically deleted by the application; queries filter
`deleted_at IS NULL`.

### `sop_run` — one execution of a template against one object

| Column | Type | Notes |
| --- | --- | --- |
| `template_id` | UUID | the template revision that was published |
| `lineage_id` | UUID | groups all versions of one logical template |
| `version_no` | int ≥ 1 | which revision this run executed |
| `snapshot` | JSONB | the **frozen** step set; later template edits cannot change a started run |
| `biz_object_type` | varchar | `company / contact / membership / event / opportunity / visit / handoff_ticket / staff` |
| `biz_object_id` | UUID | opaque reference into S2-CRM |
| `status` | varchar | `running / completed / cancelled` |
| `trigger_source` | varchar | event id, schedule batch or the manual initiator |
| `started_at` / `finished_at` | timestamptz | |
| `cancel_reason` | varchar | required when `status = 'cancelled'` |
| `metrics` | JSONB | free-form run statistics |

### `sop_task` — one step instance

`run_id`, `step_seq`, `assignee_id`, `delegate_id`,
`status` (`todo / in_progress / done / skipped / blocked / cancelled`),
`due_at`, `started_at`, `done_at`, `output` (JSONB), `checklist_state` (JSONB),
`skip_reason`, `block_reason`, `escalation_level` (0/1/2), `reassigned_from`.

### `sop_feedback` — improvement notes on a single step

`lineage_id`, `version_no`, `step_seq`, `run_id`, `author_id`,
`type` (`unclear / not_applicable / better_way`), `content`,
`status` (`open / accepted / rejected`), `handler_id`, `reply`, `target_version`.

### Indexes

| Index | Columns | Purpose |
| --- | --- | --- |
| `ix_sop_task_assignee_status_due` | `(assignee_id, status, due_at)` | "my work, in due-date order" |
| `ix_sop_task_site_status` | `(site_id, status)` | site-scoped boards |
| `ix_sop_run_site_status` | `(site_id, status)` | site-scoped run lists |
| `uq_sop_run_running_per_object` | `(org_id, lineage_id, biz_object_type, biz_object_id)` **WHERE** `status = 'running' AND deleted_at IS NULL` | one live instance per object |

### Design decisions

**Why a partial unique index rather than a flag column.** The rule is "at most one
*running* instance per lineage and object" — a historical predicate, not a stored
attribute. Encoding it as a partial index means the database itself enforces it:
there is no window in which two live rows can exist, nothing to reset when a run
finishes, and no trigger to keep in sync. The `WHERE` clause also includes
`deleted_at IS NULL`, so soft-deleting a live run releases the slot instead of
blocking the object forever.

**Why VARCHAR + CHECK instead of native ENUM.** Adding a value to a native PostgreSQL
ENUM is its own DDL migration and cannot run inside some transactions; relaxing a CHECK is
one line. The allowed sets live in `app/models/enums.py` and are imported by the models,
which renders them into the constraint text — the model, the migration and the tests
cannot drift apart.

**Why the snapshot duplicates the template.** A run must keep executing the steps that
existed when it started. Storing the frozen set on the row (rather than joining to the
live template) makes that guarantee structural, and `freeze_snapshot()` deep-copies so
caller-side mutation of the input cannot leak in.

**Timestamps come from one clock.** `started_at` / `finished_at` are both written by the
service layer from `utcnow()`. Mixing an application clock with a database `now()`
default would let clock skew between the application host and the database violate the
`finished_at >= started_at` invariant — this was observed during development and fixed.

---

## 3. Acceptance criteria — what was verified and where

Each row: the criterion as written by the buyer, the implementation it rests on, the
tests that exercise it, and how to re-run just that evidence.

### AC1 — 迁移 upgrade / downgrade 均成功

* Implementation: `migrations/versions/04a0d9c4ecba_sop_run_task_feedback.py:20` (`upgrade`)
  and `:118` (`downgrade`).
* Tests: `tests/test_ac1_migration.py` — 6 tests. They assert the three tables exist after
  `upgrade head`, that the four required indexes and the CHECK constraints are present,
  that the uniqueness index really is **partial** (the predicate is read back from
  `pg_index.indpred` on PostgreSQL and from `sqlite_master` on SQLite), and that
  `downgrade base` removes everything and a second `upgrade head` restores it.
* Re-run:

  ```bash
  python -m alembic downgrade base && python -m alembic upgrade head && python -m pytest -q tests/test_ac1_migration.py
  ```

  Expected: `6 passed`.

### AC2 — 同一模板对同一业务对象插入第二个 running 实例被部分唯一索引拒绝

* Implementation: `app/models/sop.py:98-106` (index definition, both dialects) — rendered
  into the migration at `migrations/versions/04a0d9c4ecba_sop_run_task_feedback.py:52`.
  The service maps the resulting `IntegrityError` to `DuplicateRunningRunError` in
  `app/services/sop_runs.py`.
* Tests: `tests/test_ac2_partial_unique.py` — 8 tests. Crucially, the negative case is run
  **twice**: once through the service and once as a raw table insert, so the test proves
  the *index* rejects the row rather than a Python guard. The error's constraint name is
  asserted, so a different constraint cannot be mistaken for this one.
* Re-run:

  ```bash
  python -m pytest -q tests/test_ac2_partial_unique.py
  ```

  Expected: `8 passed`.

### AC3 — 各状态字段写入非法值被 CHECK 约束拒绝

* Implementation: `app/models/sop.py:74` (`ck_sop_run_status`), `:76`
  (`ck_sop_run_biz_object_type`), `:159` (`ck_sop_task_status`), `:161`
  (`ck_sop_task_escalation_level`), `:216` (`ck_sop_feedback_type`), `:217`
  (`ck_sop_feedback_status`); allowed values in `app/models/enums.py:24-38`.
* Tests: `tests/test_ac3_check_constraints.py` — 16 test functions expanding to 52 cases.
  Every illegal value asserts the **name of the CHECK constraint** that fired, so the
  rejection is proven to be a CHECK and not a NOT NULL or a type error. Every legal value
  has a positive control, so a constraint that rejected everything would fail the suite.
  Cross-column rules are covered too: `completed` requires `finished_at`, `running` must
  not have one, `done` requires `done_at`, non-`done` must not have one.
* Re-run:

  ```bash
  python -m pytest -q tests/test_ac3_check_constraints.py
  ```

  Expected: `52 passed`.

### AC4 — 实例完成后可以再为同一对象创建新实例

* Implementation: same partial index — a row whose `status` is no longer `running` is
  outside the predicate and therefore no longer occupies the slot. Service entry points:
  `app/services/sop_runs.py:143` (`complete_run`), `:155` (`cancel_run`), `:168`
  (`soft_delete_run`).
* Tests: `tests/test_ac4_new_instance_after_completion.py` — 7 tests. All three exits from
  the running state (completed, cancelled, soft-deleted) are covered, plus a repeated
  cycle (run → complete → run → complete → run), a check that history is preserved rather
  than overwritten, and a check that the new instance gets its own snapshot and task rows.
* Re-run:

  ```bash
  python -m pytest -q tests/test_ac4_new_instance_after_completion.py
  ```

  Expected: `7 passed`.

### Measured numbers

| Item | Value |
| --- | --- |
| Python files | 24 |
| Test files | 7 (`conftest.py`, `helpers.py`, 4 AC modules, `__init__.py`) |
| Test functions | 37 |
| Collected test cases | **73** |
| Suite result on PostgreSQL 15.19 | `73 passed in 32.82s` |
| Suite result on SQLite 3.45.1 | `73 passed in 5.78s` |
| Migration revision | `04a0d9c4ecba` |
| Tables created | 3 |
| Log files committed | 21 (7 per dialect plus the latest top-level set) |

Every number above was produced by running the commands, and the raw output is committed:
`docs/checks/postgresql/` and `docs/checks/sqlite/` hold `pytest.log`,
`alembic-upgrade.log`, `alembic-downgrade.log`, the second round trip, and
`reverse-control.log`.

---

## 4. Reverse control — proof the suite can fail

A green suite only shows the code does not crash. `scripts/reverse_control.py` builds two
throwaway tables with identical columns: one with the **partial** index, one with a plain
unique index over the same four columns. Then it inserts the same two sequences into both.

Observed output (`docs/checks/reverse-control.log`):

```
sequence A — second RUNNING row for the same object
  partial index : first=ACCEPTED second=REJECTED
  naive   index : first=ACCEPTED second=REJECTED

sequence B — a second FINISHED row for the same object (acceptance criterion 4)
  partial index : first=ACCEPTED second=ACCEPTED
  naive   index : first=ACCEPTED second=REJECTED

CONTROL-OK: the partial predicate is what makes AC2 and AC4 both hold.
```

Sequence B is the load-bearing one: with a non-partial index, finishing an instance would
permanently block the object, so AC4 would fail. The control therefore demonstrates that
the tests are measuring the partial predicate itself, not merely the presence of *some*
unique index.

---

## 5. S2-CRM integration point

This work item depends on S2-CRM for the core business objects. That service is delivered
by another work item and was not available, so the dependency is a **stub**, as the
specification allows.

The port is `app/integrations/crm_port.py`:

* `CrmPort` — a `Protocol` with exactly two methods: `object_exists(object_type, object_id)`
  and `object_label(object_type, object_id)`.
* `InMemoryCrmStub` — the implementation in use. Register an object and it reports as
  existing; anything else is treated as absent, so the dangling-reference path is
  testable without a network call.
* `get_crm_port()` — **the single wiring point**. Replace its body with the real client
  once S2-CRM exists; no other file changes.

The SOP engine deliberately stores only `biz_object_type` + `biz_object_id` and resolves
the object at display time (`GET /sop/runs/{id}` calls `object_label`). No CRM data is
duplicated into these tables.

---

## 6. Repository layout

```
app/
  config.py              environment-only configuration
  db.py                  engine / session helpers
  api.py                 thin FastAPI surface over the models
  models/
    base.py              declarative base, naming conventions, shared columns
    enums.py             allowed value sets, imported by models and tests
    sop.py               SopRun / SopTask / SopFeedback
  services/
    sop_runs.py          start / complete / cancel / soft-delete
  integrations/
    crm_port.py          S2-CRM port + stub, and the single wiring point
migrations/
  env.py                 DATABASE_URL from the environment only
  versions/04a0d9c4ecba_sop_run_task_feedback.py
tests/
  conftest.py            schema built by running the real migration
  helpers.py             dialect-neutral fixtures for the negative tests
  test_ac1_migration.py
  test_ac2_partial_unique.py
  test_ac3_check_constraints.py
  test_ac4_new_instance_after_completion.py
scripts/
  verify_all.py          migration round trip + suite + reverse control, logs to docs/
  reverse_control.py     the control described in §4
  seed_demo.py           fictional demo data
docs/checks/
  postgresql/            raw evidence logs, PostgreSQL run
  sqlite/                raw evidence logs, SQLite run
```

---

## 7. Portability note

The suite runs on PostgreSQL and on SQLite. The only intentional difference is how the
partial index reports a violation: PostgreSQL names the index
(`uq_sop_run_running_per_object`), SQLite lists the indexed column tuple. Both are
accepted in `_is_running_unique_violation()` (`app/services/sop_runs.py`) and in
`tests/helpers.py`, and the mapping is documented there. PostgreSQL is the target
platform; SQLite exists so the project can be verified on a machine with no database
server.

## 8. Data and confidentiality

All identifiers, names and step titles in the repository are generated at run time or
written as generic placeholders. No real person, company or member appears anywhere. No
credential is stored in the repository: the database URL comes from the environment, and
`scripts/verify_all.py` scrubs inline credentials out of every log line it writes.
