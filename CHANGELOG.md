# Changelog

Structural changes to this notes repository: new folders, templates, process and policy changes. Upstream work is tracked in [CONTRIBUTION-LOG.md](CONTRIBUTION-LOG.md), not here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). This repository publishes no versions, so entries are grouped by date.

## Unreleased

### Added

- Contribution log, roadmap and maintainers list.
- `contributions/`, `reproductions/` and `weekly/` folders, each with a README and a template.
- Upstream workflow, maintenance guide and documentation index in `docs/`.
- Label definitions, Dependabot for GitHub Actions, a relative-link check workflow and funding file.
- Issue forms for contribution ideas and corrections.
- `docs/research/`, checked on 18 December 2026: claims check, upstream codebase map, format edge cases, open-issue shortlist and community notes.
- `integration/` with one file per Lannotex export format and a template.
- `reviews/` for quarterly reviews, with a template.
- `reproductions/INDEX.md` and rules for shared fixtures in `reproductions/fixtures/`.
- `weekly/INDEX.md` with the planned focus per week.

### Changed

- README rewritten around the log and folder layout.
- Code of Conduct replaced with Contributor Covenant 2.1.
- Contributing, governance, security, support, development and log-keeping documents rewritten for a notes repository.
- Commit identity and data rules moved into `docs/DEVELOPMENT.md` and `CONTRIBUTING.md`.
- `RESEARCH.md` reduced to a short summary pointing to `docs/research/`.
- `PLAN.md` and `ROADMAP.md`: weeks 3 and 4 changed after research, risks updated, a switching rule added, and a "Changes after research" section.
- `docs/UPSTREAM-WORKFLOW.md` aligned with upstream's documented commands, branch prefixes, checks and changelog rules.
- Quarterly reviews moved from weekly files to `reviews/`.
- Label descriptions for `area/ci` and `area/cookbook` no longer name issues that are done or claimed.

### Removed

- Generic bug report and feature request forms, replaced by the new issue forms.
