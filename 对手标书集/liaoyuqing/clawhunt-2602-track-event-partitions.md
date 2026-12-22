# track_event monthly partitions (ClawHunt ticket 2602)

A production-shaped implementation for a high-volume behavioural event table:
`track_event` is a PostgreSQL 16 declarative range-partitioned table with one
partition per UTC month, a default partition for out-of-range timestamps, a
daily maintenance job that keeps two future months ready, and an alerting path
that never lets a failure pass silently.

**PostgreSQL 16 is a hard dependency.** The acceptance criteria are about
declarative partitioning, `tableoid` routing and `pg_inherits`; none of that
exists in SQLite or in an in-process fake, so the test suite talks to a real
server and asserts against the real catalogue (see "PostgreSQL 16 is required").

## What is implemented

| Requirement | Implementation |
| --- | --- |
| Partitioned parent table, `PARTITION BY RANGE (ts)` | `migrations/versions/0001_track_event_partitioned.py` |
| One partition per UTC month, named `track_event_YYYYMM` | `app/clock.py` (`monthly_specs`), `app/partitions.py` (`PartitionMaintainer`) |
| Default partition for out-of-range timestamps | `track_event_default`, created by the migration |
| `(event, ts)`, `(contact_id, ts)`, `(anon_id)` indexes on every partition | declared on the parent; PostgreSQL clones them to each partition automatically |
| Daily job that pre-creates the current month plus two future months | `python -m app.partition_maintenance run` |
| Missing months are backfilled, existing months are validated | `PartitionMaintainer.run()` |
| Rows in the default partition raise a critical alert | `default_partition_rows` alert with sampled `ts_min` / `ts_max` |
| Job failures alert instead of staying silent | `maintenance_failed` alert, heartbeat row with `status='failed'`, exit code 1 |
| Watchdog against a dead scheduler | `check-freshness` (`maintenance_stale` / `maintenance_never_ran`) |
| Maintenance state table owned by a migration | `migrations/versions/0002_maintenance_state.py` |
| Webhook alerting is opt-in, HTTPS only, never internal | `app/alerts.py` (`validate_webhook_url`) |
| Client addresses are never stored | `app/ingest.py` stores only a salted HMAC-SHA256 `ip_hash` |

## Repository layout

```text
app/
  alerts.py               alert value object, sinks, webhook target validation
  clock.py                UTC month arithmetic and partition naming
  config.py               environment driven settings
  db.py                   SQLAlchemy engine factory
  ingest.py               write-path helpers: hashing and timestamp validation
  models.py               SQLAlchemy 2 models (read side)
  partition_maintenance.py  CLI entry point: run / check-freshness / status
  partitions.py           planning, DDL, default-partition inspection, heartbeat
  watchdog.py             freshness checks against the heartbeat table
migrations/
  env.py                  Alembic environment, URL taken from the environment
  versions/0001_track_event_partitioned.py  parent table, default partition, indexes
  versions/0002_maintenance_state.py        maintenance heartbeat table
scripts/
  collect_evidence.py     reproduces the acceptance states against a scratch database
tests/
  conftest.py             creates and drops one throw-away database per test
  support.py              schema/catalogue helpers shared by the tests
  test_migrations.py      AC4: upgrade, downgrade, schema shape, model parity
  test_partitioning.py    AC1 and AC2: planning and physical routing
  test_default_partition.py  AC3: default partition and the alerts it raises
  test_failure_alerting.py   failure paths, watchdog, webhook delivery
  test_state_table.py     the heartbeat table must come from a migration
  test_webhook_safety.py  opt-in webhook, HTTPS only, internal targets rejected
  test_ingest.py          write-path hashing and timestamp rules
docs/checks/
  pytest-verbose.log      real test output captured on the delivery machine
  pytest-quiet.log        real output of the plain `python -m pytest -q` run
  ac-states.log           real output of scripts/collect_evidence.py
```

## Table shape

The parent table has 24 columns, including the shared business columns
(`org_id`, `site_id`, `created_at`, `created_by`, `updated_at`, `deleted_at`):

```text
id uuid, event_id uuid, event text, ts timestamptz, received_at timestamptz,
ts_corrected timestamptz, contact_id uuid, anon_id text, site_id uuid, page text,
element text, props jsonb, session_id text, app_version text, device_model text,
os text, network text, sdk_version text, ip_hash char(64), org_id uuid,
created_at timestamptz, created_by uuid, updated_at timestamptz, deleted_at timestamptz
```

