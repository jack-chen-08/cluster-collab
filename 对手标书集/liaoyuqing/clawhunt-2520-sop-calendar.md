# sop-calendar

Workday calendar + relative due-time computation for the SOP engine (Stage iii,
module *SOP engine and workspace*). The package answers one question precisely:

> Given a base instant, an offset and a unit (`workday` / `work_hour` /
> `calendar_day`), what is the due instant for this site?

It ships the `sop_calendar` table, a yearly holiday CSV import command, the pure
`compute_due` engine and the tests that pin the four acceptance criteria down to
the minute. Everything runs on a plain SQLite file out of the box; PostgreSQL 16
is a connection-string change, not a code change.

---

## 1. What is in the box

```
app/
  calendar/
    core.py          pure engine: compute_due / is_workday / work_hours_between,
                     WorkProfile, CalendarClient protocol, CalendarSnapshot
    repository.py    SqlCalendarClient (SQLAlchemy-backed CalendarClient),
                     load_work_profile (per-site window lookup)
    loader.py        re-exports the two adapters above
    __init__.py      the only public surface of the package
  models/
    base.py          declarative base + id/created_at/created_by/updated_at/deleted_at
    sop_calendar.py  sop_calendar, site_work_profile
  cli/
    calendar_import.py   CSV validation + upsert + the three summary lines
    __main__.py          `python -m app.cli calendar import ...`
  config.py          WORK_START / WORK_END / WORK_BREAK / DATABASE_URL
  db.py              engine + session factory
migrations/          Alembic: 0001_sop_calendar (table + NULL-safe unique index)
data/holidays_2026.csv     sample yearly calendar, 39 rows, 6 make-up days
tests/               60 tests (4 acceptance criteria + edge cases)
docs/checks/         raw pytest and CLI logs used as delivery evidence
```

### Public API (the only names another module should import)

```python
from app.calendar import (
    CalendarClient,        # protocol: is_workday(day, site_id) / workday_flags(start, end, site_id)
    WorkProfile,           # work_start / work_end / break_start / break_end / timezone
    CalendarSnapshot,      # in-memory CalendarClient, used by tests and by callers with a cached calendar
    compute_due,           # compute_due(base_time, offset, unit, site_id=None, *, calendar=, profile=)
    is_workday,            # is_workday(day, site_id=None, calendar=None)
    work_hours_between,    # work_hours_between(start, end, calendar=None, profile=None, site_id=None)
)
```

Nothing in `app/calendar/core.py` imports SQLAlchemy, the ORM or any other
business model — a test enforces that
(`tests/test_repository.py::test_pure_package_does_not_import_sqlalchemy_or_models`).

---

## 2. Dependencies and environment

| Need | Version | Why |
| --- | --- | --- |
| Python | 3.11+ | `zoneinfo`, `datetime.UTC`, PEP 604 unions |
| SQLAlchemy | 2.0+ | `sop_calendar`, `site_work_profile`, the CLI upsert |
| Alembic | 1.13+ | the `0001_sop_calendar` migration |
| pytest | 8+ | test suite |
| `tzdata` | any | only on Windows, where the OS has no IANA database |

**Not required**: PostgreSQL, Redis, FastAPI, any API key, any network access,
any customer data. The default `DATABASE_URL` is `sqlite:///./sop_calendar.db`,
and the timezone comes from `zoneinfo.ZoneInfo("Asia/Shanghai")`, never from the
process's local time.

```bash
# from the repository root
python -m pip install -e ".[test]"      # SQLAlchemy + Alembic + pytest
# or, if you only want to run the tests without installing the project:
python -m pip install sqlalchemy alembic pytest tzdata
```

Expected output of the install: a `Successfully installed ...` line (versions
vary). Then:

```bash
python -c "from zoneinfo import ZoneInfo; print(ZoneInfo('Asia/Shanghai'))"
# -> Asia/Shanghai
```

If that raises `ZoneInfoNotFoundError` on Windows, `pip install tzdata` fixes it.

---

## 3. Run it

### 3.1 Create the schema

```bash
python -m alembic upgrade head      # or `alembic upgrade head` if the console
                                    # script is on PATH
```

Expected output (SQLite, from an empty directory):

```
INFO  [alembic.runtime.migration] Context impl SQLiteImpl.
INFO  [alembic.runtime.migration] Will assume non-transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade  -> 0001_sop_calendar, sop_calendar + site_work_profile
```

A file `sop_calendar.db` appears next to `alembic.ini`.

