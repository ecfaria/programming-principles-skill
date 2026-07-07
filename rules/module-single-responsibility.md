---
title: Single Responsibility Principle
impact: CRITICAL
impactDescription: Multiple responsibilities in one class mean multiple reasons to change it and break it
tags: SOLID, cohesion, design
---

## Single Responsibility Principle

**Impact: CRITICAL (multiple responsibilities in one class mean multiple reasons to change it and break it)**

**SRP** is the **S** in SOLID.

A class should never have more than one reason to change. Every class should have a single responsibility, and that responsibility should be entirely encapsulated by the class. Responsibility can be defined as a reason to change.

**Why it matters:**
- Maintainability: changes should be necessary only in one module or class.
- A class doing too much will be changed by unrelated teams for unrelated reasons, increasing the risk of regressions.

**How to apply it:**
- Apply Curly's Law: do one thing.
- A useful test: can you describe what this class does without using the word "and"?

**References:**
- [Single responsibility principle (wikipedia.org)](https://en.wikipedia.org/wiki/Single_responsibility_principle)
