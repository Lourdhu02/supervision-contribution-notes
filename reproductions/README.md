# Reproductions

Minimal, public reproductions of bugs found while loading Lannotex exports through supervision. Each one should let anyone confirm the problem in a few minutes on a clean environment.

## Layout

One folder per reproduction, named `YYYY-MM-DD-short-slug/` after the day it was first reproduced:

```text
reproductions/
  2027-01-10-labelme-empty-shapes/
    README.md      copied from _TEMPLATE.md
    fixture/       the smallest input that shows the problem
```

Paste the exact snippet that was run into the README. Keep it as short as the bug allows.

List every reproduction in [INDEX.md](INDEX.md). Fixtures reused by several reproductions live in [fixtures/](fixtures/README.md).

## What data may be committed

Allowed:

- Annotation files and images you made yourself for the reproduction, such as a few boxes drawn on a plain generated image.
- Files whose licence allows redistribution, with the source and licence named in the README.

Not allowed:

- Any part of a private, client or employer dataset, even a single image or label file.
- Images of identifiable people, number plates, or other personal data.
- Credentials, tokens, internal paths or hostnames.
- Model weights.

Keep each fixture under 100 KB. If the bug only appears with a large input, describe how to generate it instead of committing it.

Keep real exports you are investigating in a `private/` folder at the repository root. Git ignores it.

## Before filing upstream

1. Run the reproduction on the latest supervision release and on upstream's development branch, `develop`, on the day of filing. Upstream merges many fixes each day.
2. Search upstream issues and pull requests, open and merged, for the same problem.
3. Check [format-edge-cases.md](../docs/research/format-edge-cases.md) and the format's docstring, so documented behaviour is not reported as a bug.
4. If it still fails and is new, file the issue upstream with the reproduction inline, then add the link to the README, to [INDEX.md](INDEX.md) and to the [contribution log](../CONTRIBUTION-LOG.md).
