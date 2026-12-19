# Community

Where the supervision community talks, how outside contributors are credited, and how these notes can be useful to others. Checked on 18 December 2026. Marks are explained in [README.md](README.md).

## Channels

| Channel | Use | Rules seen | Evidence |
|---|---|---|---|
| GitHub issues | Bugs and feature requests, through two forms. Blank issues are disabled. | Use the bug or feature form. | [V] https://github.com/roboflow/supervision/blob/develop/.github/ISSUE_TEMPLATE/config.yml |
| GitHub Discussions | Questions (Q&A), ideas, show and tell, and a "Contribution" category. 274 discussions. | The issue form points questions here. | [V] https://github.com/roboflow/supervision/discussions |
| Roboflow forum | Help on Roboflow products; categories include Community Help, Feature Reqs and Show & Tell. | English titles; search before posting; mark the answer that solved it. The team mostly reads it on weekdays. | [V] https://discuss.roboflow.com/t/readme-welcome-to-the-roboflow-community-forum/11118 |
| Roboflow Discord | General community chat, linked from the issue form. | Not read. | [V] https://github.com/roboflow/supervision/blob/develop/.github/ISSUE_TEMPLATE/config.yml |

For this project, GitHub issues and pull requests are the channel that counts. Discussions suit design questions before an issue. The forum is mostly about the hosted Roboflow product, not the library. [I]

## How outside contributors are credited

- Each GitHub release lists its contributors by handle. 0.34.0 lists 10 accounts and 0.33.4 lists 8; neither has a separate "new contributors" section. [V] https://github.com/roboflow/supervision/releases
- Changelog entries link the pull request number, not the author. [V] https://github.com/roboflow/supervision/blob/develop/docs/changelog.md
- The GitHub contributors graph lists 285 accounts. A maintainer pointed to it as the measure of the time scale for maintainer roles. [V] https://github.com/roboflow/supervision/discussions/3246
- Maintainer and triage roles are not offered up front. They go to people who have contributed for a long time and need Roboflow's agreement. [V] https://github.com/roboflow/supervision/discussions/3246
- Roboflow runs monthly Community Awards on its forum, based on forum activity, not code. [V] https://discuss.roboflow.com/c/community-awards/18
- Roboflow gives account credits for publishing work built with its products. [V] https://roboflow.com/contribute

What this means for the plan [I]:

- A merged pull request shows up as a handle in one release note among many. The record in this repository is what makes a year of work readable as a whole.
- Reviews and reproductions do not appear in release notes at all. Logging them here is the only public trace.
- A maintainer role is at best a later outcome after sustained work, not a goal for the first year.

## Making these notes useful to others

1. **Public reproduction index.** [reproductions/INDEX.md](../../reproductions/INDEX.md) lists every reproduction with format, supervision version, status and upstream link. Users who hit the same bug can find a fixed version quickly. [I]
2. **Format integration notes.** [integration/](../../integration/README.md) records, per format, what survives a round trip through supervision. That is the cross-format table upstream lacks. [I]
3. **Shared fixtures.** Tiny, licence-clean fixtures described in [reproductions/fixtures/](../../reproductions/fixtures/README.md) can be reused in upstream tests if maintainers want them. [I]
4. **Link both ways.** Each upstream issue or pull request can link its reproduction here in one line, where upstream's template allows a repro link. Do not post this repository in upstream threads for promotion. [I]
5. **Quarterly summary.** A short public review each quarter in [reviews/](../../reviews/README.md) with numbers from the log. [I]

## Things not to do

- Do not ask for triage or maintainer rights early. The 11 December 2026 reply sets the expectation. [V] https://github.com/roboflow/supervision/discussions/3246
- Do not move upstream support questions into this repository. Point them to upstream, as [SUPPORT.md](../../SUPPORT.md) says.
