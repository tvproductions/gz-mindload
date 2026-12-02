# Project agent instructions

Read [AGENTS-gzlite.MD](AGENTS-gzlite.MD) for this project's development stack.

Run `uv run --locked gzlite verify --project .` and
`uv run --locked pre-commit run --all-files` for full Python verification.
The routine and release workflows use Python 3.14.10 and uv 0.13.12.
Install the separate on-demand analysis tools with `uv sync --locked --group hygiene`.
