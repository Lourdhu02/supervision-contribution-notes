# Research summary

Checked on 18 December 2026. The detail, sources and method are in [docs/research/](docs/research/README.md). A first pass was made on 16 December 2026; every claim from it was re-checked in [claims-check.md](docs/research/claims-check.md).

Marks: `[V]` page opened and read, `[S]` search summary only, `[W]` weak source, `[I]` inference.

## Supervision is still the right target

- 52,095 stars, MIT, run by Roboflow. Version 0.34.0 shipped on 16 December 2026. [V] https://api.github.com/repos/roboflow/supervision
- Outside contributors are merged fast: 14 of the 25 most recent merges, median 3.7 hours from opening to merge. [V] https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged
- Dataset loaders and exporters, mask encoding and the slicer are active areas. [V] [upstream-codebase.md](docs/research/upstream-codebase.md)
- The alternatives were re-checked. None changed enough to switch. Pillow stays the runner-up. [V] [claims-check.md](docs/research/claims-check.md)

## What changed since 16 December

- **#3051 is done.** A CI job testing minimum dependency versions was merged in #3068 on 26 November 2026. The issue is still open. [V] https://github.com/roboflow/supervision/pull/3068
- **#2318's `as_yolo` part was done before the issue opened** (#2289). The remaining exporter gap is `as_coco` and `as_pascal_voc`, claimed in a comment in July. [V] https://github.com/roboflow/supervision/issues/2318
- **#1021 is assigned and #1388 is claimed.** Neither is free. [V] [open-issues.md](docs/research/open-issues.md)
- **Volume is much higher.** 243 merges in November and 222 in the first 17 days of December, against 39 in August. One maintainer merged all 60 most recent. [V] [upstream-codebase.md](docs/research/upstream-codebase.md)
- **The maintainer path is stated.** Triage and maintainer roles are for long-term contributors and need Roboflow's agreement. [V] https://github.com/roboflow/supervision/discussions/3246

## What this means

- Small fixes in the dataset area are found and merged within a day by many contributors. Real Lannotex exports are the advantage: they are data nobody else has. [I]
- The recurring bug patterns are class id mapping, file pairing, empty inputs, coordinate conventions and geometry lost on export. [I] [format-edge-cases.md](docs/research/format-edge-cases.md)
- Reviews and reproductions do not appear in upstream release notes, so this repository is their only public record. [I] [community.md](docs/research/community.md)

## Could not verify

- Whether any outside contributor has been given triage or maintainer rights, or was hired.
- The Roboflow Discord's rules.
- Whether recent FiftyOne merges by non-member accounts come from outside contributors.
- What Lannotex writes for crowd flags, category ids, `difficult` and LabelMe shape types. This is the first task in [PLAN.md](PLAN.md).
