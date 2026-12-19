# Format edge cases

How each Lannotex export format loads into supervision, and which edge cases upstream has already met. Read on `develop` on 18 December 2026 (package version 0.34.0, plus unreleased changes). Marks are explained in [README.md](README.md).

Lannotex output was not inspected for this pass. Each "Check" line is a test to run on real exports, recorded in [integration/](../../integration/README.md). It is not a known bug.

Most fixes below arrived as pull requests without a separate issue, so the links are to pull requests. A merged fix is in the release that followed it; check the changelog before claiming a bug.

## API map

| Lannotex export | Load | Export | Notes |
|---|---|---|---|
| COCO JSON | `sv.DetectionDataset.from_coco(images_directory_path, annotations_path, force_masks=False, show_progress=False, *, use_iscrowd=True, mask_rasterizer=None)` | `as_coco(images_directory_path=None, annotations_path=None, ..., starting_image_id=1, starting_annotation_id=1)` | `mask_rasterizer="pycocotools"` needs the `supervision[coco]` extra. |
| YOLO (boxes, segments, OBB) | `sv.DetectionDataset.from_yolo(images_directory_path, annotations_directory_path, data_yaml_path, force_masks=False, is_obb=False, show_progress=False, *, compact_masks=False)` | `as_yolo(..., is_obb=False, ignore_crowd=True, merge_segments=True)` | Pose datasets use `sv.KeyPointsDataset.from_yolo`. |
| Pascal VOC XML | `sv.DetectionDataset.from_pascal_voc(images_directory_path, annotations_directory_path, force_masks=False, show_progress=False)` | `as_pascal_voc(...)` | |
| LabelMe JSON | `sv.DetectionDataset.from_labelme(images_directory_path, annotations_directory_path, force_masks=False)` | `as_labelme(images_directory_path=None, annotations_directory_path=None)` | Added in June 2026 by #2299. |