### 3.2 Import the yearly holiday calendar

```bash
python -m app.cli calendar import --csv data/holidays_2026.csv
```

Expected output on the first run:

```
inserted: 39
updated: 0
skipped: 0
```

Running the same command again (idempotent upsert — nothing changed):

```
inserted: 0
updated: 0
skipped: 39
```

Site-scoped import (the row is written with that `site_id`; the global rows are
untouched):

```bash
python -m app.cli calendar import --csv data/holidays_2026.csv \
    --site-id 11111111-1111-1111-1111-111111111111
```

Omit `--site-id` (or pass an empty string) for the global default calendar.

A malformed file is rejected **before** anything is written, and the message
carries the file line number:

```bash
python -m app.cli calendar import --csv /tmp/broken.csv
# import failed: line 3: is_workday must be one of 0/1/true/false, got 'maybe'
# rolled back: no rows were written
```

Exit codes: `0` success, `2` malformed CSV / missing file (nothing written).

### 3.3 Compute a due time

```python
from datetime import datetime
from zoneinfo import ZoneInfo

from app.calendar import CalendarSnapshot, WorkProfile, compute_due

SH = ZoneInfo("Asia/Shanghai")
cal = CalendarSnapshot.from_rows([
    (datetime(2026, 10, 1).date(), False),   # National Day
    (datetime(2026, 10, 10).date(), True),   # make-up working Saturday
])

print(compute_due(datetime(2026, 3, 6, 17, 0, tzinfo=SH), 2, "workday", calendar=cal))
# -> 2026-03-10 17:00:00+08:00   (Friday + 2 working days = Tuesday)
```

Reading the calendar out of the database instead of a literal snapshot:

```python
from datetime import date
from app.calendar.loader import SqlCalendarClient, load_work_profile
from app.db import make_engine, make_session_factory

engine = make_engine()
with make_session_factory(engine)() as session:
    cal = SqlCalendarClient(session, date(2026, 1, 1), date(2026, 12, 31), site_id=site_id)
    profile = load_work_profile(session, site_id)          # per-site row, else env default
    due = compute_due(base_time, 3, "workday", site_id, calendar=cal, profile=profile)
```

### 3.4 Run the tests

```bash
python -m pytest -q
```

Expected output — this is the verbatim last line of `docs/checks/pytest.log`, recorded in a clean clone; the duration varies per machine, the `60 passed` does not:

```
............................................................             [100%]
60 passed in 1.36s
```

Test files and counts:

| File | Tests | Covers |
| --- | --- | --- |
| `tests/test_compute_due.py` | 29 | AC 1–4, offset 0, cross-year, exact 18:00, break handling, site override, guards |
| `tests/test_calendar_import.py` | 17 | sample CSV shape, insert/update/skip, site scope, bad rows, rollback, CLI exit codes, unique index |
| `tests/test_repository.py` | 14 | site-over-global, soft delete, work profile override, env config, package isolation |

---

## 4. Semantics

### 4.1 Working window

```
work_start .. work_end          default 09:00 .. 18:00
break_start .. break_end        optional, default none (a venue that breaks for
                                lunch sets WORK_BREAK=12:00-13:00, giving the
                                segments 09:00-12:00 and 13:00-18:00 = 8 hours)
```

| Setting | Source | Default |
| --- | --- | --- |
| `work_start` | `WORK_START` env, else `site_work_profile.work_start` for the site | `09:00` |
| `work_end` | `WORK_END` env, else the site row | `18:00` |
| break | `WORK_BREAK` env (`HH:MM-HH:MM`), else the site row | none |
| timezone | fixed `Asia/Shanghai` | `zoneinfo.ZoneInfo` |
| database | `DATABASE_URL` | `sqlite:///./sop_calendar.db` |

Resolution for a **site**: a `site_work_profile` row always wins; without a row
the env defaults apply. That is the documented extension point for "this venue
opens 08:30 and closes 17:30". Add a row instead of editing `site_work_profile`
logic:

```sql
INSERT INTO site_work_profile (id, site_id, work_start, work_end, break_start, break_end, timezone)
VALUES ('...', '11111111-1111-1111-1111-111111111111', '08:30', '17:30', '12:00', '13:00', 'Asia/Shanghai');
```

### 4.2 The three units

