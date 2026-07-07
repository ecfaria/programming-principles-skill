---
title: Curly's Law
impact: HIGH
impactDescription: Code that does more than one thing is harder to name, test, and reuse
tags: simplicity, cohesion, design
---

## Curly's Law

**Impact: HIGH (code that does more than one thing is harder to name, test, and reuse)**

Curly's Law is about choosing a single, clearly defined goal for any particular bit of code: **Do One Thing**.

A function, class, or module that does one thing can be named clearly, tested in isolation, and reused confidently. One that does many things can be none of these.

**How to apply it:**
- If you struggle to name a function, it probably does more than one thing.
- If a function needs a comment to explain what it does, consider splitting it.

**References:**
- [Curly's Law: Do One Thing (blog.codinghorror.com)](https://blog.codinghorror.com/curlys-law-do-one-thing/)
- [The Rule of One or Curly's Law (grsmentor.com)](https://web.archive.org/web/20260317070705/https://grsmentor.com/blog/the-rule-of-one-or-curlys-law/)
