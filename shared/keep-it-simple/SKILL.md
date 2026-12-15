---
name: keep-it-simple
description: "Check implementation code and tests for needless complexity and redundant coverage when changing or reviewing them."
---

# Keep It Simple

- Inspect the diff or requested audit area. Trace affected contracts, callers, dependencies, data flow, and tests only until you can judge impact.
- Reuse a fitting primitive. Justify new moving parts by current behavior, risk, or clarity. Merge only equivalent behavior; remove only replaced or demonstrably dead code. Optimize only for credible cost; require evidence before replacing an algorithm.
- Preserve behavior unless authorized to change it, including validation, security, concurrency, error handling, observability, and compatibility.
- Test distinct observable outcomes, not permutations. For changed error handling, cover the failure before and after any fallback, retry, or side effect when callers can tell the difference. Assert the error or effect that must be preserved, not just that something failed. Keep needed coverage when consolidating tests.
- Review, audit, and report-only requests are read-only. When edits are authorized, simplify only changed or directly affected author-maintained code and tests; skip unrelated cleanup, formatting, comments, and configuration.
- Run relevant normal repository checks before reporting edits complete; never change or weaken them.
