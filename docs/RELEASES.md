# Releases and accuracy

This repository publishes no software, packages or version tags. Roboflow controls supervision's releases. What this repository does publish is a record, so its "release" is the state of `main`, and the main duty is keeping that record accurate.

## Keeping the log accurate

- Every row in [CONTRIBUTION-LOG.md](../CONTRIBUTION-LOG.md) links to the upstream item. The upstream page is the source of truth for status.
- Check the status of every open item during the weekly routine.
- Record the supervision version or commit a reproduction was run against. Re-run it before filing upstream.
- When upstream ships a fix, record the release number from upstream's release notes, not from memory.
- Keep entries for closed, rejected and abandoned work. Do not remove a row because the result was poor.

## Correcting mistakes

- Fix a wrong fact in place, in a commit or pull request that says what was wrong.
- If a correction changes the meaning of an entry, add a dated line under that file's **Outcome** or **Notes** section instead of rewriting history silently.
- Corrections from other people follow [CONTRIBUTING.md](../CONTRIBUTING.md).
- Structural changes to the repository, not log updates, go in [CHANGELOG.md](../CHANGELOG.md).

## If the work stops

If contributions pause for more than a month, say so in the README status section with the date. If they stop for good, mark the repository as archived and leave every upstream link in place.