| unit | Meaning | Example |
| --- | --- | --- |
| `workday` | The N-th working day at the **same instant**. If that instant is outside a working segment (before opening, after closing, or inside the break) it rolls **forward** to the next segment start. The base day itself is **not** counted. | Fri 2026-03-06 17:00 + 2 → Tue 2026-03-10 17:00 |
| `work_hour` | Consume only hours inside working segments. Crossing a closing time, a break, a weekend or a holiday pushes the remainder to the next segment. | Mon 17:00 + 2 → Tue 10:00 |
| `calendar_day` | Plain natural-day addition; holidays and windows are ignored. | 2026-09-30 17:00 + 3 → 2026-10-03 17:00 |

A **negative** offset walks backwards:

* `workday`: the N-th previous working day at the same instant; if that instant
  is outside a working segment it rolls **backwards** to the end of the previous
  segment (so "the day before" lands on the previous evening's close, not on a
  closed morning).
* `work_hour`: consumes hours backwards through working segments.
* `calendar_day`: plain subtraction.
* `offset == 0` returns `base_time` unchanged for every unit.

Boundary rules that the tests pin down:

* `18:00` is the closing instant and therefore **not** inside the window; a
  target at 18:00 rolls to 09:00 the next working day.
* `09:00` is the opening instant and **is** inside the window, so it is kept.
* An instant inside the lunch break rolls to the start of the next segment.
* Arithmetic is integer seconds (`datetime + timedelta`); no float hours are
  accumulated anywhere.
* Every returned datetime keeps its `tzinfo`; every accepted datetime must be
  timezone-aware (a naive one raises `NaiveDateTimeError` instead of being read
  as local time).

### 4.3 Calendar resolution and the fallback rule

For one date, the first match wins:

1. `sop_calendar` row with the requested `site_id`
2. `sop_calendar` row with `site_id IS NULL` (global)
3. **Fallback**: Monday–Friday are working days, Saturday/Sunday are not.

The fallback exists so a database whose yearly CSV has not been imported yet
still produces sensible answers instead of treating every day as a holiday. A
consequence worth knowing: on 2026-12-31 + 1 `workday` returns 2027-01-01
(Friday, no row) until `holidays_2027.csv` is imported, after which it returns
2027-01-04. This is asserted in
`tests/test_compute_due.py::test_cross_year`.

### 4.4 Make-up days (调休) and the unique constraint

`sop_calendar` is keyed by `(site_id, date)`, and `site_id` is nullable for the
global row. SQL treats NULLs as distinct, so a plain `UNIQUE(site_id, date)`
would allow the same global date twice. The migration creates

```sql
CREATE UNIQUE INDEX uq_sop_calendar_site_date
    ON sop_calendar (COALESCE(site_id, '00000000-0000-0000-0000-000000000000'), date);
```

and the importer upserts on exactly that expression, so importing a CSV twice
updates instead of duplicating (verified by
`tests/test_calendar_import.py::test_import_inserts_then_updates_then_skips` and
`...::test_global_unique_index_blocks_duplicate`).

A **make-up working Saturday** is just a row with `is_workday = true`; a venue
that closes on a company holiday is a row with `is_workday = false`. Nothing
special-cases weekends anywhere in the engine — the calendar decides.

### 4.5 CSV format

```csv
date,is_workday,note
2026-10-01,false,National Day holiday
2026-10-10,true,Make-up workday (Saturday)
```

* header must be exactly `date,is_workday,note` (order-insensitive, no extras)
* `date`: `YYYY-MM-DD`, must be a real date (2026-02-30 is rejected)
* `is_workday`: `0/1/true/false/t/f/yes/no/y/n`, case-insensitive
* `note`: optional, max 100 chars (the column width)
* a duplicate date inside one file is rejected
* **any** bad row aborts the entire batch before a single write happens, and the
  error names the 1-based file line

`data/holidays_2026.csv` covers New Year, Spring Festival, Qingming, Labour Day,
Dragon Boat, Mid-Autumn and National Day, plus six make-up working days
(2026-01-04, 02-14, 02-28, 05-09, 09-20, 10-10) taken from the public 2026
holiday notice. It contains only public calendar dates — no customer data.

---

## 5. Reuse by the opportunity-stage SLA (S3-MATCH)

The package is the reusable path, not the table. **Do not query `sop_calendar`
from a business service.** Inject a `CalendarClient` and a `WorkProfile`
instead, and let the owner of the calendar decide how they are built:

