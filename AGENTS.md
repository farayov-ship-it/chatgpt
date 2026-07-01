# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single, zero-dependency static web app: a browser calculator (`calculator.html`, with an identical extensionless copy `calculator`). There is no package manager, build step, backend, database, tests, or linter.

- **Run it**: serve the repo root over HTTP and open the page, e.g. `python3 -m http.server 8000` from `/workspace`, then visit `http://localhost:8000/calculator.html`. Opening `file:///workspace/calculator.html` directly also works.
- **Build / lint / test**: none exist. There is nothing to install, build, or run in CI.
- **Logic note**: calculations are done in-browser via `eval(current)` in the inline `<script>`; invalid input shows `Ошибка`.
