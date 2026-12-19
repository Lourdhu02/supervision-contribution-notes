# Working on this repository

This repository is Markdown, small fixtures and GitHub configuration. There is nothing to build or install. Upstream code work happens in a separate clone of supervision, described in [UPSTREAM-WORKFLOW.md](UPSTREAM-WORKFLOW.md).

## Commit identity

Every commit must use the `Lourdhu02` identity. Before committing, check both values:

```sh
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

If either shows another name or email, set the identity for this repository only with `git config user.name` and `git config user.email`. Never rely on the machine's global Git author, and never change global Git configuration for this project. Check the same thing in the supervision clone.

## Branches

- `main` is the published record.
- Use one short-lived branch per change: `log/<topic>` for log and contribution entries, `repro/<slug>` for reproductions, `docs/<topic>` for process documents, `chore/<topic>` for configuration.
- Weekly log entries may go straight to `main` by the maintainer. Everything else goes through a pull request.

When GitHub is connected, protect `main` with a ruleset: pull requests required, no force pushes, no deletion, and the link check as a required status check.

## Writing conventions

- British spelling, plain sentences, no emojis.
- File names follow the rules in each folder's README.
- Dates are `YYYY-MM-DD`. Weeks are ISO weeks, `YYYY-Www`.
- Link to upstream items by full URL. Link within this repository by relative path.
- Mark anything not checked against a source as unverified, in the style of [RESEARCH.md](../RESEARCH.md).
- Line endings and whitespace follow `.editorconfig` and `.gitattributes`.

## Data that must never be committed

Private datasets, client or employer material, credentials, tokens, personal data and model weights. Keep exports under investigation in `private/` at the repository root, which Git ignores. [reproductions/README.md](../reproductions/README.md) says what fixtures are allowed.

## Link check

The `Docs` workflow in `.github/workflows/docs.yml` runs [lychee](https://github.com/lycheeverse/lychee) in offline mode on every Markdown file, so broken relative links fail the pull request. To run the same check locally with lychee installed:

```sh
lychee --offline --no-progress './**/*.md'
```

External links are not checked automatically. Check them by hand when editing a file.
