---
title: Maximise Cohesion
impact: HIGH
impactDescription: Low cohesion creates modules that are hard to understand and reuse
tags: cohesion, modularity, design
---

## Maximise Cohesion

**Impact: HIGH (low cohesion creates modules that are hard to understand and reuse)**

Cohesion of a single module or component is the degree to which its responsibilities form a meaningful unit. Higher cohesion is better.

**Why it matters:**
- Reduced module complexity.
- Increased system maintainability: logical changes in the domain affect fewer modules, and changes in one module require fewer changes in other modules.
- Increased module reusability: application developers will find the component they need more easily among the cohesive set of operations provided by the module.

**How to apply it:**
- Group related functionalities sharing a single responsibility (e.g. in a module or class).
- If you struggle to name a module, it probably has too many unrelated responsibilities.

**References:**
- [Cohesion (wikipedia.org)](https://en.wikipedia.org/wiki/Cohesion_(computer_science))
- [Coupling And Cohesion (wiki.c2.com)](http://wiki.c2.com/?CouplingAndCohesion)
