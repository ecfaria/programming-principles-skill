---
title: Composition Over Inheritance
impact: HIGH
impactDescription: Inheritance hierarchies are brittle; composition is flexible
tags: design, inheritance, flexibility
---

## Composition Over Inheritance

**Impact: HIGH (inheritance hierarchies are brittle; composition is flexible)**

It is better to compose what an object can do than extend what it is. Compose when there is a "has a" (or "uses a") relationship, inherit when "is a".

**Why it matters:**
- Less coupling between classes.
- Using inheritance, subclasses easily make assumptions, and break LSP.
- Composition increases flexibility: accommodates future requirements changes without restructuring the inheritance model.
- Avoids problems caused by relatively minor changes to an inheritance-based model including several generations of classes.

**How to apply it:**
- Identify system object behaviors in separate interfaces instead of creating a hierarchical relationship.
- Test for LSP to decide when to inherit: can you substitute the subtype everywhere the parent is used without breaking behavior?

**References:**
- [Composition over inheritance (wikipedia.org)](https://en.wikipedia.org/wiki/Composition_over_inheritance)
- [Favor Composition Over Inheritance (docs.microsoft.com)](https://docs.microsoft.com/en-us/archive/blogs/thalesc/favor-composition-over-inheritance)
