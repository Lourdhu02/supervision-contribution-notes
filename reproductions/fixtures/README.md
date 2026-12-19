# Shared fixtures

Rules for the tiny public fixtures used across reproductions and [integration/](../../integration/README.md) checks. A fixture specific to one bug lives in that reproduction's own `fixture/` folder, as [reproductions/README.md](../README.md) describes. This folder is for the small set reused by many checks.

No fixture has been added yet.

## Rules

- **Made from scratch.** Images are generated: plain backgrounds with simple shapes, drawn in a few lines of code that are described in the fixture's README. No photographs.
- **Licence.** Fixtures made for this repository are under the repository's [MIT licence](../../LICENSE). A third-party file is allowed only if its licence permits redistribution; name the source and licence.
- **No private data.** Nothing from a client, employer or private Lannotex project: no file names, class names, paths or images.
- **Size.** Under 100 KB per fixture folder. Images of 64 by 64 pixels are usually enough.
- **Same scene in every format.** Where possible, one synthetic scene is exported by Lannotex in COCO, YOLO, Pascal VOC and LabelMe, so results can be compared across formats.
- **Described.** Each fixture folder has a README stating how it was made, the Lannotex version that exported it, the licence, and what it covers.
- **Stable.** Do not change a fixture that a reproduction or upstream issue links to. Add a new one instead.

## Planned fixtures

Each row becomes a folder when it is first needed. The "Covers" column follows the edge cases in [format-edge-cases.md](../../docs/research/format-edge-cases.md).

| Folder name | Covers | Status |
|---|---|---|
| `basic-boxes/` | Two classes, three boxes, one image with no objects | planned |
| `masks-holes-parts/` | A mask with a hole, a mask in two parts, a one-pixel-wide line | planned |
| `class-ids/` | Class ids that start at 1 and skip a value; class order that is not alphabetical | planned |
| `edges/` | Boxes touching each image border | planned |
| `oriented-boxes/` | Two rotated boxes, if Lannotex exports them | planned |
| `labelme-shapes/` | Rectangle, polygon, circle, point and a grouped pair | planned |

## Layout of a fixture folder

```text
reproductions/fixtures/basic-boxes/
  README.md      how it was made, licence, coverage
  images/        generated images
  coco/          Lannotex COCO export
  yolo/          Lannotex YOLO export
  pascal-voc/    Lannotex Pascal VOC export
  labelme/       Lannotex LabelMe export
```
