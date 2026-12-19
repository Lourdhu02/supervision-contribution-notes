# Roadmap

The plan for one year of contributions to supervision, at about 2 hours a week (104 hours in total). [PLAN.md](PLAN.md) holds the reasoning and the detailed first-month checklist. This file turns it into a routine and a set of checkpoints.

PLAN.md sets out the first month and the areas to work on afterwards. It does not set quarterly targets, so the quarterly sections below are reviews, not promises.

## Weekly routine (2 hours)

1. **15 minutes: check upstream.** Read notifications and the state of anything open. Update [CONTRIBUTION-LOG.md](CONTRIBUTION-LOG.md).
2. **90 minutes: one piece of work.** A reproduction, a fix with its failing test, a review, or reading code in the next focus area.
3. **15 minutes: write it down.** Fill in this week's file in [weekly/](weekly/README.md) and update the item's file in [contributions/](contributions/README.md).

Keep at most one upstream pull request open at a time.

## First month (weeks 1 to 4, about 10 hours)

Follow the checklist in [PLAN.md](PLAN.md). In short:

- **Week 1:** no pull request. Read upstream's contributor guides, set up with uv, run the tests, round-trip real Lannotex exports through `DetectionDataset.from_*` and `as_*`, and record every real mismatch in [integration/](integration/README.md).
- **Week 2:** re-run the reproducer on `develop`, file one issue with it, open the first pull request with a failing test first, sign the CLA, answer review points.
- **Week 3:** move to a less crowded area: ask whether the `as_coco` and `as_pascal_voc` oriented-box part of #2318 is free, or work on a second Lannotex finding. The ranked list is in [open-issues.md](docs/research/open-issues.md).
- **Week 4:** two short reviews on other people's dataset or slicer pull requests, and triage comments on #3051 and #316, which are fixed but still open. Performance work only if week 1 measured a real slowdown.

The 18 December 2026 research changed weeks 3 and 4: #3051 was already done, #1021 is assigned and #1388 is claimed. See the last section of [PLAN.md](PLAN.md).

## Focus areas after the first month

Small fixes are crowded, so the aim is depth:

- Cross-format round-trip correctness for the YOLO, COCO, Pascal VOC and LabelMe loaders and exporters, one format at a time, recorded in [integration/](integration/README.md). The recurring bug patterns upstream are class id mapping, file pairing, empty inputs, coordinate conventions and geometry lost on export ([format-edge-cases.md](docs/research/format-edge-cases.md)).
- Masks and the slicer on real large images.
- Benchmarks with numbers, where a real slowdown is measured.
- CI and packaging work, after a maintainer agrees on the issue.
- Reviews of other people's dataset pull requests.
- Triage of old issues that are already fixed, with evidence.
- Gaps in the VLM output parsers found while building the sibling project vlm-object-detection-benchmark.

## Quarterly reviews

At the end of weeks 13, 26, 39 and 52, write a short review in [reviews/](reviews/README.md) from its template, and link it from that week's weekly file:

- What was opened, merged, closed and reviewed, taken from the log.
- How long reviews took, from the dates in the log.
- Whether the single-reviewer risk in PLAN.md has become a bottleneck, using the switching rule in PLAN.md. If it has, consider switching to the runner-up, Pillow.
- Whether the shortlist in [open-issues.md](docs/research/open-issues.md) and the open rows in [reproductions/INDEX.md](reproductions/INDEX.md) are still current.
- Which focus area comes next.

Record any change of direction in [CHANGELOG.md](CHANGELOG.md) and update this file.