`PRIMARY KEY (id, ts)` is required by PostgreSQL: a unique constraint on a
partitioned table has to include the partition key. `ip_hash` is a salted
HMAC-SHA256 digest; the write path drops the raw address before the row is built.

## Partition policy

* Boundaries are UTC calendar months, half-open: `[month start, next month start)`.
* Names are `track_event_YYYYMM`, for example `track_event_202603`.
* The migration itself creates only the parent table and `track_event_default`;
  month partitions are owned by the maintenance job so that a fresh deployment
  never guesses the deployment month.
* Every run first takes an advisory lock derived from the table name, so
  concurrent cron invocations cannot race on `CREATE TABLE`.
* The job inspects `pg_inherits` / `pg_get_expr(relpartbound)` and
  * creates missing months with literal boundaries,
  * leaves correct months untouched,
  * reports a month whose existing bound does not match the calendar
    (`partition_bound_mismatch`),
  * fails loudly when a month name is occupied by a relation that is not a
    partition of `track_event`,
  * fails loudly when the default partition already holds rows for a month it is
    about to create, because PostgreSQL cannot create that partition until the
    stray rows are moved out.
* The default partition is always scanned; a non-empty default partition is a
  data-quality incident (`default_partition_rows`).

## Maintenance state

`partition_maintenance_run` is created by migration `0002_maintenance_state`
(and dropped by its `downgrade`), never by the job. The job only reads and writes
rows: if the table is missing it refuses to start with exit code `3` and prints
`run 'alembic upgrade head' first`, so a half-migrated deployment fails fast
instead of being papered over with runtime DDL.

Every run records `table_name`, `status` (`ok` / `failed`), created and existing
partitions, the sampled default-partition rows, the alert codes and the error,
plus a JSON detail blob. `python -m app.partition_maintenance status` prints that
history without touching the data plane.

## Alerting

Alerts are value objects delivered to the local sinks: a JSON line file
(`TRACK_ALERT_LOG_PATH`) and the structured log. The webhook is **off by
default**: nothing leaves the process unless `TRACK_ALERT_WEBHOOK` is explicitly
set. When it is set, the URL must use `https://` and a public host name; a
loopback, private, link-local, reserved, unspecified or single-label host is a
configuration error (exit code `3`, no delivery, no alert file entry). The target
host is logged before the POST, and a dead endpoint is logged and swallowed so
that the alert path can never crash the maintenance run or hide the original
failure.

| Code | Severity | Meaning |
| --- | --- | --- |
| `maintenance_failed` | critical | the run aborted; the report and the heartbeat carry the error |
| `partition_create_failed` | critical | `CREATE TABLE ... PARTITION OF` failed for one month |
| `partition_bound_mismatch` | critical | an existing partition covers the wrong range |
| `default_partition_rows` | critical | rows landed in the default partition (skewed client clock) |
| `default_partition_missing` | critical | the default partition was detached or dropped |
| `maintenance_lock_busy` | warning | another run already holds the advisory lock |
| `maintenance_stale` | critical | no successful run within `TRACK_FRESHNESS_MAX_HOURS` |
| `maintenance_never_ran` | critical | the heartbeat table has no successful run at all |

## Running the job

```powershell
$env:TRACK_DB_URL = "postgresql+psycopg://USER:PASSWORD@DB_HOST:5432/DBNAME"
python -m app.partition_maintenance run
python -m app.partition_maintenance check-freshness
python -m app.partition_maintenance status
```

Exit codes: `0` everything is fine, `1` the run failed, `2` the run completed but
raised critical alerts (for example rows in the default partition), `3` invalid
configuration or a missing state table. The same code is what a cron entry or a
Kubernetes CronJob needs to page on. `--dry-run` prints the plan without DDL and
`--wait-for-lock` blocks instead of skipping when another run is active.

Configuration is read from the environment only; no credentials live in the
repository:

| Variable | Default | Purpose |
| --- | --- | --- |
| `TRACK_DB_URL` | required | SQLAlchemy URL of the target database |
| `TRACK_PARTITION_TABLE` | `track_event` | parent table name |
| `TRACK_PARTITION_AHEAD_MONTHS` | `2` | future months to keep ready |
| `TRACK_FRESHNESS_MAX_HOURS` | `26` | watchdog tolerance for a daily job |
| `TRACK_DEFAULT_SCAN_LIMIT` | `1000` | rows sampled from the default partition per run |
| `TRACK_ALERT_LOG_PATH` | `var/alerts.jsonl` | JSONL alert file |
| `TRACK_ALERT_WEBHOOK` | unset (disabled) | optional JSON webhook; must be a public HTTPS URL |
| `TRACK_IP_HASH_SALT` | required by the write path | HMAC key for `ip_hash` |

