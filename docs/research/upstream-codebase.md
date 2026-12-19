# Upstream codebase

The parts of [roboflow/supervision](https://github.com/roboflow/supervision) this plan touches, read on the `develop` branch on 18 December 2026 (package version 0.34.0). Paths move between releases; check them again before each pull request. Marks are explained in [README.md](README.md).

## Branches and versions

- Default and development branch: `develop`. Pull requests target `develop`. [V] https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md
- CI also runs on `main` and `release/*`. [V] https://github.com/roboflow/supervision/blob/develop/.github/workflows/ci-tests.yml
- Python `>=3.10`. Classifiers list 3.10 to 3.15. [V] https://github.com/roboflow/supervision/blob/develop/pyproject.toml
- Core runtime dependencies include numpy, Pillow, scipy, matplotlib, PyAV, defusedxml and pydeprecate. OpenCV is optional; a fallback backend is tested without it. `pycocotools` is in the optional `coco` extra. [V] https://github.com/roboflow/supervision/blob/develop/pyproject.toml

## Module map

| Area | Source | Tests |
|---|---|---|
| Dataset classes (`DetectionDataset`, `KeyPointsDataset`, `ClassificationDataset`) | `src/supervision/dataset/core.py` | `tests/dataset/test_core.py`, `tests/dataset/test_dataset_shared_rules.py`, `tests/dataset/test_key_points_dataset.py` |
| COCO load and export | `src/supervision/dataset/formats/coco.py` | `tests/dataset/formats/test_coco.py`, `test_coco_export.py`, `test_coco_reference.py` |
| YOLO load and export (boxes, segments, OBB) | `src/supervision/dataset/formats/yolo.py` | `tests/dataset/formats/test_yolo.py`, `test_yolo_compact.py` |
| YOLO pose | `src/supervision/dataset/formats/yolo_pose.py` | `tests/dataset/formats/test_yolo_pose.py` |
| Pascal VOC load and export | `src/supervision/dataset/formats/pascal_voc.py` | `tests/dataset/formats/test_pascal_voc.py` |
| LabelMe load and export | `src/supervision/dataset/formats/labelme.py` | `tests/dataset/formats/test_labelme.py` |
| CreateML | `src/supervision/dataset/formats/createml.py` | `tests/dataset/formats/test_createml.py` |
| Shared dataset helpers | `src/supervision/dataset/utils.py`, `tests/dataset/formats/helpers.py` | `tests/dataset/test_utils.py` |
| Mask, polygon and RLE conversion (`rle_to_mask`, `mask_to_rle`, `polygon_to_mask`, `mask_to_polygons`) | `src/supervision/detection/shapes/converters.py` | `tests/detection/shapes/test_converters.py`, `test_converters_numerics.py` |
| Mask helpers | `src/supervision/detection/shapes/masks.py` | `tests/detection/shapes/test_masks.py` |
| `CompactMask` (RLE-backed masks) | `src/supervision/detection/shapes/compact_mask.py` | `tests/detection/shapes/test_compact_mask*.py`, `tests/detection/test_compact_mask_coco.py` |
| `InferenceSlicer` | `src/supervision/detection/inference/inference_slicer.py` | `tests/detection/inference/test_inference_slicer.py`, `test_inference_slicer_compact.py`, `test_inference_slicer_geotiff.py` |
| Metrics (mAP, mAR, precision, recall, F1, confusion matrix) | `src/supervision/metrics/` | `tests/metrics/` |

[V] https://github.com/roboflow/supervision/tree/develop/src/supervision, https://github.com/roboflow/supervision/tree/develop/tests

Deprecated import paths, removed in 0.36.0: `supervision.detection.tools.inference_slicer`, `supervision.detection.utils.masks` and `supervision.detection.compact_mask` now re-export from the paths above and warn. Notes here should use `sv.InferenceSlicer` and the new paths. [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/detection/tools/inference_slicer.py

## Test conventions upstream expects

From the contributing guide [V] https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md:

- Arrange-Act-Assert, one action per test, a one-line docstring on every test.
- Related tests grouped in a class named after the unit under test.
- Structurally identical tests become one `pytest.mark.parametrize` test, with `pytest.param(..., id=...)` for unclear cases. Extend an existing parametrisation before adding a test.
- Parity tests compute expected values from the live reference package (for COCO, `pycocotools`), not hard-coded numbers.
- Examples in docstrings are doctests inside `pycon` fences, checked by a pre-commit hook.

## Checks a pull request must pass

| Check | Where it runs | What it does |
|---|---|---|
| pre-commit | pre-commit.ci on the pull request (autofix enabled), and locally | Whitespace and file hygiene, YAML/JSON/TOML checks, 500 KB file limit, private-key detection, prettier for YAML and TOML, `pyproject-fmt`, `validate-pyproject`, ruff lint and format, docformatter, mdformat, mypy, codespell, and a local doctest-fence check. |
| Pytest matrix | `ci-tests.yml` | Ubuntu on Python 3.10 to 3.13; Windows and macOS on 3.10 and 3.13; extra runs with `opencv-python` and `opencv-python-headless`. Installs with `uv sync --frozen --group dev --extra metrics --extra coco`. |
| Documentation examples | `ci-tests.yml` | Runs the `python` blocks of `README.md` and `docs/` with `phmdoctest`. |
| Minimum dependencies | `ci-tests.yml` | Pins every dependency to its declared floor and runs the suite on Python 3.10. |
| With PyTorch | `ci-tests.yml` | Runs the suite with CPU PyTorch on Ubuntu and macOS. |
| Clean wheel | `ci-tests.yml` | Builds the wheel and checks it installs and imports without OpenCV. |
| Docs build | `ci-build-docs.yml` | `mkdocs build --verbose`. |
| Package build | `build-package.yml`, called from `ci-tests.yml` | Builds the package; its link check runs only for branches inside the upstream repository, not forks. `ci-check-links.yml` exists but was not read. |
| CLA | `cla-assistant` bot | Blocks merge until signed. |

[V] https://github.com/roboflow/supervision/blob/develop/.pre-commit-config.yaml, https://github.com/roboflow/supervision/blob/develop/.github/workflows/ci-tests.yml, https://github.com/roboflow/supervision/blob/develop/.github/workflows/ci-build-docs.yml

## Pull request template

Sections: Description (with a minimal repro for bug fixes), Motivation and Context, Changes Made, Testing (commands run and output; for a bug fix, the new test failing on `develop` and passing with the change), and Additional Notes. Three checkboxes: tests added and suite passing, docs updated for public API, changelog entry under `## Unreleased` in `docs/changelog.md`. [V] https://github.com/roboflow/supervision/blob/develop/.github/PULL_REQUEST_TEMPLATE.md

## Changelog and deprecation rules

- Every functional change or bug fix adds a bullet under `## Unreleased` in `docs/changelog.md`, starting with a bold topic label such as `**Datasets and metrics**` or `**Masks and key points**`. Lint-only, type-only, formatting-only and docs-only changes skip it. [V] https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md
- Breaking changes need a deprecation cycle: warn, name the change version, keep the old API for at least three minor releases. The exception is proof, from a reproducer on the last release, that the old behaviour was wrong. [V] same source.
- The default COCO polygon rasteriser is deprecated since 0.32.0: `from_coco` warns unless `mask_rasterizer` is passed. [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/core.py

## Release cadence

| Series | First release | Releases in series |
|---|---|---|
| 0.30 | 4 August 2026 | 10 (0.30.0 to 0.30.9, last on 8 October) |
| 0.31 | 16 October 2026 | 8 (to 0.31.7 on 11 November) |
| 0.32 | 18 November 2026 | 4 (to 0.32.3 on 26 November) |
| 0.33 | 5 December 2026 | 5 (to 0.33.4 on 14 December) |
| 0.34 | 16 December 2026 | 1 so far |

[V] https://github.com/roboflow/supervision/blob/develop/docs/changelog.md, https://github.com/roboflow/supervision/releases

- A new minor release has shipped about every two to six weeks since August, with patch releases often several days apart. [I] from the table.
- With three-minor-release deprecation windows, a deprecated API can disappear within about two to three months. [I]
- A fix merged on `develop` usually reaches a release within days, so the log can record the shipping release soon after merge. [I]

## Volume

Merged pull requests per month in 2026: 39 in August, 106 in September, 151 in October, 243 in November, 222 from 1 to 17 December. [V] https://github.com/roboflow/supervision/pulls?q=is%3Apr+is%3Amerged+merged%3A2026-12-01..2026-12-17

At this rate, a bug found in week 1 may be fixed by someone else before it is filed. Re-run every reproduction on `develop` on the day of filing. [I]
