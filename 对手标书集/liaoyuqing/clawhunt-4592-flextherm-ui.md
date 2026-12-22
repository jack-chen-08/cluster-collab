# ThermaCARE Medical — corporate site UI redesign

A complete visual design system and high-fidelity mockup set for a fictional medical warming-device maker, delivered as reviewable artwork rather than as a running product. The brand, the products, the hospitals in the case studies and every contact detail are invented; no client material is reproduced.

- **Scope:** design only — no front-end or back-end application is included.
- **Canvas:** desktop 1440 x 900 at device scale factor 2 (2880 x 1800 exports), mobile 390 x 844 (780 x 1688).
- **Pages:** home, products & services, product detail, case studies, about & contact, plus a mobile home.
- **Status:** every check in `tools/check_delivery.py` passes; see `docs/checks/check_delivery.log`.

## Directory

```
design/
  tokens.json           colours, type scale, spacing, radius, shadow, grid
  pages/*.svg           6 layered page sources, text kept as editable <text>
  components/*.svg      7 component sheets (button, input, card, tag, nav, footer, product card)
  components.md         component table: states, sizes, token mapping
  figma-import.md       import notes that travel with the artwork
docs/
  spec.md               colour / type / spacing / component / accessibility spec
  figma-import.md       full Figma import guide
  checks/*.log          capture, SVG export, contrast and delivery-check logs
site/                   6 HTML pages + assets/css/site.css (the render source for the artwork)
shots/                  desktop, mobile and full-page PNG exports
tools/
  build_components.py   regenerates the 7 component sheets
  build_spec.py         regenerates docs/spec.md from tokens.json
  export_svg.mjs        renders each page and writes design/pages/*.svg
  capture.mjs           screenshots at 1440x900 and 390x844, dsf 2, plus full-page copies
  contrast_audit.py     recomputes WCAG ratios from the token values
  check_delivery.py     asserts the delivery itself, exits 0 only when everything passes
```

## Reproduce

```
npm install                          # one dependency: playwright-core (node_modules is not committed)
python tools/build_components.py     # design/components/*.svg
python tools/build_spec.py           # docs/spec.md from design/tokens.json
node tools/export_svg.mjs            # design/pages/*.svg from site/*.html
node tools/capture.mjs               # shots/desktop, shots/mobile, shots/full
python tools/contrast_audit.py       # docs/checks/contrast.log
python tools/check_delivery.py       # docs/checks/check_delivery.log, exit 0 = pass
```

`export_svg.mjs` and `capture.mjs` drive a local Chromium. They look for it in the Playwright browser cache (`%LOCALAPPDATA%\ms-playwright` on Windows, `~/.cache/ms-playwright` elsewhere) and can be pointed at any Chrome/Chromium with `PW_CHROMIUM` or `CHROME_PATH`. If the cache is empty, run `npx playwright install chromium` once. No network access is needed at run time and no webfont is loaded (the pages use a system font stack).

Verified from a clean clone: `git clone` → `npm install` → `node tools/export_svg.mjs` prints the six canvas sizes below and `python tools/check_delivery.py` exits 0.

## What maps to what

| Requirement | Delivered as |
|-------------|--------------|
| Editable design source | `design/pages/*.svg` (layered, live text) + `design/tokens.json` + `design/components/*.svg`; see `docs/figma-import.md` for the Figma route |
| Five high-fidelity desktop pages | `shots/desktop/*-1440x900.png` (2880 x 1800) and full-page copies in `shots/full/` |
| Mobile home | `shots/mobile/home-mobile-390x844.png` (780 x 1688) and `shots/full/home-mobile-full.png` |
| Colour, type and component rules | `docs/spec.md`, generated from `design/tokens.json` |
| Visual concept and layout decisions | `docs/spec.md` sections 1 and 9 |
| Two revision rounds | process in `README` below and in `CHANGELOG.md` |

## Swapping in real copy

1. Edit the text in `site/*.html` (each block also carries `data-layer`, which becomes the SVG group name).
2. Keep the string lengths close to the current ones: the type sizes and line lengths are tuned for the present wording, and the SVGs are rendered from the live layout.
3. Re-run `node tools/export_svg.mjs` and `node tools/capture.mjs`, then `python tools/check_delivery.py`.
4. Replace the palette by editing `design/tokens.json` and the `--c-*` custom properties at the top of `site/assets/css/site.css`, then re-run `python tools/build_spec.py` so the spec cannot drift from the tokens.

## Two revision rounds

Round 1 accepts structural feedback (section order, page composition, type scale). Round 2 accepts finishing feedback (spacing, colour weight, copy trimming, image treatment). Each round is one batch: comments arrive together, are applied together, and come back with a refreshed screenshot set and a `CHANGELOG.md` entry. Straightforward requests inside that scope are handled without a further round; a change of direction becomes a new scope, not a third round.

## Known limits

- No `.fig` file: no Figma seat was available, so the source is layered SVG plus tokens. `docs/figma-import.md` is the one-way path into Figma.
- Fonts are a system stack, not a licensed typeface. A branded family can be dropped in by changing `typography.families` and one CSS variable.
- The artwork is static: buttons and inputs show their states, but nothing is wired up. Prototype links are a separate scope.