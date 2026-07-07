---
title: Separation of Concerns
impact: CRITICAL
impactDescription: Entangled concerns make changes expensive and error-prone
tags: modularity, maintainability, design
---

## Separation of Concerns

**Impact: CRITICAL (entangled concerns make changes expensive and error-prone)**

Separation of concerns is a design principle for separating a computer program into distinct sections, such that each section addresses a separate concern. For example, the business logic and the user interface of an application are separate concerns. Changing the user interface should not require changes to the business logic and vice versa.

> "It is what I sometimes have called 'the separation of concerns', which, even if not perfectly possible, is yet the only available technique for effective ordering of one's thoughts, that I know of." — Edsger W. Dijkstra (1974)

**Why it matters:**
- Simplifies development and maintenance of software applications.
- When concerns are well-separated, individual sections can be reused, as well as developed and updated independently.

**How to apply it:**
- Break program functionality into separate modules that overlap as little as possible.
- A useful test: can I change this concern without touching any other?

**References:**
- [Separation of Concerns (wikipedia.org)](https://en.wikipedia.org/wiki/Separation_of_concerns)
