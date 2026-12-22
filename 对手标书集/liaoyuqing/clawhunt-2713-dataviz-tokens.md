# clawhunt-2713-dataviz-tokens

A colour token set for data visualisation: two full modes (light and dark), eight categorical
series that stay distinguishable for deuteranopes and protanopes, sequential and diverging chart
ramps, and semantic plus neutral families for product surfaces. Every number quoted below is
produced by a script in this repository, so the palette can be re-measured rather than trusted.

```
tokens/            generated token set (JSON, strict per-mode JSON, CSS, TypeScript)
design/            editable palette source, colour swatch sheet, final Figma .fig + page-06 SVGs
design/figma/run/  read-only runtime readback, saved-.fig probe, evidence manifest (schema v2)
tools/             builders, acceptance checkers, read-only runtime verifier and probe
tests/             pytest suite that re-asserts the acceptance criteria
docs/checks/       measured tables written by the checkers, including Figma evidence (ac5)
docs/screenshots/  CVD simulations + real Figma Variables and page-06 captures
```

## Reproduce

```bash
python -m pip install -r requirements.txt
python tools/build_tokens.py     # palette source -> tokens/*, design/figma/variables.figma.json
python tools/build_figures.py    # -> design/figma/page-06-*.svg, design/palette-*.svg, docs/screenshots/*.png
python tools/check_all.py        # every acceptance checker, writes docs/checks/summary.log
python tools/check_figma_evidence.py  # re-reads final .fig offline (vendored runtime) + evidence + PNGs
python -m pytest -q              # same token criteria as tests
```

The build steps and all checkers need no network, database or Figma account. `python tools/check_all.py`
exits 0 only when all five acceptance groups pass; it currently reports:

```
check_ac1_tokens: exit=0 checks=13 pass=13 fail=0
check_ac2_dei:    exit=0 checks=8  pass=8  fail=0
check_ac3_cvd:    exit=0 checks=10 pass=10 fail=0
check_ac4_contrast: exit=0 checks=18 pass=18 fail=0
check_ac5_modes:  exit=0 checks=18 pass=18 fail=0
```

`python tools/check_figma_evidence.py` validates the delivered Figma source and its read-only
runtime evidence (152 checks, 0 failures). It recomputes variable values, binding histograms and
text layers from the descriptor, `tokens.json` and both page-06 SVGs. By default it also re-reads
the delivered `.fig` live through the vendored offline runtime `tools/vendor/openpencil-eval.mjs`
(+ `taffy.wasm`; Node 22 tested, no npm install or network) and requires its raw stdout to equal
`design/figma/run/saved-fig-probe.json` byte-for-byte. The bundled runtime is a derived read-only
build of OpenPencil CLI 0.18.0 with upstream and third-party licenses in `tools/vendor/`; setting
`OPENPENCIL_CLI_JS` to an external CLI is only an explicit override.

## Token families

`tokens/tokens.json` is one DTCG group named `color` with 104 tokens, each carrying both modes:

| family | keys | use |
| --- | --- | --- |
| `color.brand.1-10` | 10 | brand ramp, step 6 is the primary action colour |
| `color.success/warning/error/info.1-10` | 40 | feedback ramps, step 6 is the base |
| `color.gray.1-14` | 14 | neutral surfaces, borders and text, step 8 is the base |
| `color.chart.categorical.1-8` | 8 | series colours for bar/line/pie charts |
| `color.chart.sequential.1-7` | 7 | ordered magnitudes, low to high |
| `color.chart.diverging.1-9` | 9 | signed values around a neutral midpoint at step 5 |
| `color.bg/text/border/chart.*` | 15 | page, container, elevated, subtle surfaces; four text ranks; borders; axis, grid, label, tooltip |

```json
"color": {
  "$type": "color",
  "brand": {
    "6": { "$value": { "light": "#2F5BD4", "dark": "#6D8BF0" } }
  }
}
```

