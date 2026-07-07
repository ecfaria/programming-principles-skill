---
title: Open/Closed Principle
impact: HIGH
impactDescription: Modifying existing code to add behavior risks introducing bugs
tags: SOLID, extensibility, design
---

## Open/Closed Principle

**Impact: HIGH (modifying existing code to add behavior risks introducing bugs)**

**Open/Closed** is the **O** in SOLID.

Software entities (e.g. classes) should be **open for extension, but closed for modification**. Such an entity can allow its behavior to be modified without altering its source code.

**Why it matters:**
- Improves maintainability and stability by minimizing changes to existing, tested code.

**How to apply it:**
- Write classes that can be extended (as opposed to classes that can be modified).
- Expose only the moving parts that need to change; hide everything else.
- Use abstractions (interfaces, abstract classes) so new behavior can be added by implementing them, not by editing existing implementations.

**References:**
- [Open Closed Principle (wikipedia.org)](https://en.wikipedia.org/wiki/Open/closed_principle)
- [The Open Closed Principle (blog.cleancoder.com)](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html)
