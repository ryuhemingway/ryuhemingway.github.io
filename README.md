# ryuhemingway.github.io

Personal site, software &amp; AI engineering portfolio for Ryu Hemingway.

Static and hand-written. No framework, no build step, no JavaScript, no tracking.

```
index.html      the whole page
styles.css      the whole design: tokens, the hero, rows and folds, print
favicon.svg
assets/
  Ryu-Hemingway-Resume.pdf
  img/          the black hole's still image (webp), the star tiles (svg), Ghost screenshots, cropped to the app window (jpg + webp),
                two figures from the Huffman coding research paper (png),
                the method diagram from the CS5100 pose-distillation report (png)
  fonts/        Zen Kaku Gothic New 400, 500 and 700, latin woff2 subsets
                (~29 KB together), self-hosted, OFL licensed
  media/        the orbiting black hole loop, the 30-second Ghost video (with sound) and two silent demos:
                Milky Way (tool action) and golden retriever (local small model),
                each behind a poster frame
```

Screenshots ship as `<picture>` with a WebP source and a JPEG fallback. The demo videos are
`preload="none"` behind poster frames, so they cost nothing until someone presses play.

## Page order

Ordered for a recruiter's first skim, with the engineering detail folded behind `<details>`:

1. Name, role, degree and specialty, availability and graduation, the résumé and contact actions, and
   one line of proof, all in the first screen at 1440×900 and 1280×800
2. Experience: job title, employer and dates first (Leadway, then Integrated Agentics)
3. Projects: Ghost summary, screenshot, the 30-second video and four highlights; the full engineering
   deep dive, the Milky Way demo and the small-model section are folded
4. Research: the main result and a link for each project; method, charts and setup are folded
5. Skills, Education (earlier work and volunteering folded), Contact

## Type and layout

The look is Interstellar, the film (redesigned 30 December 2026, replacing the light plain-goods
catalogue): one black hole in a midnight sky (`#162039`) with small stars that twinkle slowly, warm
off-white text, and one accent, the gold of the accretion disc (`#f2c37e`), for links, focus and fold
marks. There are no cards and no JavaScript, and the copy makes no space jokes.

The black hole is not a photo or a film still. It is ray-traced locally: light paths are bent around a
non-rotating black hole and past a thin disc that orbits faster near the centre. It ships as a 12-second
seamless loop (AV1 under 1 MB, H.264 fallback) over a still image. The file is light on exact black and
`.disc` is screened over the sky, so only the light shows; `.shadow` beneath it hides the stars behind
the hole. Keep both out of any wrapper that has a transform, opacity or z-index, or the blend breaks.

As the page scrolls, the black hole shrinks into its own column on the right and stays there, and each
block of content is pulled into it as it leaves the top of the screen. On narrow screens it settles
under the top bar and blocks are drawn up into it. This is all CSS (`animation-timeline`), so it runs
backwards on scrolling up. Browsers without scroll timelines, and anyone who prefers reduced motion,
get the still image and a page that scrolls normally. `--edge` is the line where content lets go;
`scroll-padding-top` keeps linked headings below it.

The stars are five small SVG tiles: one fixed field and four that fade at different speeds (6.5 to 11
seconds). Text carries a halo in the sky colour so a star never reads as punctuation.

One face, Zen Kaku Gothic New, sets everything; it is self-hosted from `assets/fonts/` with
`font-display: swap`, so the page makes no third-party request. Its latin subset has no Θ or ≤,
which fall back to `system-ui`. The request-path diagrams use the system monospace.

All of the motion stops under `prefers-reduced-motion`.
Print is dark on white without the picture or stars, and includes only the folds that are open.

## Run it locally

```bash
python3 -m http.server 4321
# -> http://localhost:4321
```

## Deploy (GitHub Pages)

The repo name `ryuhemingway.github.io` is what makes this serve at the root domain.

```bash
gh repo create ryuhemingway.github.io --public --source=. --remote=origin --push
```

Then in **Settings -> Pages**, set _Source: Deploy from a branch_, branch `main`, folder `/ (root)`.
Live at `https://ryuhemingway.github.io` within a minute or two. After that, updates are `git push`.

## Keeping it honest

Every number on the page traces to something checkable, using the checks below. Counts come from the source tree where one exists. Ghost's line
and test counts were removed from the page on 18 December 2026 at Ryu's request; do not restore them.
Last re-derived **29 September 2026** against Ghost 4.0.0. 4.0.0 shipped from an uncommitted
working tree, so there is no commit hash to cite; re-derive against the next release commit.

