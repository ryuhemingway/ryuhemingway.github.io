# ryuhemingway.github.io

Personal site, software &amp; AI engineering portfolio for Ryu Hemingway.

Static and hand-written. No framework, no build step, no JavaScript, no tracking.

```
index.html      the whole page
styles.css      the whole design: tokens, the rail, plates and tags, print, ~1,000 lines
favicon.svg
assets/
  Ryu-Hemingway-Resume.pdf
  img/          Ghost screenshots, cropped to the app window (jpg + webp),
                two figures from the Huffman coding research paper (png),
                the method diagram from the CS5100 pose-distillation report (png)
  fonts/        Zen Kaku Gothic New 400, 500 and 700, latin woff2 subsets
                (~29 KB together), self-hosted, OFL licensed
  media/        the 30-second Ghost video (with sound) and two silent demos:
                Milky Way (tool action) and golden retriever (local small model),
                each behind a poster frame
```

Screenshots ship as `<picture>` with a WebP source and a JPEG fallback. The demo videos are
`preload="none"` behind poster frames, so they cost nothing until someone presses play.

## Page order

Ordered for a recruiter's first skim, with the engineering detail further down:

1. Name, role, degree and specialty, availability and graduation, and all five actions on the
   left of the rail; Ghost on a white plate with its kraft spec tag on the right. All of it fits
   the first viewport at 1440×900 and 1280×800. A sticky top bar carries the section links and the résumé
2. Experience, job title first (Leadway, then Integrated Agentics)
3. Projects: Ghost summary, demo, four highlights, then the full engineering deep dive in a
   `<details>` block, which saves about 3,000 px of scrolling
4. Research, Skills, Education & background, Contact

## Type and layout

The look is a plain-goods catalogue (redesigned 18 December 2026, replacing the dark night-sky
theme): a recycled-card ground (`#f6f5f1`), work shown on white plates with a hairline rule,
specs on kraft hang tags (`#c9b08a`), near-black ink with two quieter steps, and one wine red
(`#8a1c2b`) for links and focus. It is flat by rule: no shadows, glows, gradients or blur.

One face, Zen Kaku Gothic New, sets everything; it is self-hosted from `assets/fonts/` with
`font-display: swap`, so the page makes no third-party request. Its latin subset has no Θ or ≤,
which fall back to `system-ui`; it also has no tabular figures, so spec values are right-aligned.
The request-path diagrams use the system monospace.

Everything hangs from one off-centre rail at 30% of the column (`--rail` in `styles.css`): section
titles sit left of it and stick while their section scrolls; content sits right of it. Below
980 px the rail folds into one column and the Ghost tag drops below its plate. The one motion is
the hero tag settling on its string once on load, off under `prefers-reduced-motion`.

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

Every number on the page traces to something checkable. Most come from `METRICS.md` in the Ghost
repo, which `script/metrics.sh` generates from the working tree; the rest are re-derived by the
commands below. Exact counts are used where a generated source exists (`80` tools). Ghost's line
and test counts were removed from the page on 18 December 2026 at Ryu's request; do not restore them.
Last re-derived **29 September 2026** against Ghost 4.0.0. 4.0.0 shipped from an uncommitted
working tree, so there is no commit hash to cite; re-derive against the next release commit.

