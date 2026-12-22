# clawhunt-3037-site-about-content-schema

Order S4-SITE-009 (pid 3037) — **about-page content structure**: brand story, timeline and partner wall
for a fictional member-space platform.

This repository ships the *content layer* only: five Pydantic v2 block schemas, an HTML
allowlist sanitizer for the brand-story rich text, fictional seed data and pytest suites.
It has **no database, no network access and no third-party data SDK**; every value in the
seed module is invented.

| Block | Module class | Key rules |
| --- | --- | --- |
| brand_story | BrandStory | title 1–80 chars; body runs through the allowlist sanitizer in a field validator |
| timeline | Timeline / TimelineNode | 5–20 nodes, year required (1990–2100), month optional (1–12), title ≤ 20 chars, description ≤ 120 chars, ascending order |
| mission_values | MissionValues / MissionValue | 2–6 entries (title, description, icon name), icons unique |
| partner_wall | PartnerWall / Partner | media_id + non-empty name (also the image alt text) + optional link |
| contact_cta | ContactCTA | visit booking CTA; no phone / e-mail field can be expressed |

Every payload inherits the site-wide columns `id, org_id, site_id, created_at, created_by,
updated_at, deleted_at` through `BlockMeta`. `AboutPagePayload` groups the five blocks of one
site and rejects blocks that belong to different `site_id` values.

## Layout

    about_content/blocks.py     five block schemas + BlockMeta + AboutPagePayload
    about_content/sanitize.py   allowlist HTML sanitizer (p h2 h3 ul ol li strong em a img)
    about_content/seed.py       fictional seed data (organisation/site ids fixed for tests)
    scripts/ac_evidence.py      regenerates docs/checks/ac-evidence.log
    tests/                      72 pytest cases
    docs/checks/                raw pytest and evidence logs

## Environment

* Python 3.11+
* pydantic 2.x, pytest 8.x (declared in requirements.txt / pyproject.toml)

    python -m pip install -r requirements.txt

## Run the tests

    python -m pytest -v

Expected summary: 72 passed, exit code 0. A captured run lives in docs/checks/pytest.log.

## Regenerate the AC evidence log

    python scripts/ac_evidence.py > docs/checks/ac-evidence.log

The log is tab separated with the fixed fields AC / ITEM / EXPECTED / ACTUAL / RESULT / EVIDENCE.

## Sanitizer contract

* Output keeps only `p h2 h3 ul ol li strong em a img`; `script style iframe noscript template object embed svg`
  are removed together with their subtree.
* Every `on*` attribute is dropped whatever the case (`onclick`, `OnLoad`, `onMouseOver`).
* `a` keeps `href` / `title` / `target` and `img` keeps `src` / `alt` / `width` / `height`;
  `javascript:`, `vbscript:`, `data:` and `file:` URLs are dropped, and an `a` with
  `target=_blank` gets `rel="noopener noreferrer"`.
* Sanitising is idempotent.

## Integration points (this order depends on nothing else)

* The portal save handler calls `BrandStory(**payload)` (or `AboutPagePayload`); the sanitized
  `rich_text` is what must be persisted, never the raw editor HTML.
* The rendering layer takes `PartnerWall.alt_texts` as the `alt` of each logo.
* The visit-booking button links to `ContactCTA.booking_path` (default `/apply/visit`, handled by
  the membership-application order); no phone or e-mail is rendered.
* The migration for these blocks should create five tables sharing the `BlockMeta` column names,
  plus a JSONB `payload` column if the portal prefers one table — the schemas stay the same either way.

## Data

All seed data is fictional: the organisation, site and editor ids are fixed UUIDs, partner
names (云栖智造, 北岸物流, …) and timeline entries describe no real company or person.