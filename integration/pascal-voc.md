# Pascal VOC through supervision

| Field | Value |
|---|---|
| Lannotex export option | Pascal VOC |
| Load call | `sv.DetectionDataset.from_pascal_voc(images_directory_path, annotations_directory_path, force_masks=False, show_progress=False)` |
| Export call | `as_pascal_voc(images_directory_path=None, annotations_directory_path=None, ...)` |
| Upstream source | https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/pascal_voc.py |
| Upstream tests | https://github.com/roboflow/supervision/blob/develop/tests/dataset/formats/test_pascal_voc.py |
| Last checked | not yet |

## Known behaviour

Checked on 18 December 2026; detail and links in [format-edge-cases.md](../docs/research/format-edge-cases.md#pascal-voc).

- Images pair with XML files by stem, ignoring case and Unicode normalisation. An image without XML loads with no detections.
- Decimal coordinates load. Export rounds corners and uses 1-based devkit extents.
- Class ids follow sorted class names.
- `<polygon>` children are optional and load as masks.
- `difficult`, `truncated` and `occluded` are not read.

## Checks

- [ ] Image and object counts survive load, export and reload.
- [ ] Boxes after a round trip: any one-pixel shift from 0-based and 1-based handling?
- [ ] Class ids when Lannotex's class order is not alphabetical.
- [ ] `difficult` and `truncated`: does Lannotex write them, and does anyone need them back?
- [ ] Polygons, if Lannotex writes them: same mask after reload?
- [ ] File names that differ only in case.

## Results

| Date | supervision | Lannotex | Check | Result | Follow-up |
|---|---|---|---|---|---|

No checks run yet.

## Findings

None yet.
