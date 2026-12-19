# Open issues shortlist

Upstream issues about datasets, formats, masks, the slicer and metrics, checked on 18 December 2026. Ranked by fit with this plan: real Lannotex data behind it, room for an outside contributor, and a size that fits 2 hours a week. Marks are explained in [README.md](README.md).

Nothing here has been started or claimed by this project. Before working on any item, comment on the issue and wait for a maintainer, as [UPSTREAM-WORKFLOW.md](../UPSTREAM-WORKFLOW.md) describes.

## Context

- 33 open issues. None carries "good first issue" or "help wanted". [V] https://github.com/roboflow/supervision/issues
- Most dataset fixes arrive as pull requests with no issue, often within a day. The best openings are bugs found in real exports, not the issue list. [I] from [format-edge-cases.md](format-edge-cases.md)

## Ranked shortlist

| Rank | Item | Opened | Assigned | Claim status on 18 December | Fit and next step |
|---:|---|---|---|---|---|
| 1 | Own findings from round-tripping Lannotex exports (no upstream issue yet) | n/a | n/a | n/a | Highest fit and least crowded, because nobody else has these exports. Follow [integration/](../../integration/README.md). [I] |
| 2 | [#2318](https://github.com/roboflow/supervision/issues/2318) slice: `as_coco` and `as_pascal_voc` drop oriented-box rotation | 14 June 2026 | No | Claimed in a comment on 16 July 2026; no pull request from that account found. | Exporter work in the right area. COCO and VOC have no standard rotated-box field, so the design needs maintainer agreement first. Ask on the issue whether the slice is still taken. [V] |
| 3 | [#1996](https://github.com/roboflow/supervision/issues/1996) `TrainingSlicer`: slice images and annotations for training | 24 October 2025 | No | Claimed in a comment on 20 October 2026, building on [#2518](https://github.com/roboflow/supervision/pull/2518), which closed on 17 September 2026 over an unsigned CLA. No new pull request seen. | Good fit for large annotated images. Medium size and a new public API, so only with maintainer agreement and if the claim lapses. Offer review on the claimant's pull request first. [V] |
| 4 | [#3051](https://github.com/roboflow/supervision/issues/3051) dependency floors in CI | 23 November 2026 | No | No comments. | Already done by [#3068](https://github.com/roboflow/supervision/pull/3068). Useful triage: a short comment linking #3068 and the CI job, so a maintainer can close it. Five minutes, not a pull request. [V] |
| 5 | [#316](https://github.com/roboflow/supervision/issues/316) lazy dataset loading | 24 August 2023 | Two accounts | Last update April 2024. | Appears done: 0.22.0 added lazy image loading ([#1326](https://github.com/roboflow/supervision/pull/1326)). Same triage comment as #3051. [V] |
| 6 | [#291](https://github.com/roboflow/supervision/issues/291) `DetectionDataset.classes` from list to dict | 16 August 2023 | No | Several offers in 2023 and 2024, no merged work. | Class id mapping is a recurring bug pattern, but this is a breaking API change. Ask whether it is still wanted before anything else. [V] |
| 7 | [#1778](https://github.com/roboflow/supervision/issues/1778) benchmarking on datasets with different classes | 20 January 2025 | No | Design questions in May 2026. | May be answered by `sv.Detections.remap_classes`, added in 0.32.0. Check, then comment with the evidence. [V] https://github.com/roboflow/supervision/blob/develop/docs/changelog/datasets_metrics.md |

## Taken or resolved in practice

| Item | State | Evidence |
|---|---|---|
| [#3324](https://github.com/roboflow/supervision/issues/3324) per-slice detections from `InferenceSlicer` | Open pull request [#3366](https://github.com/roboflow/supervision/pull/3366) by another contributor. | [V] |
| [#1388](https://github.com/roboflow/supervision/issues/1388) YOLO-dataset cookbook | Claimed on 26 October 2026; depends on open pull request [#1422](https://github.com/roboflow/supervision/pull/1422) from 2024. | [V] |
| [#1021](https://github.com/roboflow/supervision/issues/1021) numpy static typing | Assigned to another contributor since 20 September 2026. | [V] |
| [#781](https://github.com/roboflow/supervision/issues/781) slicer batch size | Done by [#1239](https://github.com/roboflow/supervision/pull/1239); another contributor already commented asking for closure on 12 October 2026. | [V] |
| [#480](https://github.com/roboflow/supervision/issues/480) instance segmentation mAP | A comment on 18 October 2026 says it is resolved since #2388. | [V] |

## Documentation gaps

- Round-trip losses are documented per method docstring (LabelMe polygon approximation, COCO crowd fallback, YOLO crowd skip) but not in one place. The dataset how-to has a "COCO polygon masks" section and no round-trip section. A short table there could help users; propose it on an issue first, because docs-only changes still go through review. [V] https://github.com/roboflow/supervision/blob/develop/docs/how_to/process_datasets.md
- The datasets API page warns that the API "is still fluid and may change". [V] https://github.com/roboflow/supervision/blob/develop/docs/datasets/core.md

## Open pull requests in the same area

Useful for reviews, which PLAN.md counts as contributions. [V] https://github.com/roboflow/supervision/pulls

- [#3366](https://github.com/roboflow/supervision/pull/3366) `InferenceSlicer.predict_slices`, opened 17 December 2026.
- [#3365](https://github.com/roboflow/supervision/pull/3365) docs: `compact_masks` for slicer segmentation, opened 17 December 2026.
- [#3362](https://github.com/roboflow/supervision/pull/3362) masks and oriented boxes in `match_detections`, opened 17 December 2026.
- [#3358](https://github.com/roboflow/supervision/pull/3358) lower peak memory decoding SAM RLE masks, opened 17 December 2026.
- [#1422](https://github.com/roboflow/supervision/pull/1422) train, val and test paths in `data.yaml`, opened 1 August 2024.
- [#263](https://github.com/roboflow/supervision/pull/263) decouple mask and box for VOC, opened 2 August 2023.

Re-check this list each quarter in [reviews/](../../reviews/README.md).
