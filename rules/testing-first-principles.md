---
title: FIRST Principles of Testing
impact: HIGH
impactDescription: Tests that violate FIRST are slow, fragile, or misleading
tags: testing, quality, reliability
---

## FIRST Principles of Testing

**Impact: HIGH (tests that violate FIRST are slow, fragile, or misleading)**

The FIRST testing principles mean that tests should be:

| Letter | Property | Meaning |
|--------|----------|---------|
| **F** | Fast | Tests should run quickly so developers run them often. |
| **I** | Isolated | Tests should not depend on each other or on external state. |
| **R** | Repeatable | Tests should produce the same result in any environment. |
| **S** | Self-validating | Tests should have a boolean output: pass or fail. No manual inspection. |
| **T** | Timely | Tests should be written at the right time — ideally before the code (TDD). |

**How to apply it:**
- If a test is slow, find what it's waiting on and mock or eliminate it.
- If a test order matters, you have a shared state problem — isolate each test.
- If a test fails on CI but passes locally, you have an environment dependency.

**References:**
- [F.I.R.S.T. (agileinaflash.blogspot.com)](https://agileinaflash.blogspot.com/2009/02/first.html)
