# Integration notes

What happens when a Lannotex export is loaded through supervision and written back. One file per export format. This is where week 1 of [PLAN.md](../PLAN.md) gets recorded, and where later re-checks against new supervision releases go.

| Format | Notes |
|---|---|
| COCO JSON | [coco.md](coco.md) |
| YOLO | [yolo.md](yolo.md) |
| Pascal VOC XML | [pascal-voc.md](pascal-voc.md) |
| LabelMe JSON | [labelme.md](labelme.md) |

The supervision call for each format and the edge cases upstream has already fixed are in [docs/research/format-edge-cases.md](../docs/research/format-edge-cases.md). Start there before running a check, so known behaviour is not reported as a bug.

## How to run a check

1. Export a small Lannotex project in the format. Keep the export in `private/` if it holds any real data; Git ignores that folder.
2. Load it with the matching `sv.DetectionDataset.from_*` call, then write it back with `as_*` into a temporary folder.
3. Load the written copy again and compare: image count, object count per image, class names and ids, boxes, masks, and any extra fields.
4. Record the result in the format's file, in the **Results** table, with the supervision version and Lannotex version.
5. A mismatch that is not explained by documented behaviour becomes a reproduction in [reproductions/](../reproductions/README.md), built from a public fixture, never from the private export.

## Rules

- Record expected behaviour too. "Matches the docstring" is a useful result.
- Record the supervision release or `develop` commit for every row. Results go stale quickly.
- Never paste private file names, paths, class names or images here.
- Use the format names Lannotex uses in its export dialog.

Copy [_TEMPLATE.md](_TEMPLATE.md) to add another format.
