# Membership Space Platform - Backend CI (ruff + pytest service container)

Minimal backend sample and the GitHub Actions pipeline that proves the
membership space platform backend builds green on every pull request.

## What is in this repository

| Path | Purpose |
| --- | --- |
| `.github/workflows/backend-ci.yml` | The CI pipeline: one `lint` job and one `test` job. |
| `backend/app/` | Minimal FastAPI backend: `/healthz`, `/readyz` and a sample member enterprise space resource. |
| `backend/alembic/` | Alembic environment and one migration creating `membership_spaces`. |
| `backend/tests/` | The pytest suite (10 test cases). |
| `backend/scripts/check_services.py` | Fails fast when the PostgreSQL or Redis service container is not reachable yet. |
| `backend/scripts/check_coverage.py` | The coverage gate: fails the build when the measured coverage is below `COV_MIN`. |
| `docs/evidence/` | Raw logs of every command quoted in the delivery notes. |

## The pipeline

### Triggers

```yaml
on:
  pull_request:
    paths: ["backend/**", ".github/workflows/backend-ci.yml"]
  push:
    branches: [main]
    paths: ["backend/**", ".github/workflows/backend-ci.yml"]
```

### Concurrency

A new commit on the same branch cancels the run that is still in flight:

```yaml
concurrency:
  group: backend-ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

### Least privilege

```yaml
permissions:
  contents: read
```

The workflow never asks for write access, so a compromised step cannot push
code or change repository settings.

### Pinned actions

Every third-party action is pinned to a full 40 character commit SHA, so a
moving tag cannot change what runs in the pipeline. The SHA and the release
tag it belongs to are recorded as a comment next to each `uses:` line in
`.github/workflows/backend-ci.yml`.

### Job `lint`

1. Check out the repository.
2. Set up Python 3.11.
3. Cache the pip download directory, keyed by the hash of
   `backend/requirements.txt` (a lock file change invalidates the cache).
4. `ruff check backend`
5. `ruff format --check backend`

### Job `test`

1. Start two service containers: `pgvector/pgvector:pg16` and `redis:7`.
   Both declare a health check, and the job steps only start after the
   runner reports them healthy.
2. Set up Python 3.11 and install the dependencies (same pip cache).
3. `python backend/scripts/check_services.py` - an explicit second gate that
   connects to both services and prints the server versions.
4. `alembic upgrade head` - the schema is created before the tests run.
5. `pytest -q --cov=app --cov-report=xml --junitxml=report.xml`
6. `python scripts/check_coverage.py coverage.xml` - the coverage gate reads
   the Cobertura report and compares the measured line rate with `COV_MIN`
   (default 80). The step exits non-zero when the measurement is too low.
7. Upload `report.xml` and `coverage.xml` as the artifact
   `backend-test-reports`, retained for 14 days.

### Environment variables

The workflow `env:` block carries the configuration; nothing is hard coded
in the application code:

| Variable | Value in CI | Meaning |
| --- | --- | --- |
| `APP_ENV` | `ci` | Marks the process as running in the CI environment. |
| `COV_MIN` | `80` | Minimum accepted line coverage in percent. |
| `DATABASE_URL` | points at the PostgreSQL service container | SQLAlchemy / psycopg connection URL. |
| `REDIS_URL` | points at the Redis service container | Redis connection URL. |
| `PYTHON_VERSION` | `3.11` | Interpreter version used by both jobs. |

The service container database password is a CI-only credential that lives
in the workflow file of an ephemeral container. It is not a secret of any
deployed environment and it is not reused anywhere else.

## Running the pipeline locally

### Requirements

* Python 3.11
* A PostgreSQL 16 instance reachable through `DATABASE_URL`
* A Redis instance reachable through `REDIS_URL`

### Install

```bash
python -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r backend/requirements.txt
```

### Run the same steps as the pipeline

```bash
export DATABASE_URL='postgresql+psycopg://<user>:<password>@<host>:5432/<database>'
export REDIS_URL='redis://<host>:6379/<db>'
export APP_ENV=ci
export COV_MIN=80

.venv/bin/python -m ruff check backend
.venv/bin/python -m ruff format --check backend

.venv/bin/python backend/scripts/check_services.py
cd backend && .venv/bin/alembic upgrade head
cd backend && .venv/bin/pytest -q --cov=app --cov-report=xml --junitxml=report.xml
cd backend && .venv/bin/python scripts/check_coverage.py coverage.xml
```

### Expected output

```text
All checks passed!
16 files already formatted
postgres: PostgreSQL 16.16
redis: 7.x.x ping=True
PASS: the PostgreSQL and Redis service containers are reachable
10 passed
COV_MIN=80.00 measured=93.75 report=coverage.xml
PASS: the measured coverage 93.75% meets COV_MIN 80.00%
```

## The sample backend

The sample backend follows the platform conventions:

* FastAPI + SQLAlchemy 2 + Alembic, PostgreSQL 16 with pgvector.
* Every business table carries `id` (UUID), `org_id`, `site_id`,
  `created_at`, `created_by`, `updated_at` and `deleted_at` (soft delete).
* Configuration and secrets are read from environment variables only.
* Only fictional test data is used; no real member enterprise information
  appears anywhere in the repository.

Endpoints:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/healthz` | Liveness probe. |
| GET | `/readyz` | Readiness probe: checks PostgreSQL and Redis. |
| POST | `/spaces` | Registers a member enterprise space. |
| GET | `/spaces` | Lists the member enterprise spaces. |
| GET | `/spaces/{id}` | Returns one member enterprise space. |

Start it with:

```bash
cd backend && .venv/bin/uvicorn app.main:app --port 8000
```

## Integration points

This ticket delivers the CI pipeline and the minimal sample backend only.
The following points are stubbed and must be wired when the dependent
tickets land:

* **Member data middle platform / CRM** - `MembershipSpace` is a stand-in
  for the real member enterprise model; the column set follows the platform
  convention so the real table can replace it.
* **Knowledge base and SOP workbench** - not touched by this ticket.
* **Resource matching and opportunity pipeline** - not touched by this
  ticket.
* **Authentication and authorisation** - `/spaces` has no permission check
  yet; the data permission foundation ticket owns that concern.
* **Vector search** - the service container image ships pgvector, but no
  embedding column is added by this ticket.

## License

Private delivery. No third-party SDK that sends data to an overseas endpoint
is used: the dependencies are FastAPI, SQLAlchemy, Alembic, psycopg, redis,
pytest and ruff.
