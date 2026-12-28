# Changelog

## 0.2.0 — Unreleased

- Support Python 3.12 for X-Plane alongside Python 3.14.
- Exclude calls to a function’s same-named parameter from its recursion score.
  Direct self-calls retain their recursion increment.

## 0.1.1 — 2026-12-06

- Discover functions defined inside module and class loops or pattern matches.
- Return API scores in source order across exception handlers, `else`, and `finally`.
- Raise `SyntaxError` for compiler-invalid source, including `return` and
  `break` at module level.
