# COCO through supervision

| Field | Value |
|---|---|
| Lannotex export option | COCO JSON |
| Load call | `sv.DetectionDataset.from_coco(images_directory_path, annotations_path, force_masks=False, show_progress=False, *, use_iscrowd=True, mask_rasterizer=None)` |
| Export call | `as_coco(images_directory_path=None, annotations_path=None, ...)` |
| Upstream source | https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/coco.py |
| Upstream tests | https://github.com/roboflow/supervision/tree/develop/tests/dataset/formats (`test_coco.py`, `test_coco_export.py`, `test_coco_reference.py`) |
| Last checked | not yet |

## Known behaviour

Checked on 18 December 2026; detail and links in [format-edge-cases.md](../docs/research/format-edge-cases.md#coco).

- `iscrowd` and `area` are kept in `Detections.data` by default.
- Polygon lists and RLE dicts both load; an empty segmentation gives an empty mask.
- Two polygon rasterisers. Omitting `mask_rasterizer` warns since 0.32.0. Pass it explicitly in every check.
- Export picks polygon or RLE per mask. A one-pixel line becomes RLE and, without an `iscrowd` field, a crowd object.
- Classes are ordered by category id; export writes `category_id = class_index + 1`.

## Checks

- [ ] Image and object counts survive load, export and reload.
- [ ] Category ids and names: compare Lannotex's ids with what `as_coco` writes.
- [ ] Crowd flag: does Lannotex write `iscrowd`? What happens to thin masks on export?
- [ ] Polygons: pixel counts with `mask_rasterizer="supervision"` and `"pycocotools"`, against Lannotex's own mask.
- [ ] Masks with holes and several parts: polygon or RLE on export, and identical after reload?
- [ ] Images with no annotations: kept on load and on export?
- [ ] `file_name` with sub-folders or non-ASCII characters.

## Results

| Date | supervision | Lannotex | Check | Result | Follow-up |
|---|---|---|---|---|---|

No checks run yet.

## Findings

None yet.
