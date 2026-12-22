# Text-layer PDF reading with per-page OCR fallback

Mixed contract bundles usually arrive as one PDF where the typed pages still
carry a real text layer and the signed, stamped or re-scanned pages do not.
Running OCR over everything costs seconds per page and loses the accuracy of
a real text layer; running OCR over nothing loses the scanned pages
completely. This repository implements the per-page decision, reads the good
pages straight out of the text layer, and hands only the bad pages to OCR --
in the same page structure the OCR side already uses.

Ticket: 1909 (backend, medium). All data in this repository is synthetic.

## What is implemented

| Piece | File | Notes |
| --- | --- | --- |
| Page model shared by both sources | `app/types.py` | frozen dataclasses `OcrWord` / `OcrLine` / `OcrPage` |
| Per-page decision | `app/needs_ocr.py` | `needs_ocr(page) -> (bool, reason_code)` |
| Text layer -> `OcrPage` | `app/convert.py` | baseline merging, gap -> space, rotation counter |
| Document driver | `app/extract.py` | decides per page, records `reason_code`, calls the OCR backend |
| OCR contract and stub | `app/ocr_stub.py` | `OcrEngine` Protocol plus a clearly-labelled empty stub |
| Fixtures | `fixtures/` | six synthetic PDFs plus `expected.json` |
| Fixture generator | `scripts/gen_pdfs.py` | rebuilds the PDFs and the expected table |
| Evidence | `docs/checks/` | one machine-readable log per acceptance criterion |

### The decision rule

```
1. len(page.chars) < 30                        -> (True,  "too_few_chars")
2. unusable glyph ratio > 5%                   -> (True,  "garbled_text")
3. image coverage > 85% and chars < 200        -> (True,  "scanned_with_text_layer")
otherwise                                      -> (False, None)
```

The order is part of the requirement: a page with 12 characters is decided
by the first rule and the other two ratios are never computed. Both
comparisons are strict, so exactly 5% bad glyphs and exactly 85% coverage
are accepted -- `fixtures/p6_boundary.pdf` pins all four boundaries.

"Unusable" covers four distinct cases that all mean "this glyph has no
text": an empty string, the literal `(cid:N)` placeholder pdfminer emits
for an unmapped CID, the replacement character U+FFFD, a control character,
and any codepoint in the private use area U+E000..U+F8FF where font subsets
park unmapped glyphs. Checking only for U+FFFD would let a page of
private-use boxes pass as readable text.

Image coverage is the **union** of the image rectangles divided by the page
area, computed with an x-axis sweep. Summing the rectangles would count
overlapping bitmaps twice and could report more than a full page.

### Reading the text layer

Glyphs are sorted by box bottom then by x0, so line assembly does not depend
on the order the content stream happened to emit them in. A glyph joins the
current line when its bottom is within 2pt of that line's **anchor** glyph
(the first one), not of the previous glyph -- chaining the comparison would
slowly drift a line across a page. Rotated glyphs are excluded from grouping
and counted in `ConvertStats.rotated_words` instead of being dropped
silently. Inside a line, a gap wider than a quarter of the average glyph
width becomes one space and a narrower gap stays welded, which is what keeps
a run of adjacent Chinese glyphs from turning into `会 员 空 间`.

Direct-read pages always carry `confidence = 0.99` and
`engine = "pdf_text"`, as the requirement specifies.

## Install and run

Python 3.11 or newer. There is no database, no service and no credential:
everything runs from the checked-in fixtures.

```bash
python -m pip install -r requirements.txt
```

Expected: the five pinned packages resolve and the command exits 0.

```bash
python scripts/gen_pdfs.py
```

Expected output (byte counts are the built files, not a copy of them):

```
p1_pure_text.pdf           pages=10 bytes=   8028
p2_pure_scan.pdf           pages= 3 bytes=   3166
p3_mixed.pdf               pages= 5 bytes=   4626
p4_garbled.pdf             pages= 2 bytes=   2082
p5_scan_with_text.pdf      pages= 2 bytes=   2927
p6_boundary.pdf            pages= 4 bytes=   3026
total files=6 pages=26
```

The committed PDFs come from this same script, but a fresh run is not
byte-identical for the four reportlab-built fixtures: reportlab stamps a
creation date into every document it writes, so `git status` can show them as
modified while the page geometry and the decisions stay the same. `p4_garbled.pdf`
and `p6_boundary.pdf` are byte-stable because they are written by the
hand-rolled writer in `scripts/raw_pdf.py`.

```bash
python -m pytest
```

Expected: `93 passed` in about 10 seconds. The suite covers all 26 fixture
pages one case each, the line-assembly rules, the type identity, the timing
criterion and the document driver.

```bash
python -m mypy --strict app/
```

Expected: `Success: no issues found in 6 source files`, exit code 0.

```bash
python scripts/record_checks.py
```

Rebuilds the three logs under `docs/checks/`, each in its own child
process. Expected last lines:

```
ac1-decisions.log: total_files=6 total_pages=26 matched=26 mismatches=0 RESULT=PASS
ac2-mypy.log: mypy_exit=0 same_class_object=True RESULT=PASS
ac3-timing.log: runs=[0.49, 0.46, 0.47] median=0.47s limit=2.0s RESULT=PASS
```

## Fixtures

| File | Pages | Content | Expected decision |
| --- | --- | --- | --- |
| `p1_pure_text.pdf` | 10 | plain text, 1400 glyphs per page | all readable |
| `p2_pure_scan.pdf` | 3 | full-page bitmaps, no text layer | all `too_few_chars` |
| `p3_mixed.pdf` | 5 | text / scan / text / scan / text | `[F, T, F, T, F]` |
| `p4_garbled.pdf` | 2 | 8% private-use, control and CID glyphs | all `garbled_text` |
| `p5_scan_with_text.pdf` | 2 | full-page bitmap + 120 glyphs | all `scanned_with_text_layer` |
| `p6_boundary.pdf` | 4 | 29 glyphs / 30 glyphs / exactly 5% bad / exactly 85% coverage | `[T, F, F, F]` |

`fixtures/expected.json` is written by the generator from the numbers the
fixtures were built on, so comparing the reader against it is a real check
rather than a snapshot of whatever the reader returned.

Two fixtures are written by `scripts/raw_pdf.py` instead of reportlab:
reportlab will not emit unmapped CIDs, private-use glyphs or an exact
0.85 coverage, and those are precisely the cases being tested. The other
four are ordinary reportlab documents.

## What is NOT implemented

**There is no OCR engine.** No tesseract, no paddleocr, nothing is installed
here, and this ticket's scope is the decision plus the text-layer path.
`app/ocr_stub.py` defines the `OcrEngine` Protocol and a stub that returns
an empty `OcrPage` tagged `engine="ocr"` with the correct `reason_code`.
A page routed to OCR therefore has an empty `lines` tuple in every log and
test in this repository -- that is the stub being honest, not a bug. Swap in
a real engine by implementing `recognize()`; nothing else changes.

Because of that, the OCR cost saved by skipping the text layer is an
estimate, not a measurement: at a common 1-2 seconds per page for a CPU OCR
engine, the 10-page text fixture would take roughly 10-20 seconds through
OCR, against the 0.47s median measured here. The estimate is labelled as an
estimate everywhere it appears.
