# cal-ablation-behavior

Behavior-feature ablation and personalization-switch compliance evaluation for a
member-space matcher. Evaluates the contribution of two behavioral signals
(**academy learning behavior tag bonus** and **activity participation tag bonus**)
to match ranking, and checks that the personalization switch is honored.

> All data is **synthetic and fictional**. No real personal or enterprise data is
> used. This project does **not** connect to any live system: the upstream orders
> **S3-MATCH** (supply/demand matching) and **S6-ACAD** (academy v1) are replaced
> by in-process stubs (see *Integration points*). Results are written only as a
> **calibration run record pending human review**; no live configuration is
> modified and nothing is sent externally.

## What it computes

Four feature configurations are replayed and evaluated on the same evaluation set:

| config | learn bonus | activity bonus |
| --- | --- | --- |
| `full` | on | on |
| `no_learn` | off | on |
| `no_activity` | on | off |
| `no_behavior` | off | off |

For each config the output JSON (`docs/samples/cal-2205-ablation-20260101.json`)
reports four metrics with a 95% bootstrap confidence interval:

* `ndcg_at_10` - NDCG@10 (gain `2**rel - 1`, discount `log2(rank+1)`, implemented directly)
* `precision_at_10` - Precision@10 (divides by `k`)
* `supply_coverage` - recall of eligible suppliers (structural fit >= 0.70) in the top-10
* `new_member_exposure` - share of top-10 slots taken by new (cold-start) members

It also reports the **deltas vs `full`** for every metric, each with a paired
bootstrap 95% CI. CIs use a fixed seed for reproducibility.

## Compliance check

A member with personalization switched off (about 15% of the synthetic population)
must not contribute behavioral signal. `calab/compliance.py` asserts, over every
`(demand, personalization-off member)` pair where the off member is the demander
or a candidate:

1. **feature leakage** - an off member has non-zero `learn_affinity` / `activity_affinity`;
2. **served-ranking drift** - when the demander is off, the served ranking must
   equal the `no_behavior` ranking.

Every violation is written to a machine-readable issue list. `scripts/compliance_check.py`
exits `0` when compliant and `3` when it finds violations.

## Layout

```
calab/
  data.py         # synthetic dataset + inject_violation
  metrics.py      # NDCG@10, Precision@10, bootstrap CIs
  matcher.py      # mock matcher scoring shape (S3-MATCH style)
  ablation.py     # 4-config replay + metrics + deltas
  compliance.py   # personalization compliance check
  store.py        # calibration run record (pending_review, never applied)
  stubs/          # s3_match.py, s6_acad.py interface stubs
scripts/
  ablation_behavior.py   # CLI: produce calibration run JSON
  compliance_check.py    # CLI: compliance check (+ --inject-violation)
  reverse_controls.py    # prove tests catch injected defects
  gen_ac_states.py       # write docs/checks/ac-states.log from artifacts
tests/
docs/samples/            # result JSON samples
docs/checks/            # machine-readable evidence
```

## Requirements and run

Python 3.11+, `numpy` (used only for bootstrap resampling). Tests use `pytest`.

```
python -m pip install -e .[test]
python -m pytest -q                     # 18 tests, expected exit 0

python scripts/ablation_behavior.py --seed 20260101 --n-boot 1000 --out docs/samples
python scripts/compliance_check.py --seed 20260101 --out docs/samples/compliance-result.json
python scripts/compliance_check.py --seed 20260101 --inject-violation --out docs/checks/ac3-injection-violation.json
python scripts/reverse_controls.py      # 4 injected defects, all RED, exit 0
python scripts/gen_ac_states.py         # writes docs/checks/ac-states.log
```

## Acceptance criteria -> evidence

| AC | what | evidence |
| --- | --- | --- |
| AC1 | 4 configs x metrics x deltas x CIs all present in the output JSON (test asserted) | `docs/samples/cal-2205-ablation-20260101.json`, `tests/test_ablation.py`, `docs/checks/ac1-ablation-run.log` |
| AC2 | personalization-off members have all-zero behavioral features (test passes, or issue list) | `docs/samples/compliance-result.json`, `tests/test_compliance.py`, `docs/checks/ac2-compliance-clean.log` |
| AC3 | a single injected violation is detected | `docs/checks/ac3-injection-violation.json`, `docs/checks/ac3-injection-run.log` |

See `docs/checks/ac-states.log` for the fixed 5-column machine-readable state table.

## Reverse controls

`scripts/reverse_controls.py` copies the project to a scratch dir, injects one of
four defects (behavior on for opt-out members, `no_behavior` degenerating to
`full`, a wrong NDCG denominator, a served ranking that ignores opt-out), runs the
suite and records the non-zero exit code in `docs/checks/reverse-control-*.log`.
The working tree is never mutated.

## Integration points (mock; replace in production)

* **S3-MATCH** -> `calab/stubs/s3_match.py` `MatchProvider.rank / score`. The real
  service returns ordered candidates with behavioral bonuses; `calab/matcher.py`
  reproduces the observable scoring shape so ablation runs offline.
* **S6-ACAD** -> `calab/stubs/s6_acad.py` `AcademyProvider.learn_affinity`. The real
  academy returns the learning-behavior tag bonus per member.

Swapping a stub for the real client is the only change needed to run against the
live contracts; the ablation/compliance logic is independent of the transport.

## Known gaps

* Data and matcher are synthetic mocks; absolute metric values are illustrative and
  must be re-run against the real evaluation snapshot before any calibration use.
* `supply_coverage` and `new_member_exposure` definitions are local conventions
  (documented above); align them with S3-MATCH production definitions on integration.
* No database/cache dependency is used (per order scope); result storage is a local
  JSON calibration record only.
