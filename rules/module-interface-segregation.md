---
title: Interface Segregation Principle
impact: HIGH
impactDescription: Fat interfaces force clients to depend on methods they don't use
tags: SOLID, interfaces, coupling
---

## Interface Segregation Principle

**Impact: HIGH (fat interfaces force clients to depend on methods they don't use)**

**ISP** is the **I** in SOLID.

Reduce fat interfaces into multiple smaller and more specific client-specific interfaces. An interface should be more dependent on the code that calls it than the code that implements it.

**Why it matters:**
- Keeps a system decoupled and thus easier to refactor, change, and redeploy.

**How to apply it:**
- Avoid fat interfaces. Classes should never have to implement methods that violate the Single Responsibility Principle.
- Split interfaces along the lines of what clients actually need, not what the implementation can provide.

**References:**
- [Interface segregation principle (wikipedia.org)](https://en.wikipedia.org/wiki/Interface_segregation_principle)
