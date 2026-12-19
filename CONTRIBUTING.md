# Contributing

This repository records one person's contributions to [Roboflow supervision](https://github.com/roboflow/supervision). It does not accept changes to supervision itself. Those go upstream, under upstream's rules.

## What fits here

- **Corrections.** A wrong link, a status that has changed upstream, a factual error in the notes.
- **Better reproductions.** A smaller fixture, a confirmation on another operating system or supervision version, or a note that a later release fixed the problem.
- **Links to upstream outcomes.** An upstream fix or discussion that resolves something recorded here.
- **Contribution ideas.** A supervision problem worth investigating, backed by real data.

What does not fit: patches to supervision, feature requests for supervision, and support questions about supervision. Use the [upstream issue tracker](https://github.com/roboflow/supervision/issues) for those.

## How to propose a change

1. For anything bigger than a typo, open an issue first with the matching form: **Correction** or **Contribution idea**.
2. Fork the repository and make one change per pull request.
3. Follow the templates in `contributions/`, `reproductions/` and `weekly/`, and the conventions in [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md).
4. Give a source for every claim. Separate what you observed from what you infer.
5. Open a pull request and fill in the template.

## Data rules

- Commit only fixtures you created or are allowed to redistribute. [reproductions/README.md](reproductions/README.md) has the full rules.
- Never commit private datasets, client or employer material, credentials, tokens or personal information.
- Do not post security details about supervision here. See [SECURITY.md](SECURITY.md).

## Licence of contributions

By contributing you agree that your contribution is licensed under the [MIT licence](LICENSE) of this repository. There is no contributor licence agreement here. Upstream supervision requires its own agreement for code submitted there.

## Conduct

All participation follows the [Code of Conduct](CODE_OF_CONDUCT.md).
