# ENG40008 presentation deck

Slidev deck for the ENG40008 Engineering Technology Project B presentation
(10-minute talk + 5-minute Q&A). Light theme, matching the visual language of
the docs site homepage. Published alongside the docs at
<https://tinyrl-industrial.leekaize.com/slides/>.

## Run

```sh
cd slides
npm install
npm run dev       # presenter view at localhost:3030 (playable video, overview)
npm run build     # static build to dist/
npm run export    # PDF to slides-export.pdf; -- --format png for page images
```

`npx slidev export --with-clicks --output slides.pdf` exports every click
state as a page; the tracked `slides.pdf` is that export. Export uses
Playwright Chromium (system libraries via
`sudo npx playwright install-deps chromium`).

Note: the built deck is an ES-module SPA, so it needs a static server
(`python3 -m http.server`, `npx serve`, ...) and cannot run from `file://`.

## Deploy

The deck ships with the docs site: `bash docs/deploy.sh` (or `npm run deploy`
from `docs/`) builds the docs, rebuilds the deck with `--base /slides/`,
mounts it under the docs dist and uploads both to Cloudflare Pages as one
deployment:

- docs: <https://tinyrl-industrial.leekaize.com>
- deck: <https://tinyrl-industrial.leekaize.com/slides/>

## Page map (14 slides)

| Page | Content | Scene | Sources |
|---|---|---|---|
| 1 | Cover: title, author, supervisor | - | - |
| 2 | Why now: Müller (arXiv:2502.05392 §1, Feb 2025) + Reynolds ("What Is Your Manufacturing Data Actually Worth?", Oct 2026) quotes + takeaway chips | - | quotes verbatim from the cited sources |
| 3 | Prior work: Stream-X (arXiv:2410.14606 v3) + TinyRL repo | - | screenshots in `public/figs/` |
| 4 | System overview scene | HeroScene (hover hint) | - |
| 5 | Three RQs (paper verbatim) + RQ pills on green arrows | HeroScene `arrow-green no-caption` | paper RQ wordings |
| 6 | Learn 1/2: core / wrapper / footprint | HeroScene `:focus="0"` | paper Table A-I, II, full-net section |
| 7 | Learn 2/2: monitor loop + governance + Fig. 2 | - | paper Algorithms 1-2, Table A-I |
| 8 | Publish: wire contract + bandwidth/token/governance | HeroScene `:focus="1"` | paper Table A-II, III |
| 9 | Ask 1/2: the ask sequence | HeroScene `:focus="2"` | paper ask loop section |
| 10 | Ask 2/2: tour stages A1-A3 cascade + the evidence-equation pills (surprises + position = evidence) | - | paper Figs. A1-A3 (run-20261122-203729) |
| 11 | Feedback 1/2: outcomes | HeroScene `:focus="3"` | paper RQ3 answer, safeguards section |
| 12 | Feedback 2/2: testbed photo + demo video embed + link | - | paper Fig. 3; Short vH_Hpr08dkY |
| 13 | What this makes possible + SDG 8/9/12/17 | - | paper token arithmetic, Table II |
| 14 | Test setup + future work + reproducibility link | - | paper Table A-I, conclusion, discussion |

## Where things come from

- Every number on the deck was checked against the submitted final paper
  (paper-v13) or a measured artifact; the figure pills use the tour figure's
  own channel colours (see `tests/bench/tools/plot_percond_tour.py`).
- `components/HeroScene.vue`, `sceneData.ts`, `isoTones.ts` are copied from
  `docs/.vitepress/theme/components/` (the docs site is the source of truth).
  Deck-only additions on `HeroScene.vue`:
  - `focus` (number): pins one quadrant's highlight (0 learn, 1 publish,
    2 ask, 3 feedback); hover still overrides live, PDF keeps the pinned zone.
  - `no-caption` (bool): hides the zone description card (the slide heading
    already carries it).
  - `arrow-green` (bool): green floor arrows, used only on the RQ slide to
    match the RQ pills; every other slide keeps the docs default grey.
  - unique gradient/clip ids (uid suffix): Slidev keeps all slides in one
    document, and shared ids made shadows and cylinder gradients vanish on
    every slide except the first scene.
  - `styles/index.css` `.scene-box` rules: let aspect-matched wrappers size
    the svg and disable the float animation (keeps slide-5 geometry fixed).
  If the scene changes on the docs site, re-copy the three files and re-apply
  these edits.
- `styles/index.css` defines the `--vp-c-*` variables the scene expects
  (values from VitePress's own `vars.css`, light block) plus `--deck-green`,
  and the slide-10 pill colours (`.pill-score`, `.pill-position`,
  `.pill-evidence`).
- `public/figs/`:
  - `fig1-system.png`, `fig2-lifecycle.png`, `fig3-testbed.jpg`,
    `figA1/A2/A3-stage1/2/3.png` extracted from the submitted paper document.
  - `stream-x.png`, `tinyrl.png`: screenshots provided by the author.
