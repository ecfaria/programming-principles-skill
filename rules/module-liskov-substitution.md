---
title: Liskov Substitution Principle
impact: HIGH
impactDescription: Violated LSP causes unexpected failures when substituting subtypes
tags: SOLID, inheritance, correctness
---

## Liskov Substitution Principle

**Impact: HIGH (violated LSP causes unexpected failures when substituting subtypes)**

**LSP** is the **L** in SOLID.

> "Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program."

The LSP is all about expected behavior of objects: a subtype must honor all the contracts (preconditions, postconditions, invariants) of its parent type.

**Violation example:** A `Square` that extends `Rectangle` and overrides `setWidth`/`setHeight` to keep them equal breaks any code that relies on setting width and height independently — a valid assumption for `Rectangle`.

**How to apply it:**
- Before using inheritance, ask: can I truly substitute the subtype everywhere the parent is used?
- If the answer is no, prefer composition over inheritance.

**References:**
- [Liskov substitution principle (wikipedia.org)](https://en.wikipedia.org/wiki/Liskov_substitution_principle)
- [The Liskov Substitution Principle Explained (reflectoring.io)](https://reflectoring.io/lsp-explained/)
