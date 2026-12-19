# Upstream workflow

How work on [roboflow/supervision](https://github.com/roboflow/supervision) is prepared, submitted and recorded. Upstream's own documents always take priority over this one. The commands below were checked against upstream's [CONTRIBUTING.md](https://github.com/roboflow/supervision/blob/develop/.github/CONTRIBUTING.md) on 18 December 2026; read it again before each pull request, because it changes. Detail and sources are in [research/upstream-codebase.md](research/upstream-codebase.md).

## One-time setup

1. Fork supervision to the personal account `Lourdhu02`. Upstream asks for a personal fork, because maintainers cannot push to forks owned by an organisation.
2. Clone the fork into its own folder, outside this notes repository. Upstream's commands:

   ```sh
   git clone --depth 1 -b develop https://github.com/Lourdhu02/supervision.git
   cd supervision
   git remote add -t develop upstream https://github.com/roboflow/supervision.git
   git fetch upstream
   ```

   Drop `--depth 1` when full history is needed, for example to find when a bug appeared.
3. Check the commit identity as described in [DEVELOPMENT.md](DEVELOPMENT.md).
4. Install [uv](https://docs.astral.sh/uv/getting-started/installation/), then install and verify:

   ```sh
   uv sync --group dev --group docs --extra metrics
   uv run pytest
   ```

   Add `--extra coco` when working on COCO polygons with `mask_rasterizer="pycocotools"`. CI installs with `--extra metrics --extra coco`.
5. Optionally run the hooks on every commit with `uv run pre-commit install`.
6. Sign the contributor agreement when the `cla-assistant` bot asks on the first pull request. Unsigned pull requests are not merged.

## Keeping the fork in sync

Pull requests target `develop`, which is also upstream's default branch.

```sh
git fetch upstream
git switch develop
git merge --ff-only upstream/develop
git push origin develop
```

Never commit to the fork's `develop` directly. Start every branch from a freshly fetched `upstream/develop`.

## Before opening anything

- Read upstream's CONTRIBUTING.md and the pages under [docs/contributing](https://github.com/roboflow/supervision/tree/develop/docs/contributing), every time.
- Start from a real problem: an existing issue, or a mismatch found with real Lannotex exports. Do not chase edge cases that have no real data behind them.
- Re-run the reproduction on `develop` on the day of filing. Upstream merged 222 pull requests from 1 to 17 December 2026, so bugs are often fixed within days.
- Search open and merged pull requests and issues for the same problem. Most dataset fixes arrive as pull requests without an issue, so search pull request titles too.
- For a new feature, open an issue first and wait for a maintainer. Upstream favours features with broad use over narrow ones.
- Have at most one pull request open upstream at a time.
- Changes under `.github/` belong to a named code owner. Wait for a maintainer to agree on the issue first.

## Branches

Upstream's form is `<prefix>/<short-description>`, created from `upstream/develop`:

```sh
git checkout -b fix/coco-crowd-roundtrip upstream/develop
```

Upstream lists the prefixes `feat/`, `fix/`, `docs/`, `chore/`, `test/` and `refactor/`. Add the issue number to the description when there is one, for example `fix/2318-coco-obb-export`.

## Making the change

- One problem per pull request. No unrelated clean-up. Stage only the files you changed.
- For a bug, write the failing test first, then the smallest fix. The PR template asks to show the test failing on `develop` and passing with the change.
- Follow upstream's test structure: Arrange-Act-Assert, one action per test, a one-line docstring on each test, related tests in a class, `pytest.mark.parametrize` with `pytest.param(..., id=...)` for structurally identical cases. Extend an existing parametrisation before adding a test.
- Tests that claim parity with a reference package compute expected values from that package, not hard-coded numbers.
- Type hints on all new code; mypy runs in pre-commit.
- Google-style docstrings with a `pycon` doctest example for new public functions, plus a docs entry.
- Add a changelog bullet under `## Unreleased` in `docs/changelog.md`, starting with a bold topic label such as `**Datasets and metrics**` or `**Masks and key points**`. Skip it for lint, type, formatting or docs-only changes.
- No breaking change without upstream's deprecation cycle: warn, name the version, keep the old behaviour for at least three minor releases. The only exception is a reproducer proving the old behaviour was wrong.
- Avoid top-level imports of heavy dependencies and Python loops where NumPy fits.
- For performance work, include before and after numbers and how they were measured.
- Commit messages follow upstream's conventional form, `<type>[optional scope]: <description>`, for example `fix(dataset): ...`.

## Checks to run locally

Upstream's commands:

```sh
uv run pre-commit run --all-files
uv run pytest
```

When docs or docstring examples change:

```sh
uv run --group docs mkdocs serve
uv run phmdoctest pyproject.toml
```

Upstream then runs `MPLBACKEND=Agg uv run --extra metrics pytest doc-tests -k "not test_nothing_passes"` for documentation examples.

CI also runs the suite on Windows and macOS, with minimum dependency versions, with PyTorch, and as a clean wheel without OpenCV. A failure there that does not reproduce locally is worth a note in the pull request rather than a guess.

## Opening the pull request

- Open it from the personal fork with `base` set to `develop`.
- Fill in every section of upstream's PR template: description with a minimal repro, motivation, changes made, testing with the commands and output, and additional notes.
- Write the description and every review reply yourself, in your own words.
- Link the issue and the reproduction.
- Keep "Allow edits by maintainers" switched on.

## Responding to review

- Answer every point, either with a change or a short reason.
- pre-commit.ci may push formatting fixes to the branch. Pull before adding commits.
- Push follow-up commits rather than force-pushing during review, unless upstream asks otherwise.
- If review stalls, wait at least a week before a polite follow-up. Merges usually happen within a day, so a week of silence is unusual.
- Accept a "no" from the maintainers and record the reason.

## Recording the outcome here

1. When the item is opened: add a row to [CONTRIBUTION-LOG.md](../CONTRIBUTION-LOG.md) and start a file in [contributions/](../contributions/README.md).
2. During review: note the feedback in the contribution file.
3. When it closes: update the status and outcome in both places, with the date and the release that shipped it. Patch releases follow merges within days; take the number from upstream's [changelog](https://github.com/roboflow/supervision/blob/develop/docs/changelog.md).
4. If it came from a reproduction, update [reproductions/INDEX.md](../reproductions/INDEX.md).
5. Mention it in that week's file in [weekly/](../weekly/README.md).
