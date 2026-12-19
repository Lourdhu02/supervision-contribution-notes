# Supervision Contribution Notes: plan

**Role:** the one project you contribute to.
**Size:** about 2 hours a week, every week (104 hours in the year).
**Repository:** https://github.com/roboflow/supervision

## Why this project

Of sixteen projects examined, it is the only one that combines a well-known name, a direct match with your skills, fast review for outside contributors and a written welcome for AI coding assistants.

- 52.1k stars, MIT, run by Roboflow.
- 14 of the 25 most recently merged pull requests came from outside contributors, with a median of under four hours from opening to merge (checked 18 December 2026).
- Recent merged work is YOLO, COCO, Pascal VOC and LabelMe loaders and exporters, mask encoding and the slicer for large images.
- Lannotex can integrate with it, which produces real bug reports.
- Volume is high and rising: 243 merged pull requests in November 2026. Small fixes are found fast by many people, so real Lannotex data is the advantage.

Evidence: [RESEARCH.md](RESEARCH.md) and [docs/research/](docs/research/README.md).

## Their rules for AI-assisted work

Read the originals before your first pull request:

- https://raw.githubusercontent.com/roboflow/supervision/develop/.github/CONTRIBUTING.md
- https://raw.githubusercontent.com/roboflow/supervision/develop/docs/contributing/ai_assisted.md

In summary:

- AI coding assistants are welcome. You must understand, test and be able to maintain what you submit.
- Start from an issue or a clear problem statement.
- For a bug, write the failing test first.
- Run pre-commit and pytest yourself.
- Write the pull-request description yourself and say when an assistant wrote a substantial part.
- Keep "Allow edits by maintainers" on.
- A signed contributor agreement (CLA) is required.

## First month (about 10 hours)

### Week 1: no pull request

- [ ] Read CONTRIBUTING.md, the AI-assisted guide and AGENTS.md.
- [ ] Set up with uv and run the test suite.
- [ ] Export real Lannotex projects in YOLO, COCO, Pascal VOC and LabelMe.
- [ ] Load each through `DetectionDataset.from_*` and write it back with `as_*`. Pass `mask_rasterizer` explicitly for COCO.
- [ ] Write down every real mismatch in [integration/](integration/README.md), one file per format.
- [ ] Rule out behaviour upstream already documents, using [format-edge-cases.md](docs/research/format-edge-cases.md).
- [ ] Search merged and open pull requests for each mismatch before claiming it. The area is crowded.

### Week 2

- [ ] Re-run the reproducer on `develop` the same day, then file one issue with it. Add one line of background: you maintain an annotation tool with these four formats and found this while round-tripping.
- [ ] Open the first pull request: failing test first, smallest fix, changelog line, parametrized tests.
- [ ] Sign the CLA.
- [ ] Write the description by hand and follow the disclosure rules in upstream's contributing guide.
- [ ] Answer the automated review points.

### Week 3: move to a less crowded area

- [ ] Ask on #2318 whether the `as_coco` and `as_pascal_voc` oriented-box slice is still taken (claimed in a comment in July 2026, no pull request seen). Agree the design with a maintainer before writing code, because COCO and VOC have no standard rotated-box field.
- [ ] Alternative: a second Lannotex finding from week 1, or offer to review the open `TrainingSlicer` work on #1996.
- [ ] See the ranked list in [open-issues.md](docs/research/open-issues.md).

### Week 4

- [ ] Leave two short reviews, written by you, on other people's dataset or slicer pull requests.
- [ ] Triage: comment on #3051 that #3068 already added the minimum-dependency CI job, and on #316 that 0.22.0 added lazy loading, so a maintainer can close them.
- [ ] A performance pull request only if week 1 found a measured slowdown on Lannotex-sized data. COCO RLE encoding and decoding were already vectorised in December 2026.

## After the first month

Stand out through depth, because small fixes are crowded:

- Cross-format round-trip correctness, recorded in [integration/](integration/README.md).
- Benchmarks with numbers.
- CI and packaging work, after asking first.
- Reviewing other people's dataset pull requests.
- Triage: confirming whether old issues are already fixed, with evidence.
- Gaps you hit in the VLM output parsers while building project 01.

## Avoid

- Several pull requests open at once.
- Narrow features, breaking API changes without a deprecation cycle, and new `from_<model>` connectors.
- Top-level imports of heavy dependencies, and Python loops where NumPy belongs.
- Forks owned by an organisation.
- Edge cases an agent found that have no real data behind them.
- Pasting AI text into review replies.

