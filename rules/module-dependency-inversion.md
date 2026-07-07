---
title: Dependency Inversion Principle
impact: HIGH
impactDescription: Depending on concretions ties high-level logic to low-level details
tags: SOLID, abstractions, testability
---

## Dependency Inversion Principle

**Impact: HIGH (depending on concretions ties high-level logic to low-level details)**

**DIP** is the **D** in SOLID.

Dependency Inversion is the strategy of depending upon interfaces or abstract functions and classes rather than upon concrete functions and classes. When components have dependencies, we don't directly inject a component's dependency into another — we use a level of abstraction between them.

**Why it matters:**
- Decoupling high-level modules from low-level modules makes high-level modules more reusable and maintainable.
- Facilitates unit testing by allowing the use of mock objects.
- Allows adding new implementations without changing existing code.
- Concrete classes change frequently; abstractions change much less.

**How to apply it:**
- Define interfaces to capture behavior and use them to define the dependencies of a class.
- Depend on abstractions, not on concretions.
- Use patterns like Factory, Service Locator, and Dependency Injection.

**References:**
- [Dependency inversion principle (wikipedia.org)](https://en.wikipedia.org/wiki/Dependency_inversion_principle)
- [SOLID — Dependency Inversion Principle](https://medium.com/@inzuael/solid-dependency-inversion-principle-part-5-f5bec43ab22e)
- [System Design: Dependency Inversion Principle](https://www.baeldung.com/cs/dip)