[V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/core.py, https://github.com/roboflow/supervision/pull/2299

## COCO

| Edge case | What supervision does on develop | Evidence |
|---|---|---|
| Crowd annotations | With `use_iscrowd=True` (default), `iscrowd` and `area` go into `Detections.data`. `as_yolo` skips crowd objects by default. Metrics treat crowd and ignore targets as ignore regions. | [V] https://github.com/roboflow/supervision/pull/2786, https://github.com/roboflow/supervision/pull/3071, https://github.com/roboflow/supervision/pull/2750 |
| Polygon vs RLE on load | A list is read as polygon parts, merged into one mask per object. A dict with `counts` is decoded as RLE. A dict without `counts`, or an empty segmentation, gives an empty mask so the detection count stays aligned. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/coco.py |
| Polygon rasterisation | Two rasterisers. The default rounds vertices and fills inclusively; `pycocotools` follows COCO. The docstring's example: a square from (1, 1) to (5, 5) is 25 pixels one way and 16 the other. Omitting `mask_rasterizer` warns since 0.32.0. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/core.py, https://github.com/roboflow/supervision/pull/2714 |
| Polygon vs RLE on export | Masks with holes or several parts are written as RLE; one solid region as a polygon. A one-pixel line has no outline and is written as RLE. If `iscrowd` is absent, that RLE fallback sets `iscrowd=1`, so a later `as_yolo` drops the object by default. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/core.py, https://github.com/roboflow/supervision/pull/3240, https://github.com/roboflow/supervision/pull/2879 |
| Missing or empty `area` | Missing areas are derived from decoded masks; empty-mask placeholders keep the box area. | [V] https://github.com/roboflow/supervision/pull/2763, https://github.com/roboflow/supervision/pull/2942 |
| Category ids | Classes are ordered by ascending category id. Export writes `category_id = class_index + 1`. Duplicate image or category ids raise `ValueError`. Categories that share a name load. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/coco.py, https://github.com/roboflow/supervision/pull/3265, https://github.com/roboflow/supervision/pull/3123 |
| Image paths and sizes | Exports are validated before images are copied. EXIF-rotated images are sized as `cv2.imread` loads them. | [V] https://github.com/roboflow/supervision/pull/3197, https://github.com/roboflow/supervision/blob/develop/docs/changelog/datasets_metrics.md |

Check against Lannotex:

- Does Lannotex write `iscrowd`? If not, any one-pixel-wide mask exported back to COCO becomes a crowd object and disappears from YOLO export. [I]
- Do Lannotex category ids start at 0 or 1, and are there gaps? Round-trip the ids and compare. [I]
- Load polygons with both rasterisers and compare pixel counts to what Lannotex draws. [I]

## YOLO

| Edge case | What supervision does on develop | Evidence |
|---|---|---|
| `names` as a dict with gaps or a start above 0 | Each label id maps to the declared name, so `{1: cat, 2: dog}` loads id 1 as class 0. | [V] https://github.com/roboflow/supervision/pull/2985 |
| Image order | Images load in sorted path order. | [V] https://github.com/roboflow/supervision/pull/3081 |
| Images without labels | An image with no label file gets empty detections. Two images sharing one label file (`frame.jpg`, `frame.png`) load with a warning. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/yolo.py, https://github.com/roboflow/supervision/pull/3124 |
| Segment rows | Polygon rows load as masks. Rows with a trailing confidence or tracker id load. Decimal class ids load. Multi-segment masks are merged on export (`merge_segments=True`). | [V] https://github.com/roboflow/supervision/pull/2619, https://github.com/roboflow/supervision/pull/2626, https://github.com/roboflow/supervision/pull/2580, https://github.com/roboflow/supervision/pull/2786 |
| Oriented boxes | `is_obb=True` reads four corner pairs. Export keeps the rotation. | [V] https://github.com/roboflow/supervision/pull/2289 |
| Box bounds and bad lines | Box extents stay non-negative; a malformed line is named in the error. | [V] https://github.com/roboflow/supervision/pull/2663, https://github.com/roboflow/supervision/pull/2665 |
| Empty masks on export | A detection with an empty mask is written as its box. | [V] https://github.com/roboflow/supervision/pull/2631 |
| Class ids after merging datasets | Kept on full and partial export. | [V] https://github.com/roboflow/supervision/pull/3312, https://github.com/roboflow/supervision/pull/3322 |

Check against Lannotex:

- Does Lannotex write `names` as a list or a dict? Is the order stable between exports of the same project? [I]
- Does it write an empty `.txt` for an image with no objects, or no file? Both should load as empty. [I]

## Pascal VOC

| Edge case | What supervision does on develop | Evidence |
|---|---|---|
| Pairing images with XML | By stem, ignoring case and Unicode normalisation. Ambiguous matches raise `ValueError`. An image with no XML keeps empty detections. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/core.py, https://github.com/roboflow/supervision/pull/3256 |
| Coordinates | Decimal coordinates load. Export rounds corners and uses the devkit's 1-based extents. Polygon vertices shift to 1-based. | [V] https://github.com/roboflow/supervision/pull/2568, https://github.com/roboflow/supervision/pull/2748, https://github.com/roboflow/supervision/pull/2780 |
| Class ids | Assigned in sorted name order. Export checks class ids first. | [V] https://github.com/roboflow/supervision/pull/3069, https://github.com/roboflow/supervision/pull/3313 |
| Masks | `<polygon>` children are optional. A multi-part mask stays one object on export. | [V] https://github.com/roboflow/supervision/pull/3096 |
| Image types | bmp, tif and webp images are found. | [V] https://github.com/roboflow/supervision/pull/2569 |
| `difficult`, `truncated`, `occluded` | The loader source on develop does not read these fields. No upstream issue or pull request about `difficult` was found. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/pascal_voc.py, https://github.com/roboflow/supervision/issues?q=difficult+pascal |

Check against Lannotex:

- If Lannotex writes `difficult`, a round trip through supervision drops it. This matters only if users evaluate with VOC rules. Raise it upstream only with a real export that shows the loss. [I]

## LabelMe

| Edge case | What supervision does on develop | Evidence |
|---|---|---|
| Shape types | `rectangle` loads as a box, `polygon` as a mask with its box. `circle`, `line`, `point` and `linestrip` are skipped with a warning. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/labelme.py |
| Grouping | Shapes with the same label and a non-null `group_id` become one detection. | [V] https://github.com/roboflow/supervision/pull/2640 |
| Image size fields | Boxes load when `imageWidth` and `imageHeight` are null. Masks need both. | [V] https://github.com/roboflow/supervision/pull/3331 |
| `imagePath` | An empty value or `..` raises. Paths saved on Windows are found. Since #3350 (unreleased on 18 December 2026), export writes `imagePath` relative to the JSON file; 0.34.0 writes only the file name. | [V] https://github.com/roboflow/supervision/pull/2581, https://github.com/roboflow/supervision/pull/3350 |
| Class ids | Class names are inferred from the labels present in the files. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/core.py |
| Mask round trip | Masks are written as approximate polygons, so they are not bit-exact; boxes of masked objects can shift by about one pixel. | [V] https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/core.py |
| Images without objects | Exported since #3193. | [V] https://github.com/roboflow/supervision/pull/3193 |

Check against Lannotex:

- Does Lannotex write `circle`, `point` or `line` shapes? They are skipped, which may surprise users. [I]
- Are class ids stable when two LabelMe folders with different label sets are loaded and merged? Class names come from the labels present. [I]
- Does Lannotex embed `imageData`? Its handling was not checked. [I]

## Slicer

`sv.InferenceSlicer` is not a format, but it is how large Lannotex images would be run through a model.

| Edge case | State | Evidence |
|---|---|---|
| Batched callbacks | `batch_size` added in #1239 (merged 26 June 2026). | [V] https://github.com/roboflow/supervision/pull/1239 |
| Key points in slices | Translated to full-image coordinates since #3351 (unreleased on 18 December). | [V] https://github.com/roboflow/supervision/pull/3351 |
| Slice sizes | Non-integer `slice_wh` and `overlap_wh` warn from 0.34.0 and change in 0.37.0. | [V] https://github.com/roboflow/supervision/pull/3336, https://github.com/roboflow/supervision/blob/develop/docs/changelog.md |
| Compact masks | Callback-owned masks are preserved. | [V] https://github.com/roboflow/supervision/pull/2847 |
| Per-slice results | Requested in #3324; open pull request #3366. | [V] https://github.com/roboflow/supervision/issues/3324, https://github.com/roboflow/supervision/pull/3366 |

## Recurring bug patterns

From merged pull requests between June and December 2026 [I], based on the pull requests linked above:

1. Class id mapping: dict `names`, category ids, sorted names, ids after merging.
2. File pairing and paths: case, Unicode, Windows paths, shared label files, relative `imagePath`.
3. Empty things: empty images, empty masks, missing areas, null sizes.
4. Coordinate conventions: rounding, 0-based against 1-based, negative extents.
5. Geometry dropped on export: OBB rotation, holes, multi-part masks, crowd flags.

These patterns are where real Lannotex exports are most likely to expose something new. [I]
