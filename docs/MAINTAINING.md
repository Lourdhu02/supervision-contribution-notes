# Maintaining

## Labels

Labels are defined in [`.github/labels.yml`](../.github/labels.yml). That file is the source of truth. No workflow syncs it, so create or edit labels on GitHub by hand to match it, and change the file in the same pull request.

- `type/*`: what kind of upstream work an issue or note is about.
- `status/*`: where the matching upstream item stands.
- `area/*`: the part of supervision involved.

## Triage of incoming issues

Check new issues during the weekly routine.

| Issue | Action |
|---|---|
| Correction | Check the source given. Fix it, or reply with the reason it stands. Label `type/docs`. |
| Contribution idea | Check that real data is behind it and that upstream has not already covered it. Label `status/planned` and an `area/*` label, or close with the reason. |
| Bug or feature request for supervision | Point to the [upstream issue tracker](https://github.com/roboflow/supervision/issues) and close. |
| Security report posted in public | Hide or delete the details, then follow [SECURITY.md](../SECURITY.md). |
| Question | Move it to Discussions. |

## Keeping the log current

Each week, as part of the routine in [ROADMAP.md](../ROADMAP.md):

1. Open every upstream item with status `open` or `blocked` and update its status in [CONTRIBUTION-LOG.md](../CONTRIBUTION-LOG.md) and its file in `contributions/`.
2. Make sure every upstream item from the past week has a log row.
3. Write the weekly file.

Each quarter, check that every row has a matching file in `contributions/`, that every reproduction in [reproductions/INDEX.md](../reproductions/INDEX.md) states whether it still fails on the latest release, and that the README status is still true. Write the quarterly review in [reviews/](../reviews/README.md).

## Pull requests to this repository

Check that sources are given, that no private data is included, that links resolve and that the author identity is correct. Squash-merge to keep `main` readable.