`tokens/tokens.light.json` and `tokens/tokens.dark.json` repeat the same 104 keys with a plain
string `$value`, for tools that want a single-mode file. `tokens/tokens.css` exposes
`--color-brand-6` style custom properties under `:root`, `[data-theme="dark"]` and a
`prefers-color-scheme: dark` block; `tokens/tokens.ts` exports the same map plus a
`token(name, mode)` helper. `docs/tokens-keys.md` lists every key with both values.

## How the palette was chosen

**Categorical.** Eight series must survive three viewing conditions: normal colour vision,
deuteranopia and protanopia. The set is built on two lightness tiers (four mid-dark, four light)
crossed with four blue-yellow positions, then tuned until all 28 pairs - not only neighbours -
clear a CIEDE2000 distance of 10 after simulation. A first hand-picked palette failed badly
(all-pairs minimum 1.15 under protanopia, series 1 and 6 collapsed); an Okabe-Ito style set
cleared the distance test but its black swatch disappeared on the dark page, so the final set
uses a mid-dark tier instead of black. Light mode: `#285EA6 #007578 #6C6C56 #A64017 #619DED
#4EB5B3 #D17873 #B39A35`. Dark mode lifts the same hues: `#6185D3 #009C9F #998F86 #CA5A32
#91C8FF #82DBD6 #FD9D8C #FADB6F`.

**Sequential.** One hue family, seven steps, monotonically decreasing lightness in light mode
and increasing in dark mode, so ordered data reads in the same direction in both themes.

**Diverging.** Nine steps, blue to red through a near-neutral fifth step (chroma below 6), which
keeps "no change" visually quiet instead of tinting it.

**Brand and semantic families.** Ramps are interpolated in CIELAB between three anchors per
family (tint, base, shade) with the base step pinned exactly to the agreed brand value, so the
scale stays perceptually even rather than sRGB-linear.

## Acceptance criteria and evidence

| criterion | artifact | check | measured |
| --- | --- | --- | --- |
| 1. token file parses and contains all agreed keys | `tokens/tokens.json` | `tools/check_ac1_tokens.py` | 104/104 keys, JSON + duplicate-key checks, both modes |
| 2. adjacent categorical CIEDE2000 >= 10 | `docs/checks/ac2-dei.md` | `tools/check_ac2_dei.py` | light min 21.86 (wrap 8-1: 56.99), dark min 21.37, 7/7 adjacent pairs each |
| 3. two CVD screenshots, all eight colours visible | `docs/screenshots/cvd-deuteranopia.png`, `cvd-protanopia.png` | `tools/check_ac3_cvd.py` | 8/8 colours >= 250 sampled pixels in both; min adjacent after simulation 11.72 (deutan) and 14.62 (protan) |
| 4. dark body-text contrast >= 4.5:1 everywhere | `docs/checks/ac4-contrast.md` | `tools/check_ac4_contrast.py` | dark worst 4.96 over 16 combinations, light worst 4.64; axis/border >= 3.0 for graphics |
| 5. colour variable collection has light and dark modes | `design/figma/2713-dataviz-tokens.fig`, `design/figma/run/figma-runtime-verify.json`, `docs/screenshots/figma-variables-modes.png` | `tools/check_figma_evidence.py` (+ `tools/check_ac5_modes.py` for the descriptor) | Figma-saved `.fig`: one `Brand color` collection, modes `light`/`dark`, 104 COLOR variables x 2 persisted values; page 06 has two 1280x1720 frames (explicit + resolved mode per frame) with 258 bound paints each, 0 unbound; variables panel shows both mode columns |

Contrast follows WCAG 2.2 relative luminance; colour distance follows CIEDE2000 with the
Sharma (2005) parametric weights, validated against the published test pairs in `tools/colorlib.py`.
Simulation uses the Machado, Oliveira and Fernandes (2009) matrices at severity 1.0, applied in
linear RGB.

