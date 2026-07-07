---
title: Arrange, Act, Assert
impact: MEDIUM
impactDescription: Unstructured tests are hard to read and debug
tags: testing, structure, readability
---

## Arrange, Act, Assert

**Impact: MEDIUM (unstructured tests are hard to read and debug)**

The 3A's are a pattern to arrange and format code in unit tests:

1. **Arrange** — Set up all necessary preconditions and inputs.
2. **Act** — Execute the object or method under test.
3. **Assert** — Verify that the expected results have occurred.

**Why it matters:**
- Makes the purpose of each test immediately clear.
- A consistent structure reduces cognitive load when reading or debugging tests.
- Easy to spot when a test is doing too much (multiple Act phases = multiple tests).

**Example structure:**
```
// Arrange
const user = createUser({ role: 'admin' })

// Act
const result = canDeletePost(user, post)

// Assert
expect(result).toBe(true)
```

**References:**
- [Arrange Act Assert (wiki.c2.com)](https://wiki.c2.com/?ArrangeActAssert)
- [3A - Arrange, Act, Assert (xp123.com)](https://xp123.com/articles/3a-arrange-act-assert/)
