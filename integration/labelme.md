# LabelMe through supervision

| Field | Value |
|---|---|
| Lannotex export option | LabelMe |
| Load call | `sv.DetectionDataset.from_labelme(images_directory_path, annotations_directory_path, force_masks=False)` |
| Export call | `as_labelme(images_directory_path=None, annotations_directory_path=None)` |
| Upstream source | https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/labelme.py |
| Upstream tests | https://github.com/roboflow/supervision/blob/develop/tests/dataset/formats/test_labelme.py |
| Last checked | not yet |

## Known behaviour

Checked on 18 December 2026; detail and links in [format-edge-cases.md](../docs/research/format-edge-cases.md#labelme).

- `rectangle` loads as a box and `polygon` as a mask with its box. `circle`, `line`, `point` and `linestrip` are skipped with a warning.
- Shapes with the same label and a non-null `group_id` become one detection.
- Boxes load without `imageWidth` and `imageHeight`; masks need them.
- Class names come from the labels found in the files.
- Export writes masks as approximate polygons, so masks are not bit-exact and boxes may move by about one pixel.
- From the release after 0.34.0, export writes `imagePath` relative to the JSON file. 0.34.0 writes the file name only.

## Checks

- [ ] Image and object counts survive load, export and reload.
- [ ] Shape types Lannotex writes, and which are skipped.
- [ ] `group_id` use in Lannotex exports.
- [ ] Class ids when two folders with different label sets are loaded and merged.
- [ ] `imagePath` values: relative, absolute, Windows-style; does Labelme itself open the exported files?
- [ ] `imageData`: embedded or null, and whether supervision reads it.

## Results

| Date | supervision | Lannotex | Check | Result | Follow-up |
|---|---|---|---|---|---|

No checks run yet.

## Findings

None yet.