## PostgreSQL 16 is required

The suite needs a server it can `CREATE DATABASE` on: every test creates a
uniquely named database, runs `alembic upgrade head`, and drops the database with
`WITH (FORCE)`. Opening a connection is the minimum bar, but the assertions are
about `relkind = 'p'`, `pg_get_partkeydef`, `pg_inherits`, `tableoid::regclass`,
`to_regclass` and `alembic_version`, so an in-process substitute cannot exercise
them.

Path A, an existing PostgreSQL 16 instance:

```powershell
# any maintenance database the account may create databases from
$env:TRACK_TEST_PG_URL = "postgresql+psycopg://USER:PASSWORD@PG_HOST:5432/postgres"
python -m pytest -q
```

Path B, a throw-away server of your own (container or VM); nothing in this
repository depends on the delivery machine:

```powershell
docker run --rm -d --name track-pg16 -e POSTGRES_PASSWORD=CHANGE_ME -p 55432:5432 postgres:16
$env:TRACK_TEST_PG_URL = "postgresql+psycopg://postgres:CHANGE_ME@PG_HOST:55432/postgres"
python -m pytest -q
# afterwards
docker rm -f track-pg16
```

Replace `PG_HOST` with the host name that resolves to that server. Without Docker,
the same two commands work against a local PostgreSQL 16 installation once the
connection URL points at it. The test run needs no database state of its own and
no network service other than PostgreSQL; it does not require any cloud API key.

## Running the tests

```powershell
python -m pytest -q
```

Real output captured on the delivery machine (`docs/checks/pytest-verbose.log`):

```text
============================= test session starts =============================
platform win32 -- Python 3.11.9, pytest-8.4.2, pluggy-1.7.0
collected 45 items

tests/test_default_partition.py::test_abnormal_timestamps_land_in_default_partition_and_alert PASSED
tests/test_default_partition.py::test_clean_default_partition_emits_no_alert PASSED
tests/test_default_partition.py::test_default_rows_block_a_new_month_partition PASSED
tests/test_default_partition.py::test_name_taken_by_an_unrelated_table_is_reported PASSED
tests/test_default_partition.py::test_missing_default_partition_is_reported PASSED
...
tests/test_state_table.py::test_unmigrated_database_fails_fast PASSED
tests/test_state_table.py::test_only_the_first_migration_is_not_enough PASSED
tests/test_state_table.py::test_migrated_database_runs_and_records PASSED
tests/test_webhook_safety.py::test_webhook_is_off_by_default PASSED
tests/test_webhook_safety.py::test_default_sink_has_no_webhook_destination PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[plain-http] PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[loopback-v4] PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[private-10] PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[private-192] PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[link-local] PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[loopback-v6] PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[loopback-name] PASSED
tests/test_webhook_safety.py::test_unsafe_webhook_targets_fail_configuration[single-label-host] PASSED
tests/test_webhook_safety.py::test_public_https_webhook_is_accepted PASSED
tests/test_webhook_safety.py::test_configured_webhook_announces_its_host PASSED

============================ slowest 10 durations =============================
8.07s call     tests/test_migrations.py::test_alembic_cli_upgrade_downgrade_upgrade
4.79s call     tests/test_state_table.py::test_migrated_database_runs_and_records
3.85s call     tests/test_state_table.py::test_only_the_first_migration_is_not_enough
3.27s setup    tests/test_default_partition.py::test_abnormal_timestamps_land_in_default_partition_and_alert
2.97s call     tests/test_failure_alerting.py::test_stale_heartbeat_alerts
2.74s call     tests/test_webhook_safety.py::test_webhook_is_off_by_default
2.66s call     tests/test_failure_alerting.py::test_failed_run_alerts_and_exits_nonzero
2.61s call     tests/test_default_partition.py::test_default_rows_block_a_new_month_partition
2.59s call     tests/test_partitioning.py::test_events_land_in_the_matching_month_partition
2.59s call     tests/test_default_partition.py::test_abnormal_timestamps_land_in_default_partition_and_alert
======================= 45 passed in 122.45s (0:02:02) ========================
```

The `...` marks the middle of the captured file (all lines are kept there). A
plain `python -m pytest -q` also passed: `45 passed in 114.45s`, exit 0, and its
tail is kept in `docs/checks/pytest-quiet.log`.

## Acceptance evidence

