# Project agent instructions

Read [AGENTS-gzlite.MD](AGENTS-gzlite.MD) for this project's development stack.

Use uv-managed Python for all checks. The default is CPython 3.12.16 for
X-Plane. Routine and release workflows use uv 0.14.0 and test both supported
families. Run both commands for full Python verification.

```bash
uv run --locked pre-commit run --all-files
uv run --locked --isolated --python 3.14.11 unittest-parallel -s tests --buffer
```

Verify the embedded interpreter separately.
Install the separate on-demand analysis tools with `uv sync --locked --group hygiene`.

## X-Plane verification

The maintainer approved project-owned checks for X-Plane on 2026-12-28.
GZ Lite 0.28.2 requires an exact 3.14 pin in `.python-version`. Use the
X-Plane baseline's unittest-parallel runner, Ruff and ty. These checks omit
GZ Lite's checkout validation. Revisit when the verifier supports a 3.12 pin.

- **Reason:** from 0.29.0, `gzlite verify` requires a `settings.json`, a settings
  loader and a `pydantic-settings` runtime dependency. This package has no
  runtime settings, and adding them only for the verifier would change the
  published product.
- **Evidence:** on 2026-12-28, 0.31.1 failed in a disposable copy with
  `settings.json: required checkout file 'settings.json' is missing or invalid`.
  0.28.2 passed on the same tree with the former 3.14 pin.
- **Open gap:** the template's typed-settings requirement is unmet.
- **Owner:** project maintainer.
- **Revisit:** by 2027-03-31, or sooner if GZ Lite exempts projects without
  runtime settings or this package gains a real setting.