## Risks

- One maintainer reviews nearly everything: that account merged all 60 most recent pull requests.
- Small one-line fixes are crowded: pull-request numbers went from about 2,300 to 3,350 in six months, and 222 pull requests merged from 1 to 17 December 2026. A bug can be fixed by someone else between finding and filing.
- A maintainer role is not offered up front. Upstream says it goes to long-term contributors with Roboflow's agreement. No hire from the contributor pool was found. Treat both as unproven outcomes, not goals.
- Fast releases: a new minor version every two to six weeks and a three-minor-release deprecation window, so deprecated APIs can go within about three months.
- The CLA and company control.

## Runner-up: Pillow

Switch to it if supervision's reviewer becomes a bottleneck. No contributor agreement, independent, fast merges, and Lannotex already depends on it. Many fixes need C. https://github.com/python-pillow/Pillow

Re-checked on 18 December 2026: still no contributor agreement in its guide, and 13 of its 25 most recent merges came from outside contributors. It remains the runner-up.

Decision rule for the quarterly reviews in [reviews/](reviews/README.md): consider switching if two pull requests in a row wait more than two weeks for a first review, or if two planned fixes in a quarter are merged by someone else first.

## Changes after research, 18 December 2026

Supervision is still the right target. Evidence and method: [docs/research/](docs/research/README.md).

1. **Numbers in "Why this project" refreshed.** 14 of the 25 most recent merges from outside contributors (was 13), median under four hours; monthly merge volume added. Why: re-counted on 18 December. Evidence: [claims-check.md](docs/research/claims-check.md), https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged
2. **Week 1 now records results in [integration/](integration/README.md) and checks known behaviour first.** Why: upstream documents many round-trip losses in docstrings, which are not bugs. Evidence: [format-edge-cases.md](docs/research/format-edge-cases.md)
3. **Week 2 re-runs the reproducer on `develop` on filing day.** Why: 222 pull requests merged from 1 to 17 December 2026. Evidence: https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged+merged%3A2026-12-01..2026-12-17
4. **Week 3 no longer offers the #3051 CI job.** Why: #3068 added it on 26 November 2026; the issue is still open. Evidence: https://github.com/roboflow/supervision/pull/3068
5. **Week 3 no longer offers `as_yolo` for oriented boxes or #1021.** Why: `as_yolo` rotation was fixed in #2289 before #2318 opened; #1021 is assigned to another contributor since 20 September 2026. The remaining #2318 exporter gap, `as_coco` and `as_pascal_voc`, replaces them. Evidence: https://github.com/roboflow/supervision/pull/2289, https://github.com/roboflow/supervision/issues/1021, https://github.com/roboflow/supervision/issues/2318
6. **Week 3 adds #1996 (`TrainingSlicer`) as a review offer.** Why: it fits slicing large annotated images, but another contributor claimed it on 20 October 2026. Evidence: https://github.com/roboflow/supervision/issues/1996
7. **Week 4 drops the #1388 cookbook.** Why: claimed on 26 October 2026 and blocked on open pull request #1422. Evidence: https://github.com/roboflow/supervision/issues/1388
8. **Week 4 makes performance work conditional on a measured problem.** Why: COCO RLE encode and decode were vectorised in #3323 and #3327, and many performance pull requests from others merged in December. Evidence: https://github.com/roboflow/supervision/pull/3327
9. **Week 4 adds triage comments on #3051 and #316.** Why: both are fixed but open, and nobody has said so on either. Evidence: [open-issues.md](docs/research/open-issues.md)
10. **"After the first month" adds triage and links integration notes.** Why: confirming stale issues is uncrowded and useful to the maintainer.
11. **Risks updated.** One account merged all 60 most recent pull requests; the maintainer path is now stated by upstream; release and deprecation pace added. Evidence: https://github.com/roboflow/supervision/discussions/3246, [upstream-codebase.md](docs/research/upstream-codebase.md)
12. **Runner-up re-checked and a switching rule added.** Why: the quarterly reviews need a test, not a feeling. Evidence: https://github.com/python-pillow/Pillow/blob/main/.github/CONTRIBUTING.md
13. **Nothing changed in "Their rules for AI-assisted work".** Both source pages were re-read and the summary still matches. Evidence: https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md