| Claim                                                                                     | How to re-check                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 80+ tools | the tool descriptors in `Sources/Ghost/Models/GhostToolRegistry.swift`, one `ghost_*` name each: 82 on 30 December 2026. Say "tools", not "permission-gated tools": 72 sit behind a capability switch and 10 use the `.dedicated` gate (on-device memory, checklist, index search). The registry replaced the old `manifest("ghost_*")` list, so `script/metrics.sh` no longer finds them |
| 20+ paying customers; every release since 2.0 traces to a user-reported issue | Ryu's own licensing and support records (Stripe, release notes in `ryuhemingway/Ghost-App`). Not re-derivable from a public source: confirm with Ryu before changing either figure |
| 8 providers + BYO CLI                                                                     | cases in `Sources/Ghost/Models/GhostProvider.swift`                                                                                                                                                         |
| 14 intent kinds, 4 risk tiers | the cases of `GhostIntentKind`, and of `Risk` in `GhostCapabilityHarness.swift`. The page no longer says CI regenerates the metrics (removed 30 December 2026): Ghost's `script/metrics.sh` looks for the old tool list and finds none, so `METRICS.md` is out of date |
| ~250 ms of blocked UI before retrieval moved off the main thread                          | self-measured during the 2026-08 daily-use audit; **no generated source in the Ghost repo** — do not move this figure onto the résumé or anywhere it would be read as a re-derived metric                   |
| Roughly thirty document and source-code formats                                           | `readableExtensions` in `Sources/Ghost/Services/GhostDocumentText.swift` (32 as of Ghost 4.0.0)                                                                                                             |
| Graduating April 2028                                                                     | Northeastern program record                                                                                                                                                                                 |
| Leadway International, B2B wholesale distributor, role level only | my own engagement. Client revenue, internal operational percentages, the ERP product name and who approved the work are **not** published. Since the 2026-09-28 contract the application architecture is confidential too, so the page describes only what the work does as a customer or employee would see it: the RAG chatbot on the online store (answers from the store's own pages with a cited page, live prices from the product page, hand-off to customer service, an evaluation set before each change) and the employee intranet portal in build (announcements, request forms routed to an approver, a planned policy assistant) and the AI financial dashboard in design (read-only, finance leads, every AI answer shows its computed numbers and source). The dashboard never shows the client's financial figures, competitor or supplier names, or who has access. Nothing about the data path, retrieval design or hosting. Restore any of it only with the client's written OK. The LLM order-intake project was removed from the page on 18 December 2026 because Ryu is no longer doing it; do not restore it. Dates: chatbot live since November 2026, portal in build since December 2026, dashboard in design since November 2026, all from Ryu's own records. The old "vector similarity results are fused" line described something that was never built and is gone from the page and from Skills |
| 244 lessons, execution-based grading                                                      | `counts.total` in `curriculum/_index.json` and `tests/test_execution_grading.py` in the curriculum repo (private). Say "lessons", not "authored lessons": only 74 of the 244 are authored, 170 are migrated |
| Huffman figures and claims                                                                | figures in the paper repo `ryuhemingway/Lossless-Data-Compression-Research---Huffman-Coding-Algorithm`; reproduce with `empirical_analysis.py`, seed 42                                                     |
| 3D pose distillation (CS5100 team project): 3.27× / 3.94× batch-32 speed, 61.2 → 68.2 / 72.7 mm MPJPE, 62–67% MPJPE and 30–43% PA-MPJPE recovered, 0.56% of weights, ~9 min training | the README and `results/README.md` of `ParkerCai/fast-body-lora` (public, MIT) and the team's final report. The encoder diagnostic ("closed most of the gap") is in the report only, not committed to `results/`, so the page gives it without numbers. Teammates are not named on the page (Ryu's rule, 2026-12-18): the Team row states Ryu's own role (results tables and analysis) and credits the rest to Ryu's teammates, and the diagram is credited to the team report; never imply Ryu ran the training or made the figures. The report's demo figure shows raw 3DPW camera frames of a real person and is deliberately **not** on the page (the repo's own demos use rendered poses) |
| Small-model claims (schema narrowing, KV-prefix reuse, streaming fallback, vision gating) | `GhostLocalToolSelector` and `DirectAPIClient+ToolLoops.swift` in the Ghost source                                                                                                                          |
| gemma-4-e2b, no API key, no network                                                       | the golden retriever demo in the Ghost README, filmed on LM Studio                                                                                                                                          |

The Ghost version number was removed from the page on 30 December 2026 because it went stale between
releases.

If Ghost changes, update the proof line at the top of `index.html`, the Ghost summary, and the
résumé PDF together, so a recruiter
reading both never sees two different numbers.

`assets/Ryu-Hemingway-Resume.pdf` was replaced on 25 September 2026 with the 2027 résumé, and the page was updated to agree with it.
Its source of truth is `~/Desktop/Internships/Resume/Ryu_Hemingway_Resume_2027.docx`;
edit that, export to PDF from Word, and copy the result over `assets/Ryu-Hemingway-Resume.pdf`.
