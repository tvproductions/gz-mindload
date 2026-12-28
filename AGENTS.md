# Project agent instructions

Read [AGENTS-gzlite.MD](AGENTS-gzlite.MD) for this project's development stack.

Run `uv run --locked gzlite verify --project .` and
`uv run --locked pre-commit run --all-files` for full Python verification.
The routine and release workflows use Python 3.14.11 and uv 0.14.0.
Install the separate on-demand analysis tools with `uv sync --locked --group hygiene`.

## Verifier version exception

The `gzlite` development dependency stays at 0.28.2 while the adopted template
is 0.31.1. This selection is noncurrent and conditional.

- **Reason:** from 0.29.0, `gzlite verify` requires a `settings.json`, a settings
  loader and a `pydantic-settings` runtime dependency. This package has no
  runtime settings, and adding them only for the verifier would change the
  published product.
- **Evidence:** on 2026-12-28, 0.31.1 failed in a disposable copy with
  `settings.json: required checkout file 'settings.json' is missing or invalid`.
  0.28.2 passed on the same tree.
- **Open gap:** the template's typed-settings requirement is unmet.
- **Owner:** project maintainer.
- **Revisit:** by 2027-03-31, or sooner if GZ Lite exempts projects without
  runtime settings or this package gains a real setting.
