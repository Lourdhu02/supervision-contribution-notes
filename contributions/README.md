# Contributions

One file per upstream issue, pull request, review or documentation change on [roboflow/supervision](https://github.com/roboflow/supervision). The [contribution log](../CONTRIBUTION-LOG.md) is the index. These files hold the detail.

## Naming

`YYYY-MM-DD-short-slug.md`, where the date is the day the item was opened upstream (or the review was left) and the slug is a few lower-case words joined by hyphens. Example: `2027-01-12-labelme-empty-shapes.md`.

Start a file when the item is opened upstream, not before. Work that is still only an idea belongs in the weekly log.

## What each file records

Copy [_TEMPLATE.md](_TEMPLATE.md) and fill in:

- **Context:** the real case that led to it, and which upstream issues and pull requests were searched first.
- **Reproduction:** a link to the folder in [reproductions/](../reproductions/README.md), or the steps if they are short.
- **Change:** what the pull request changes and how it was tested.
- **Review:** what the reviewers asked for, what changed as a result, and what was learned.
- **Outcome:** merged, closed or abandoned, with the date and the release that shipped it, if any.

Keep the file once the item closes, whatever the result. A rejected pull request with a clear reason is still a useful record.
