# clawhunt-2853-crm-contract-list

`GET /api/crm/contracts` — the contract list endpoint for the member-space CRM
(ticket S2-CRM-031): eight filters, a keyword rule, a four-key sort whitelist, three
derived payment columns taken from one LATERAL aggregate, and a summary over the
filtered set. Every number in `docs/checks/` was produced by running the commands below
against a real PostgreSQL 16.

## 1. Layout

```
crm/
  api/contracts.py            GET /api/crm/contracts (FastAPI router)
  app.py                      create_app(engine) factory
  db.py                       engine from CRM_DATABASE_URL
  deps.py                     identity stub (integration point for S2-IAM)
  models.py                   crm_company / crm_contract / crm_contract_installment
  schemas/contract_list.py    request filters and response models
  services/contract_query.py  filters, LATERAL aggregate, three statements, ratio
tests/                        32 tests over 6 modules + tests/negative control
tools/self_check.py           prints every figure quoted in the delivery note
tools/clean_schemas.py        drops residual test schemas (safety net)
docs/checks/                  raw output of the commands below
```

## 2. Run

```bash
pip install -r requirements.txt
export CRM_DATABASE_URL=postgresql+psycopg://<user>:<password>@<host>:<port>/<db>
python -m pytest -q
python tools/self_check.py
```

Tests create one schema per test (`crm2853_<hex>`), create the three tables there, run
inside it through `schema_translate_map`, and drop it in teardown; a full run leaves zero
schemas behind (`tools/clean_schemas.py` checks and cleans).

`pg_trgm` must be installable on the server (`CREATE EXTENSION pg_trgm`); the tests skip
when `CRM_DATABASE_URL` is unset.

## 3. Parameters

| Parameter | Type | Default | Notes |
| --- | --- | --- | --- |
| `page` | int >= 1 | 1 | |
| `page_size` | int 1..100 | 20 | `0` and `101` both return 422 |
| `status` | str, repeatable | — | multi-value `IN` |
| `esign_status` | str, repeatable | — | multi-value `IN` |
| `company_id` | uuid | — | |
| `opportunity_id` | uuid | — | |
| `sign_from` / `sign_to` | date | — | inclusive on `sign_date` |
| `end_from` / `end_to` | date | — | inclusive on `end_date` |
| `expiring_within_days` | 30 / 60 / 90 | — | any other value 422 with the allowed list; also forces `status = active` and `end_date` in `[today, today + N]` |
| `amount_min_fen` / `amount_max_fen` | int >= 0 | — | inclusive |
| `esign_stuck_days` | int 1..365 | — | `esign_status IN (pending, partially_signed)` and `esign_updated_at < now - N days` (strict) |
| `q` | str <= 100 | — | see below |
| `sort` | enum | `-sign_date` | whitelist `-sign_date`, `end_date`, `-amount_fen`, `contract_no`; anything else 422 |

Keyword rule: if `q` starts with an ASCII letter or digit **and** contains a hyphen it is
an uppercased `contract_no` prefix (`ht-2026-004` -> `HT-2026-004%`); otherwise it is a
`pg_trgm` match on `party_b_name` (`similarity(...) > 0` plus a case-insensitive substring
for short terms). `2026` alone therefore never scans contract numbers.

Response: `items[]`, `total`, `page`, `page_size`, `sort`, `summary{amount_total_fen,
received_total_fen}`. Each item carries `received_total_fen`, `received_ratio_bp`
(`round(received * 10000 / amount_fen)`, 0 when there are no installments) and
`next_due_date` (earliest unsettled installment due date, `null` when none).

## 4. Statements per request

Exactly three for every request: page (with `JOIN LATERAL` aggregate), `count(*)`, summary.
`tools/self_check.py` prints `ac1_queries 3`; the N+1 control in
`tests/negative/test_naive_control.py` prints 21 for the same 20 rows.

## 5. Integration points

* **S2-IAM**: `crm/deps.py::get_actor` resolves user, `org_id` and permission list from the
  gateway header today and raises 401/403 otherwise. When IAM merges, only this function
  changes; the endpoint already scopes every statement by `actor.org_id`. `frozen_now` on the actor is a test hook that lets the suite pin "now" for
  `esign_stuck_days` and `expiring_within_days`; production actors never set it.
* Contract create/edit, the export job and the dashboard charts belong to other tickets.

## 6. Known gaps

See `docs/checks/` for measured plans. The trigram match doubles as a substring filter, so
it is not purely similarity-ranked; a follow-up ticket can switch to `%>` with an operator
index if ranking matters.
