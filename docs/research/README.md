# Research

Evidence behind [PLAN.md](../../PLAN.md) and [ROADMAP.md](../../ROADMAP.md). Checked on 18 December 2026 against supervision's `develop` branch and its release 0.34.0. The earlier pass, dated 16 December 2026, is summarised in [RESEARCH.md](../../RESEARCH.md); this folder replaces its detail.

## Files

| File | What it answers |
|---|---|
| [claims-check.md](claims-check.md) | Is each claim in PLAN.md and the old RESEARCH.md still true? Confirmed, corrected or not verified, with refreshed numbers. |
| [upstream-codebase.md](upstream-codebase.md) | Where the dataset, mask and slicer code and tests live upstream, which checks a pull request must pass, and how often releases ship. |
| [format-edge-cases.md](format-edge-cases.md) | Which supervision call loads each Lannotex export format, and the edge cases already fixed or still open. |
| [open-issues.md](open-issues.md) | A ranked shortlist of upstream issues that fit this plan, with age and claim status. |
| [community.md](community.md) | Where the supervision community talks, how outside contributors are credited, and how these notes can help others. |

## Method

- Upstream files were read on `develop`: the contributing guide, the PR template, the pre-commit configuration, the CI workflows, `pyproject.toml`, the changelog and the dataset, mask and slicer sources.
- Issue, pull request and release data came from GitHub pages and the public GitHub API on 18 December 2026. Counts are as returned that day and will drift.
- "Outside contributor" means a pull request author whose GitHub association with the repository is not `MEMBER`, `OWNER` or `COLLABORATOR`, and who is not a bot. Some of these accounts may still work for Roboflow. That is not visible from GitHub data.
- Merge times are hours from a pull request's creation to its merge.
- Alternative projects from the 16 December pass were re-checked only for stars, archive status and the policy line each claim rested on.

## Evidence marks

| Mark | Meaning |
|---|---|
| `[V]` | The page or API response was opened and read. |
| `[S]` | Seen only in a search result summary. |
| `[W]` | Weak source, such as a third-party copy or a self-published statistic. |
| `[I]` | Inference from the evidence. Not a direct observation. |

Every `[V]`, `[S]` and `[W]` line carries a link. Numbers without a mark are not used.

## Limits

- The Roboflow Discord was not opened, so its rules are not recorded.
- GitHub association data cannot tell Roboflow staff without public organisation membership from outside contributors.
- Lannotex's exact export output was not inspected for this pass. Edge cases in [format-edge-cases.md](format-edge-cases.md) are listed as things to check against real exports, not as known Lannotex bugs.
