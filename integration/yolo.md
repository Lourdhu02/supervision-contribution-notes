# YOLO through supervision

| Field | Value |
|---|---|
| Lannotex export option | YOLO |
| Load call | `sv.DetectionDataset.from_yolo(images_directory_path, annotations_directory_path, data_yaml_path, force_masks=False, is_obb=False, show_progress=False, *, compact_masks=False)` |
| Export call | `as_yolo(images_directory_path=None, annotations_directory_path=None, data_yaml_path=None, ..., is_obb=False, ignore_crowd=True, merge_segments=True)` |
| Upstream source | https://github.com/roboflow/supervision/blob/develop/src/supervision/dataset/formats/yolo.py |
| Upstream tests | https://github.com/roboflow/supervision/tree/develop/tests/dataset/formats (`test_yolo.py`, `test_yolo_compact.py`) |
| Last checked | not yet |

## Known behaviour

Checked on 18 December 2026; detail and links in [format-edge-cases.md](../docs/research/format-edge-cases.md#yolo).

- `names` may be a list or a dict; dict keys with gaps or a start above 0 are mapped to class ids 0, 1, 2 in order.
- Images load in sorted path order. An image without a label file loads with no detections.
- Segment rows load as masks; trailing confidence or tracker id is accepted.
- `is_obb=True` reads four corner pairs; export keeps rotation.
- Export skips crowd objects by default (`ignore_crowd=True`) and merges multi-segment masks (`merge_segments=True`).

## Checks

- [ ] Image and object counts survive load, export and reload, for boxes and for segments.
- [ ] `data.yaml`: list or dict `names`, and the class order after export.
- [ ] Images with no objects: empty `.txt` or no file, and what export writes.
- [ ] Coordinates at the image edge: values of exactly 0 and 1 after a round trip.
- [ ] Oriented boxes, if Lannotex exports them: corner order and rotation after a round trip.
- [ ] Segments with several parts: one object or several after reload?

## Results

| Date | supervision | Lannotex | Check | Result | Follow-up |
|---|---|---|---|---|---|

No checks run yet.

## Findings

None yet.
