# doc-locate - pin extracted contract fields back to the source page

Implementation of work order **S5-DOC-017**: one entry point that takes the
candidates produced by rule extractors, table extractors and large language
model extractors, and writes back **page number**, **normalised bounding
boxes** and **character offsets** for every extracted field.

Pure Python 3.11+, no runtime dependencies. Tests need pytest only.

## What it does

    from doc_locate import locate, Candidate

    location = locate(structure, Candidate(
        field_key="total_amount",
        field_group="payment",
        extractor="llm",
        value="128000.00",
        quote="128,000.00",
    ))
    location.source_page      # 2
    location.source_bboxes    # (Box(page=2, x0=0.121, y0=0.107, x1=0.700, y1=0.124),)
    location.char_start       # 402
    location.char_end         # 412
    location.strategy         # 'exact' | 'normalized' | 'fuzzy' | 'char_map' | 'missing'
    location.flags            # ('fuzzy_located',) | ('ambiguous_location',) | ('location_missing',)
    location.review_state     # 'auto_ok' | 'flagged'

A batch entry point shares the per-document indexes:

    from doc_locate import locate_all
    results = locate_all(structure, candidates)

## Location rules

| Rule | Behaviour |
| --- | --- |
| 1. char offsets | A candidate that already carries char_start/char_end goes through the DOC-009 char_map. A range that crosses a line break produces **one bbox per line**. |
| 2. quote matching | Exact match, then normalised match (whitespace folded away, full-width to half-width, OCR confusables O/o to 0 and I/l to 1), then a bounded edit-distance window search that accepts similarity >= 0.9 and sets fuzzy_located. |
| 3. repeated quotes | Every occurrence is scored against the clause that contains it. Payment fields prefer payment clauses; party fields prefer the header and the signature page. When several occurrences tie at the best score, all of them are returned and ambiguous_location is set with review_state flagged. |
| 4. failure | The field keeps its value, gets location_missing, and review_state is flagged for mandatory manual review. |

All coordinates are normalised to the page box: x0, y0, x1, y1 are in
[0, 1] measured from the top-left corner of the page named by page.

## Install and run

    python -m venv .venv
    .venv\Scripts\activate
    pip install -r requirements-dev.txt

Run the whole suite:

    python -m pytest -q

Expected tail of the output:

    73 passed in 0.09s

Regenerate the two fictional fixtures (deterministic, no network):

    python scripts/build_fixtures.py

Write the real test log and the real performance log into evidence/:

    python scripts/run_tests.py
    python scripts/run_perf_check.py

## Fixtures

Both fixtures are synthetic. Names, addresses, identifiers and amounts are
invented for this work order; no real person or company appears.

| File | Shape | Purpose |
| --- | --- | --- |
| tests/fixtures/contract_base.json | 5 pages, 9 clauses | Covers the four required situations: exact, normalised, fuzzy and repeated occurrence; plus the header, the signature page and an amount split across two lines. |
| tests/fixtures/contract_30p.json | 30 pages, 31 clauses, 48 candidate fields | AC3 performance input. 10 exact, 10 normalised, 10 fuzzy, 10 char_map and 8 intentionally absent fields. |

The base fixture also stores a DOC-009 style char_map. Deleting it from the
structure makes the module derive the same runs from the line boxes, which is
the documented stub used while DOC-009 is integrated.

## Acceptance evidence

| AC | Test | Evidence |
| --- | --- | --- |
| 1. Four situations have fixtures and locate correctly | tests/test_doc_locate.py (exact, normalised, fuzzy, repeated quote, plus clause preference) | evidence/pytest.log, docs/checks/ac-evidence.md |
| 2. A two-line amount yields two bboxes | test_ac2_cross_line_amount_yields_two_bboxes | evidence/pytest.log |
| 3. 30 page contract, all fields, <= 1 s | tests/test_performance.py | evidence/perf-check.log, evidence/perf-check.json |
| 4. Failed location is flagged for review | test_ac4_missing_location_is_flagged_and_value_is_kept | evidence/pytest.log |

## Module layout

    src/doc_locate/models.py      Location, Candidate, Box, Match, Line, Page, Clause
    src/doc_locate/document.py    pages, lines, clauses, char_map runs, box lookup
    src/doc_locate/normalize.py   reversible folding with origin indices
    src/doc_locate/fuzzy.py       trigram candidate set plus banded Levenshtein
    src/doc_locate/clauses.py     heading segmentation and field-group affinity
    src/doc_locate/locator.py     locate() and locate_all()

## Integration notes

* **DOC-009** supplies the char_map. This module only reads it; when it is
  missing the same runs are derived from line boxes. The published shape is a
  list of {char_start, char_end, page, bbox} records.
* Page width and height come from the structure payload and are required for
  normalisation.
* Candidates from rule extractors may carry offsets only, table extractors may
  carry cell_text, and model extractors carry a quote. All three share
  Candidate.
* No third-party SDK is used and no data leaves the process.

## Known boundaries

* Fuzzy matching uses a 0.9 similarity floor with a bounded window set; text
  that a scanner mangled beyond that floor is reported as location_missing
  rather than guessed.
* Clause preference reads headings such as 第三条, 附录一 and 签署页. A contract
  without recognisable headings falls back to one whole-document clause, so
  repeated quotes in such a document are reported as ambiguous instead of being
  disambiguated.
* Rotated pages and multi-column layouts are not modelled: the char_map carries
  one box per run, so a rotated line keeps its unrotated box.
* The 1 s budget is measured on the bundled 30 page fixture; a document with
  many more pages should be measured again.