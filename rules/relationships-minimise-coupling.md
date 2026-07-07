---
title: Minimise Coupling
impact: CRITICAL
impactDescription: High coupling causes ripple effects and makes code hard to change safely
tags: coupling, modularity, design
---

## Minimise Coupling

**Impact: CRITICAL (high coupling causes ripple effects and makes code hard to change safely)**

Coupling between modules or components is their degree of mutual interdependence; lower coupling is better. Coupling is the probability that code unit "B" will "break" after an unknown change to code unit "A".

**Why it matters:**
- A change in one module usually forces a ripple effect of changes in other modules.
- Assembly of modules might require more effort and/or time due to the increased inter-module dependency.
- A particular module might be harder to reuse and/or test because dependent modules must be included.
- Developers might be afraid to change code because they aren't sure what might be affected.

**How to apply it:**
- Eliminate, minimise, and reduce complexity of necessary relationships.
- By hiding implementation details, coupling is reduced.
- Apply the Law of Demeter.
- Depend on abstractions, not concretions.

**References:**
- [Coupling (wikipedia.org)](https://en.wikipedia.org/wiki/Coupling_(computer_programming))
- [Coupling And Cohesion (wiki.c2.com)](http://wiki.c2.com/?CouplingAndCohesion)