| Claim                                                                                     | How to re-check                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 80 tools                                                                                  | `manifest("ghost_*"` entries in `Sources/Ghost/Services/GhostCapabilityHarness.swift`. Count the manifest, not `ghost_*` string literals, which include aliases and references and come to 88               |
| 20+ paying customers; every release since 2.0 traces to a user-reported issue | Ryu's own licensing and support records (Stripe, release notes in `ryuhemingway/Ghost-App`). Not re-derivable from a public source: confirm with Ryu before changing either figure |
| 8 providers + BYO CLI                                                                     | cases in `Sources/Ghost/Models/GhostProvider.swift`                                                                                                                                                         |
| Version 4.0.0, September 2026                                                             | `VERSION` in the Ghost repo; `gh release list --repo ryuhemingway/Ghost-App`                                                                                                                                |
| 14 intent kinds, 4 risk tiers, CI-regenerated metrics                                     | the "Intent kinds" and "Tool risk tiers" rows of Ghost's `METRICS.md`, produced by `script/metrics.sh`. Line coverage currently reports `n/a` and is no longer claimed on the page                          |
| ~250 ms of blocked UI before retrieval moved off the main thread                          | self-measured during the 2026-08 daily-use audit; **no generated source in the Ghost repo** — do not move this figure onto the résumé or anywhere it would be read as a re-derived metric                   |
| Roughly thirty document and source-code formats                                           | `readableExtensions` in `Sources/Ghost/Services/GhostDocumentText.swift` (32 as of Ghost 4.0.0)                                                                                                             |
| Graduating April 2028                                                                     | Northeastern program record                                                                                                                                                                                 |
| Leadway International, B2B wholesale distributor, role level only | my own engagement. Client revenue, internal operational percentages, the ERP product name and who approved the work are **not** published. Since the 2026-09-28 contract the application architecture is confidential too, so the page describes only what the work does as a customer or employee would see it: the RAG chatbot on the online store (answers from the store's own pages with a cited page, live prices from the product page, hand-off to customer service, an evaluation set before each change) and the employee intranet portal in build (announcements, request forms routed to an approver, a planned policy assistant) and the AI financial dashboard in design (read-only, finance leads, every AI answer shows its computed numbers and source). The dashboard never shows the client's financial figures, competitor or supplier names, or who has access. Nothing about the data path, retrieval design or hosting. Restore any of it only with the client's written OK. The LLM order-intake project was removed from the page on 18 December 2026 because Ryu is no longer doing it; do not restore it. Dates: chatbot live since November 2026, portal in build since December 2026, dashboard in design since November 2026, all from Ryu's own records. The old "vector similarity results are fused" line described something that was never built and is gone from the page and from Skills |
| 244 lessons, execution-based grading                                                      | `counts.total` in `curriculum/_index.json` and `tests/test_execution_grading.py` in the curriculum repo (private). Say "lessons", not "authored lessons": only 74 of the 244 are authored, 170 are migrated |
| Huffman figures and claims                                                                | figures in the paper repo `ryuhemingway/Lossless-Data-Compression-Research---Huffman-Coding-Algorithm`; reproduce with `empirical_analysis.py`, seed 42                                                     |
| 3D pose distillation (CS5100 team project): 3.27× / 3.94× batch-32 speed, 61.2 → 68.2 / 72.7 mm MPJPE, 62–67% MPJPE and 30–43% PA-MPJPE recovered, 0.56% of weights, ~9 min training | the README and `results/README.md` of `ParkerCai/fast-body-lora` (public, MIT) and the team's final report. The encoder diagnostic ("closed most of the gap") is in the report only, not committed to `results/`, so the page gives it without numbers. Teammates are not named on the page (Ryu's rule, 2026-12-18): the Team row states Ryu's own role (results tables and analysis) and credits the rest to Ryu's teammates, and the diagram is credited to the team report; never imply Ryu ran the training or made the figures. The report's demo figure shows raw 3DPW camera frames of a real person and is deliberately **not** on the page (the repo's own demos use rendered poses) |
| Small-model claims (schema narrowing, KV-prefix reuse, streaming fallback, vision gating) | `GhostLocalToolSelector` and `DirectAPIClient+ToolLoops.swift` in the Ghost source                                                                                                                          |
| gemma-4-e2b, no API key, no network                                                       | the golden retriever demo in the Ghost README, filmed on LM Studio                                                                                                                                          |

If Ghost changes, update the proof row at the top of `index.html`, the Ghost facts box, and the
résumé PDF together, so a recruiter
reading both never sees two different numbers.

`assets/Ryu-Hemingway-Resume.pdf` was replaced on 25 September 2026 with the 2027 résumé, and the page was updated to agree with it.
Its source of truth is `~/Desktop/Internships/Resume/Ryu_Hemingway_Resume_2027.docx`;
edit that, export to PDF from Word, and copy the result over `assets/Ryu-Hemingway-Resume.pdf`.
