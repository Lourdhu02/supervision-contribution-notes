# Claims check

Every factual claim in [PLAN.md](../../PLAN.md) and the 16 December 2026 version of [RESEARCH.md](../../RESEARCH.md), checked again on 18 December 2026. Marks are explained in [README.md](README.md).

Result values: **confirmed**, **refreshed** (still true, new number), **corrected** (no longer true or never quite true), **not verified**.

## Supervision: size and activity

| Claim | Result | Evidence |
|---|---|---|
| 52.1k stars, MIT, controlled by Roboflow | Confirmed. 52,095 stars, 5,021 forks, owner `roboflow`, default branch `develop`. | [V] https://api.github.com/repos/roboflow/supervision |
| 33 open issues, 21 open pull requests | Refreshed. 33 open issues, 29 open pull requests. | [V] https://github.com/roboflow/supervision/issues, https://github.com/roboflow/supervision/pulls |
| 2,109 merged against 280 closed-unmerged pull requests | Refreshed. 2,114 merged, 280 closed without merging. | [V] https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged |
| 13 of the 25 most recently merged pull requests came from outside contributors, within about two days | Refreshed. 14 of the 25 merged between 15 and 17 December. Their median time from opening to merge was 3.7 hours; the longest took 24.1 hours. | [V] https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged |
| #3331 (LabelMe fix, outside contributor) opened 15 December, merged 16 December | Confirmed. Merged 13.8 hours after opening. | [V] https://github.com/roboflow/supervision/pull/3331 |
| Version 0.34.0 released 16 December 2026 | Confirmed. | [V] https://github.com/roboflow/supervision/releases |
| Zero open "good first issue" or "help wanted" issues | Confirmed. | [V] https://github.com/roboflow/supervision/issues?q=is%3Aopen+label%3A%22good+first+issue%22 |
| 98 merged pull requests have "dataset" in the title | Confirmed. 98. | [V] https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged+dataset+in%3Atitle |
| One maintainer reviews and merges nearly everything | Confirmed. All 60 most recently merged pull requests were merged by one account (`Borda`). That account wrote 26 of the 60 and left a review on 41; an automated review bot left a review on 55. | [V] https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged |
| Pull-request numbers went from about 2,300 to 3,350 in six months | Confirmed. Issue #2318 was opened on 14 June 2026; #3357 merged on 17 December 2026. | [V] https://github.com/roboflow/supervision/issues/2318, https://github.com/roboflow/supervision/pull/3357 |
| Recent merged work is YOLO, COCO, Pascal VOC and LabelMe loaders and exporters, mask encoding and the slicer | Confirmed. For example #3350 (LabelMe export paths), #3327 and #3323 (COCO RLE encode and decode), #3341 (slicer), #3313 (Pascal VOC class ids). | [V] https://github.com/roboflow/supervision/pull/3350, https://github.com/roboflow/supervision/pull/3327 |
| Lannotex can integrate with it | Not verified here. Lannotex is outside this research. | [I] |

New numbers that change the picture:

- Merged pull requests per month: 39 in August, 106 in September, 151 in October, 243 in November and 222 from 1 to 17 December 2026. [V] https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged+merged%3A2026-11-01..2026-11-30
- 285 accounts are listed as contributors. [V] https://api.github.com/repos/roboflow/supervision/contributors
- A third-party report posted in upstream Discussions gives 812 merged pull requests from 1 January to 3 December 2026 and a median time to merge of 25.7 hours. [W] https://github.com/roboflow/supervision/discussions/3166

## Supervision: candidate issues named in the plan

| Claim | Result | Evidence |
|---|---|---|
| #3051: CI never tests the dependency floors; no maintainer reply, no linked pull request | Corrected. The issue is still open with no comments, but the work is done. #3068, merged 26 November 2026 by a maintainer, added a CI job that pins every dependency to its declared minimum; #3163 refined it on 5 December. The job is named "Testing w/ minimum dependencies" in `ci-tests.yml`. | [V] https://github.com/roboflow/supervision/issues/3051, https://github.com/roboflow/supervision/pull/3068, https://github.com/roboflow/supervision/blob/develop/.github/workflows/ci-tests.yml |
| #2318: unclaimed parts include `as_yolo`, `with_nms` and `with_nmm` for oriented boxes | Corrected. `as_yolo` rotation was fixed by #2289 on 8 June 2026, before #2318 was opened, and the issue cites it as an example. A comment on the issue says `with_nms` became OBB-aware in 0.29.0. #2374 (area and IoU dispatch) merged 21 July 2026. Still listed as gaps in the issue: `as_coco` and `as_pascal_voc` drop rotation, `with_nmm` merges to the envelope, `DetectionsSmoother` ignores oriented corners. The `as_coco` and `as_pascal_voc` slice was claimed in a comment on 16 July 2026; no pull request from that account was found. | [V] https://github.com/roboflow/supervision/issues/2318, https://github.com/roboflow/supervision/pull/2289, https://github.com/roboflow/supervision/pull/2374 |
| #1021: numpy static typing, open since 2024 | Confirmed open, but assigned to another contributor since 20 September 2026. | [V] https://github.com/roboflow/supervision/issues/1021 |
| #1388: YOLO-dataset cookbook, open since 2024 | Confirmed open, but claimed in a comment on 26 October 2026, and it depends on open pull request #1422 from August 2024. | [V] https://github.com/roboflow/supervision/issues/1388, https://github.com/roboflow/supervision/pull/1422 |

## Supervision: contributor rules

