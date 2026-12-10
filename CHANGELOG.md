# Changelog

## 0.1.2 — Unreleased

- Exclude calls to a function’s same-named parameter from its recursion score.
  Direct self-calls retain their recursion increment.

## 0.1.1 — 2026-12-06

- Discover functions defined inside module and class loops or pattern matches.
- Return API scores in source order across exception handlers, `else`, and `finally`.
- Raise `SyntaxError` for compiler-invalid source, including `return` and
  `break` at module level.
