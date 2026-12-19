# Supervision Contribution Notes

A public record of my contributions to [Roboflow supervision](https://github.com/roboflow/supervision): the issues I file, the pull requests I open, the reviews I leave, and the reproductions behind them. I spend about 2 hours a week on this.

This repository holds notes only. It ships no software and is not a fork of supervision. Code, bug reports and feature requests for supervision go to the [upstream repository](https://github.com/roboflow/supervision/issues) and follow its rules.

## Independence

This is a personal project under the GitHub account [Lourdhu02](https://github.com/Lourdhu02). It is not affiliated with or endorsed by Roboflow, and it is independent of any employer. Upstream decisions belong to supervision's maintainers. Nothing here speaks for them.

## Status

Planning. No upstream issue, pull request or review has been recorded yet. The upstream research was refreshed on 18 December 2026 and the first-month plan changed as a result; see the last section of [PLAN.md](PLAN.md). The first entries will come from the week 1 tasks: exporting Lannotex projects in YOLO, COCO, Pascal VOC and LabelMe, loading them through supervision, and recording every real mismatch in [integration/](integration/README.md).

## How the notes are organised

| Path | What it holds |
|---|---|
| [CONTRIBUTION-LOG.md](CONTRIBUTION-LOG.md) | One row per upstream issue, pull request or review, with its current status. |
| [contributions/](contributions/README.md) | One file per upstream item: context, reproduction, change, review feedback, outcome. |
| [reproductions/](reproductions/README.md) | Minimal, public reproductions of bugs found while loading Lannotex exports through supervision, listed in [INDEX.md](reproductions/INDEX.md), with rules for [shared fixtures](reproductions/fixtures/README.md). |
| [integration/](integration/README.md) | One file per export format: what survives a round trip through supervision. |
| [weekly/](weekly/README.md) | The weekly 2-hour log: planned, done, blocked, next. |
| [reviews/](reviews/README.md) | Quarterly reviews with numbers from the log. |
| [ROADMAP.md](ROADMAP.md) | The year's plan: weekly routine, focus areas, quarterly reviews. |
| [PLAN.md](PLAN.md) | Why supervision, the first month, what to avoid, risks, and changes after research. |
| [RESEARCH.md](RESEARCH.md) | Short, dated summary of the evidence behind the plan. Detail in [docs/research/](docs/research/README.md). |
| [docs/](docs/README.md) | Upstream workflow, research, how to work on this repository, maintenance. |

## Contributing and support

Corrections and better reproductions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md), [SUPPORT.md](SUPPORT.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).

## Licence

The original content of this repository is licensed under [MIT](LICENSE). Upstream supervision has its own licence and contribution rules, including a contributor agreement for code submitted there.