`python scripts/collect_evidence.py` creates a scratch database, applies the
migration and prints catalogue facts. Real output (`docs/checks/ac-states.log`):

```text
== AC1 frozen clock: current month plus two future months ==
frozen_now   : 2026-05-17T03:04:05+00:00
created      : ['track_event_202605', 'track_event_202606', 'track_event_202607']
partition    : track_event_202605 -> FOR VALUES FROM ('2026-05-01 08:00:00+08') TO ('2026-06-01 08:00:00+08')
partition    : track_event_202606 -> FOR VALUES FROM ('2026-06-01 08:00:00+08') TO ('2026-07-01 08:00:00+08')
partition    : track_event_202607 -> FOR VALUES FROM ('2026-07-01 08:00:00+08') TO ('2026-08-01 08:00:00+08')
partition    : track_event_default -> DEFAULT

== AC1 every partition carries the three required indexes ==
track_event_202605 [['anon_id'], ['contact_id', 'ts'], ['event', 'ts'], ['id', 'ts']]
track_event_default [['anon_id'], ['contact_id', 'ts'], ['event', 'ts'], ['id', 'ts']]

== AC2 inserts land in the month partition chosen by ts ==
2026-05-01T00:00:00+00:00 -> track_event_202605
2026-05-31T23:59:59+00:00 -> track_event_202605
2026-06-01T00:00:00+00:00 -> track_event_202606
2026-07-31T12:00:00+00:00 -> track_event_202607

== AC3 abnormal timestamps fall into the default partition and alert ==
1999-01-01T00:00:00+00:00 -> track_event_default
2099-12-31T23:59:00+00:00 -> track_event_default
{"code": "default_partition_rows", "severity": "CRITICAL", "details": {"rows": 2, ...}}

== webhook: off by default, HTTPS only, internal targets rejected ==
default target : None
rejected       : plain-http -> ConfigError (exit 3)
rejected       : loopback-v4 -> ConfigError (exit 3)
rejected       : private-10 -> ConfigError (exit 3)
rejected       : private-192 -> ConfigError (exit 3)
rejected       : link-local -> ConfigError (exit 3)
rejected       : loopback-v6 -> ConfigError (exit 3)
rejected       : loopback-name -> ConfigError (exit 3)
public target  : accepted, posting to host alerts.example.invalid
outbound tries : 1 (intercepted by the spy, no socket opened)

== AC4 alembic downgrade base then upgrade head ==
after down   : None
state down   : None
after up     : track_event
state up     : partition_maintenance_run
version rows : 0002_maintenance_state
```

The bound expressions above render in the server session time zone (`+08`);
the boundaries themselves are UTC month starts.

## Ingest guarantees

The write path in `app/ingest.py` is what the API layer is expected to call:

* `hash_ip(address, salt)` returns the salted HMAC-SHA256 hex digest; an empty
  salt is rejected so that a misconfigured deployment cannot store a plain hash
  that is trivially reversible for a small address space.
* `build_row(payload, salt, now)` removes the raw address, keeps only `ip_hash`,
  accepts ISO-8601, epoch seconds and epoch milliseconds, rejects naive
  datetimes, and sets `ts_corrected = received_at` when the client clock is more
  than 24 hours away from the server clock.
* Rows whose `ts` is outside the maintained months still insert successfully;
  they land in the default partition and the maintenance job reports them.

## Known boundaries

* Partition creation is DDL under an advisory lock: correct but not free. At
  event volumes where `CREATE TABLE ... PARTITION OF` becomes noticeable, the
  job can be moved to a dedicated connection with `lock_timeout`; the current
  code paths are already isolated behind `PartitionMaintainer`.
* The job samples at most `TRACK_DEFAULT_SCAN_LIMIT` rows from the default
  partition; the alert reports `rows_truncated: true` when the sample was
  capped, so the sample size is never mistaken for the exact count.
* A month partition cannot be created while rows for that month already sit in
  the default partition. The job raises `partition_create_failed` in that case
  and the operator has to move the rows first; the run does not attempt DML
  moves by itself.
* Webhook validation is literal: it rejects the address and name forms listed
  above, but it is not a DNS resolver. A public name that resolves to an
  internal address at delivery time is outside what this job can check; the
  delivery step is best effort and never retried.
* `partition_maintenance_run` is operational data of the job, not business
  history: it is truncated by operators, and `downgrade` drops it with `0002`.
* The HTTP API surface (FastAPI routers) is out of scope for this ticket; the
  ingest helpers, the schema and the job are the delivered pieces.