## Figma source, variables and page 06

The Figma deliverable is `design/figma/2713-dataviz-tokens.fig` (111446 bytes, sha256
`428e9fb2d805d2a4441bfd5757ca4b9be923a7658fd6e9a4cdedb99f9708e03b`), a native `.fig` file saved from
Figma Desktop 126.12.8. It is a ZIP container with `canvas.fig` (Kiwi), `meta.json`, `thumbnail.png` and
`images/`; its metadata records `file_name` `clean-candidate-2713` and `exported_at`
`2026-12-19T14:52:35.945Z`. Open it locally in Figma Desktop (or import it as a `.fig` source) and inspect:

* **Variables** - the only collection is `Brand color`, with modes `light` (default) and `dark`;
  104 COLOR variables named `color/brand/1`, `color/bg/page`, `color/chart/categorical/1`, ... each with
  a light and a dark value. Representative values: `color/bg/page` light `#F6F7F9` / dark `#0C0F15`;
  `color/brand/6` light `#2F5BD4` / dark `#6D8BF0`; `color/text/1` light `#12161D` / dark `#F4F6F9`;
  `color/chart/categorical/1` light `#285EA6` / dark `#6185D3`.
* **Page `06 图表与深色模式`** - one page, two 1280x1720 top-level frames: `06 图表与深色模式 · Light`
  at (0, 0) and `06 图表与深色模式 · Dark` at (1380, 0). Each frame contains 198 child nodes
  (104 TEXT, 62 RECTANGLE, 18 ELLIPSE, 14 VECTOR) and explicitly pins its mode: the frame's own
  explicitModeId and resolvedModeId both equal that mode's id. Each frame has 258 solid paint slots bound to variables (48 distinct
  variables per frame), 0 unbound solid paints. Charts, surfaces, borders, labels and tooltips all
  reference the `Brand color` variables, so the Light and Dark frames render the matching mode values.
* **Evidence** - `design/figma/run/figma-runtime-verify.json` is a verbatim read-only Figma Plugin API
  readback from the imported document (`generatedAt` `2026-12-19T14:59:40.423Z`);
  `design/figma/run/saved-fig-probe.json` is a read-only parse of the delivered, Figma-saved
  `.fig` confirming the 104 variables x 2 values, two frames, binding histograms and 104 text layers per
  frame persisted in the file. `docs/screenshots/figma-variables-modes.png` is the Figma Variables panel
  with `Brand color`, 104 variables and the light/dark columns; `docs/screenshots/figma-page06-overview-both-modes.png`
  shows both frames side by side at 40%. Both are unedited 2560x1440 captures.

`tools/check_figma_evidence.py` pins the SHA-256 of the `.fig`, report, probe, vendored runtime + wasm
and both PNGs, validates the ZIP container and its metadata, verifies the runtime readback against the
descriptor/SVGs, checks the persisted values in the saved `.fig`, re-runs the read-only probe live with
the vendored offline runtime and requires identical output bytes, and samples the screenshots for the
expected light/dark colours and layout brightness. `design/figma/README.md` describes the variable naming and re-verification steps;
`design/figma/RUNBOOK.md` is the delivery runbook. The legacy descriptor
`design/figma/variables.figma.json`, both page-06 SVG models and `design/palette-source.json` remain in
the repository as the single editable colour source used to generate and cross-check everything above.


## Notes

* The chart data is fictional (`Series 1-8`, monthly member counts); no client data is included.
* Example hosts in any text use `example.com`/`example.invalid`; people, teams and companies are
  invented.
* Generated files carry a "generated by" header - change `design/palette-source.json` and rebuild
  instead of editing `tokens/*` by hand.
* Python 3.11 is the tested interpreter; the checkers avoid third-party colour packages so the
  measurements are auditable, and only Pillow is needed to rebuild the PNG screenshots.
