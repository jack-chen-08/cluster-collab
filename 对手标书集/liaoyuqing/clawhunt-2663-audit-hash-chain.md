# Audit hash chain (per-organisation, SHA-256)

Append-only audit records where every row is chained to the previous row of
the same organisation:

```
row_hash  = sha256( prev_hash + canonical_json(record) )
prev_hash = row_hash of the previous record of the same org,
            or the fixed chain seed (64 zeroes) for the first record
```

The chain cannot fork, even when 20 threads append to the same organisation
at the same moment: writers are serialised by a row lock on a per-org
chain-head row, and a `UNIQUE (org_id, seq)` constraint is the seat belt that
turns any accidental bypass into an error instead of a silent fork.

## Layout

```
app/audit/canonical.py   normalisation rules R1-R7, canonical JSON
app/audit/hash.py        compute_row_hash(record, prev_hash)
app/audit/writer.py      append_record / append_in_session / verify_org_chain / prove_tamper
app/models/audit.py      audit_record table (id, org_id, site_id, seq, payload, hashes, timestamps)
app/db.py                engine factory, DSN from AUDIT_DATABASE_URL
alembic/versions/0001_audit_record.py   first migration

docs/CANONICALIZATION.md  rule by rule description with worked samples
docs/CONCURRENCY.md       why the chain cannot fork, lock protocol, measurements
docs/API.md               public function reference
docs/DESIGN.md            table design, chain head row, write and verify paths
docs/CHECKS.md            index of the raw outputs in docs/checks/
docs/checks/              raw outputs of every run quoted in the delivery
scripts/                  standalone checks (concurrency, chain verification)
tests/                    pytest suite
```

## Requirements

- Python 3.11+
- PostgreSQL 16 (the suite was run against PostgreSQL 16.16); SQLite is
  supported for smoke runs only

```
pip install -e ".[test]"
```

## Configure

The database URL is read from the environment only, never from a file in
the repository:

```
export AUDIT_DATABASE_URL="postgresql+psycopg://<user>:<password>@<host>:<port>/<database>"
```

## Migrate

```
python -m alembic upgrade head
python -m alembic downgrade base     # fully reversible
```

## Test

```
python -m pytest -q                  # creates audit_record if missing; one run per database
```

`tests/test_canonical.py` and `tests/test_hash.py` need no database.
`tests/test_chain_db.py` and `tests/test_locking.py` need `AUDIT_DATABASE_URL`
and are skipped otherwise. The concurrency test appends 200 rows from 20
threads; on a remote database the run is dominated by round-trip latency
(see `docs/CONCURRENCY.md`).

## Standalone checks

```
python scripts/concurrency_check.py          # 20 x 10 appends, fork free report
python scripts/verify_chain.py <org-uuid>    # re-verify one chain
python scripts/demo_canonical.py             # canonical form of a noisy record
```

## Use

```python
from app.audit import append_record, compute_row_hash, verify_org_chain

row = compute_row_hash({"event": "member.created", "occurred_at": "2026-03-01T08:00:00+08:00"})
report = verify_org_chain(connection, org_id)
```

Integration points:

- the audit writer itself has no dependency on other work packages;
- a business module that wants to audit something calls `append_record`
  with its own payload dict (mock / stub until that module lands);
- the head row (`seq = 0`) is internal bookkeeping and is excluded from
  every chain walk and from `verify_org_chain` counts.

## Not covered

- No HTTP layer is shipped: this package is the storage and chaining layer.
- Deletion is soft (`deleted_at`); purging and retention are out of scope.
- The canonical form follows the documented rules; records written by other
  systems must use the same rules to produce comparable hashes.