| Claim | Result | Evidence |
|---|---|---|
| The seven-point summary of upstream rules in PLAN.md (issue first, failing test first, run pre-commit and pytest, write the description yourself, keep "Allow edits by maintainers" on, sign the CLA, plus the assistant rule) | Confirmed against both pages. | [V] https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md, https://github.com/roboflow/supervision/blob/develop/docs/contributing/ai_assisted.md |
| A signed CLA is required | Confirmed. The `cla-assistant` bot asks on the first pull request; unsigned pull requests are not merged. | [V] https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md |
| Do not use a fork owned by an organisation | Confirmed. | [V] https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md |
| Wait for a maintainer before touching `.github` | Supported. `CODEOWNERS` assigns `.github/**` to one maintainer. | [V] https://github.com/roboflow/supervision/blob/develop/.github/CODEOWNERS |
| No case of an outside contributor becoming a maintainer | Refreshed. On 11 December 2026 a maintainer replied to a request for triage or maintainer rights: the role is for people who have contributed for a long time, and Roboflow must agree to it. Triage work, reviews and fixes are open to anyone. | [V] https://github.com/roboflow/supervision/discussions/3246 |
| A Roboflow hiring page says contributing to their open source helps you stand out | Partly confirmed. A Roboflow job listing on Y Combinator asks candidates to "contribute to one of our open source projects" and names `inference`, not supervision. Roboflow's own careers page was not opened. | [V] https://www.ycombinator.com/companies/roboflow/jobs/DdWhi8F-machine-learning-engineer-inference-maintainer-developer-experience |

## Alternatives compared in the 16 December pass

Stars as returned by the GitHub API on 18 December 2026.

| Project | Claim | Result | Evidence |
|---|---|---|---|
| Pillow | 14.1k, MIT-CMU, no CLA, 10 of 25 recent merges from outsiders | Refreshed. 14,092 stars. Licence `MIT-CMU` in `pyproject.toml` (the old `[M]` is now verified). No CLA mentioned in its contributing guide. 13 of the 25 most recent merges, 7 to 18 December, came from outside contributors. | [V] https://github.com/python-pillow/Pillow/blob/main/pyproject.toml, https://github.com/python-pillow/Pillow/blob/main/.github/CONTRIBUTING.md |
| Voxel51 FiftyOne | 11.4k, 37 good first issues, newest outside merge seen 23 September | Stars and 37 good first issues confirmed. Not verified: recent merges by non-member accounts exist (for example #8812 on 2 December), but they may be staff. | [V] https://github.com/voxel51/fiftyone/issues?q=is%3Aopen+label%3A%22good+first+issue%22 |
| Ultralytics | 64.3k, AGPL-3.0, CLA | Stars and licence confirmed. Merge mix not re-checked. | [V] https://api.github.com/repos/ultralytics/ultralytics |
| CVAT, Label Studio, torchvision, Hugging Face datasets, LeRobot | 17.3k, 28.9k, 18.1k, 22.3k, 29.5k | Stars confirmed. Other figures not re-checked. | [V] https://api.github.com/repos/cvat-ai/cvat |
| Albumentations | Archived on 7 December 2026 | Confirmed archived; last push 7 December 2026. The archive date itself is not shown by the API. | [V] https://api.github.com/repos/albumentations-team/albumentations |
| Hugging Face transformers | Forbids asking an agent to search for bugs; such accounts are blocked | Corrected wording. The guide lists that among things not to do. The blocking sentence is about spam and "contribution farming". | [V] https://github.com/huggingface/transformers/blob/main/CONTRIBUTING.md |
| Kornia | Good first issues must not be solved with AI tools | Confirmed, as one line of its contributing guide. | [V] https://github.com/kornia/kornia/blob/main/CONTRIBUTING.md |
| MCP Python SDK | Outside pull requests reviewed only on an assigned issue | Confirmed, with one addition: issues labelled `help wanted` are open to anyone. | [V] https://github.com/modelcontextprotocol/python-sdk/blob/main/CONTRIBUTING.md |
| pydantic-ai | Pull requests on issues not agreed in advance are not reviewed | Confirmed. | [V] https://github.com/pydantic/pydantic-ai/blob/main/docs/contributing.md |
| Datumaro | 705 stars | Confirmed. The repository now lives at `open-edge-platform/datumaro`. | [V] https://api.github.com/repos/open-edge-platform/datumaro |
| napari | 2.8k | Stars confirmed. Merge mix not re-checked. | [V] https://api.github.com/repos/napari/napari |
| labelme | 16.4k, GPL-3.0 | Confirmed. CLA and paid build not re-checked. | [V] https://api.github.com/repos/wkentaro/labelme |
| AI contribution policy list | Exists | Confirmed; last updated 22 November 2026. | [V] https://github.com/melissawm/open-source-ai-contribution-policies |

## Paid and reward programmes

| Claim | Result | Evidence |
|---|---|---|
| Roboflow Community Awards: forum-based, credits and swag | Refreshed. Monthly forum awards still run; the newest topic is the November 2026 awards. Prize tiers of 50, 25 and 10 credits were seen only in search summaries. | [V] https://discuss.roboflow.com/c/community-awards/18, [S] https://discuss.roboflow.com/t/introducing-roboflow-community-awards-and-may-winners/10207 |
| Google Summer of Code 2027, Algora, Hugging Face Fellows | Not re-checked. | |

## Still not verified

- Whether any outside contributor to supervision has been given triage or maintainer rights. The 11 December reply says it is possible only later.
- Whether any outside contributor was hired by Roboflow.
- Rules of the Roboflow Discord.
- Maintainer complaints about low-quality pull requests in supervision: none seen in the issues and discussions read.
