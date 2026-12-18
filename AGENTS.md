# Agent notes

Verticals turns one topic into one finished vertical video. It runs from the command line: `python -m verticals`.

## Read first

- [CONTRIBUTING](.github/CONTRIBUTING.md): setup, commands, tests, and a map of the code.
- [docs/commands.md](docs/commands.md): every command and flag.
- [docs/providers.md](docs/providers.md): which key each provider needs, and what a video costs. The stage table is in the README.

## Rules

- Keep API keys out of the repository. `.env`, `config.json` and `*.key` are in `.gitignore`.
- Do not move or rename the code in `verticals/` or the profiles in `niches/`.
- A new niche is one YAML file in `niches/`. Copy an existing profile.
- Every stage saves its result in the draft file. Keep that, so a failed run can resume.
- The pipeline saves each video on disk and uploads nothing. `verticals/upload.py` exists, and no command calls it.
- Run `pytest` before you change a stage.
