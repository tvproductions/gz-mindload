# gz-mindload

A cognitive complexity scorer over CPython's `ast`, after G. Ann Campbell's
*Cognitive Complexity*. It never executes the code it scores.

The scorer defines Python-specific increments, including comprehension filters
and pattern guards. When comparing with SonarQube or another analyzer, check
how each tool handles the constructs in the same source. A score describes the
control flow the tool counts. Project thresholds and readability judgments
depend on the consuming project.

```python
from gz_mindload import score_cognitive

for record in score_cognitive(source, "module.py"):
    print(record.name, record.line, record.score)
```

```bash
gz-mindload PATH...
```

## Python support

gz-mindload supports CPython 3.12 and 3.14. The scorer uses the running
interpreter's grammar. Use Python 3.12 to check code for X-Plane (XPPython3).

Run the scorer from the checkout against a plugin file with uv-managed Python.

```bash
uv run --locked --isolated --no-dev --python 3.12.16 gz-mindload --json PI_Display.py
```

## Provenance

Extracted as-is from [gzkit](https://github.com/tvproductions/gzkit) at commit
`a06a4f36a8e3fc538d8f20b61df91b9bf42d1ee7`: `src/gzkit/complexity/cognitive.py` and its tests. Only import paths
and the module named in the usage line changed.

## Development

```bash
uv python install
uv sync --locked
uv run --locked unittest-parallel -s tests --buffer
```

uv uses the project's pinned CPython 3.12.16 by default. Run the same suite
on 3.14 in an isolated environment with the same lockfile.

```bash
uv run --locked --isolated --python 3.14.11 unittest-parallel -s tests --buffer
```