```python
from datetime import datetime
from app.calendar import CalendarClient, WorkProfile, compute_due


class OpportunitySla:
    """Opportunity-stage SLA: due time for a stage transition."""

    def __init__(self, calendar: CalendarClient, profile: WorkProfile) -> None:
        self._calendar = calendar
        self._profile = profile

    def due_at(self, base_time: datetime, offset: int, unit: str = "workday",
               site_id: str | None = None) -> datetime:
        return compute_due(
            base_time, offset, unit, site_id,
            calendar=self._calendar, profile=self._profile,
        )

    def elapsed_hours(self, start: datetime, end: datetime, site_id: str | None = None) -> float:
        return work_hours_between(
            start, end, calendar=self._calendar, profile=self._profile, site_id=site_id
        )
```

Wiring in application code (one calendar client per request, loaded once so a
long scan never issues a query per day):

```python
from datetime import date, timedelta

from app.calendar import compute_due
from app.calendar.loader import SqlCalendarClient, load_work_profile
from app.db import make_engine, make_session_factory

engine = make_engine()
with make_session_factory(engine)() as session:
    horizon_start = base_time.date()
    horizon_end = horizon_start + timedelta(days=400)
    calendar = SqlCalendarClient(session, horizon_start, horizon_end, site_id=site_id)
    profile = load_work_profile(session, site_id)
    due = compute_due(base_time, 3, "workday", site_id, calendar=calendar, profile=profile)
```

Rules for consumers:

1. import from `app.calendar`, never from `app.calendar.core` internals;
2. never open a second source of truth for working days — pass a
   `CalendarClient`;
3. always pass `site_id` when the caller knows it; `None` means "global calendar";
4. pass timezone-aware datetimes only.

---

## 6. Database notes (PostgreSQL vs SQLite)

* SQLAlchemy 2 + Alembic work on both. The default is SQLite so the whole thing
  runs offline; production sets
  `DATABASE_URL=postgresql+psycopg://user:pass@host:5432/db`.
* `render_as_batch=True` in `migrations/env.py` keeps SQLite ALTERs working.
* `COALESCE(...)` expression indexes exist in both dialects, so the same
  migration creates the same constraint on either backend.
* `is_workday` is a `BOOLEAN`; SQLite stores it as 0/1 and returns Python bools.
* Timestamps use `server_default=now()` and `created_by` / `updated_at` /
  `deleted_at` follow the platform conventions. Reads filter
  `deleted_at IS NULL`.

---

## 7. Acceptance criteria → test → expected value

| AC (verbatim, from the ticket) | Test | Expected |
| --- | --- | --- |
| 1. 周五 17:00 加 2 个工作日得到下周二 17:00（测试） | `test_workday_simple` | `2026-03-06 17:00` → `2026-03-10 17:00` |
| 2. 跨国庆假期且含调休上班日的计算正确（测试） | `test_holiday_with_makeup`, `test_holiday_makeup_day_counts_as_workday` | `2026-09-30 10:00` + 3 → `2026-10-10 10:00` (the make-up Saturday); `2026-10-09 10:00` + 2 → `2026-10-12 10:00` |
| 3. work_hour 跨越下班时间时顺延到次日工作时段（测试） | `test_work_hour_cross_day` | `2026-03-09 17:00` + 2h → `2026-03-10 10:00` |
| 4. offset 为负数时能正确向前推算（测试） | `test_negative_offset` | `2026-05-08 10:00` − 2 → `2026-05-06 10:00` |

Note on AC 2: the numeric example in the original proposal listed 10-12 as the
result of 09-30 + 3 while also stating that 10-10 is a make-up working day. Those
two statements cannot both hold under "a make-up day counts as a working day",
so the implementation follows the acceptance criterion ("含调休上班日的计算
正确") and counts 10-10; 10-12 is still covered, as the second working day after
10-09 (`test_holiday_makeup_day_counts_as_workday`).

---

## 8. Evidence files

| File | What it is |
| --- | --- |
| `docs/checks/pytest.log` | raw `python -m pytest -q` output from the clean clone |
| `docs/checks/pytest-verbose.log` | `python -m pytest -v` (per-test names) from the clean clone |
| `docs/checks/collect.log` | `python -m pytest --collect-only -q` (the test count the README quotes) |
| `docs/checks/alembic-upgrade.log` | `alembic upgrade head` on an empty SQLite database |
| `docs/checks/cli-import.log` | the import command, run twice, plus a site-scoped run |
| `docs/checks/cli-bad-row.log` | a malformed CSV rejected with the line number, exit code 2 |
| `docs/checks/cli-demo.log` | the three acceptance computations printed from the SQL-backed calendar |
