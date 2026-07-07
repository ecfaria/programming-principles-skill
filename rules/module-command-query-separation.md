---
title: Command Query Separation
impact: MEDIUM
impactDescription: Methods that both act and return data are harder to reason about and compose
tags: design, predictability, API-design
---

## Command Query Separation

**Impact: MEDIUM (methods that both act and return data are harder to reason about and compose)**

Each method should be either a **command** that performs an action, or a **query** that returns data to the caller — but not both. Asking a question should not modify the answer.

**Why it matters:**
- Query methods can be used anywhere and in any order since they do not mutate the state.
- Commands require care; mixing the two makes code harder to reason about.

**How to apply it:**
- Implement each method as either a query or a command.
- Apply naming conventions that make it clear which is which (e.g. `getUser()` vs `deleteUser()`).

**References:**
- [Command Query Separation (wikipedia.org)](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation)
- [Command Query Separation (martinfowler.com)](https://martinfowler.com/bliki/CommandQuerySeparation.html)
