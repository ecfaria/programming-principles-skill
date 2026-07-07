---
title: Orthogonality
impact: HIGH
impactDescription: Non-orthogonal systems have hidden side effects that cause surprising bugs
tags: design, coupling, simplicity
---

## Orthogonality

**Impact: HIGH (non-orthogonal systems have hidden side effects that cause surprising bugs)**

> "The basic idea of orthogonality is that things that are not related conceptually should not be related in the system." — [Be Orthogonal](https://www.artima.com/intv/dry3.html)

> "It is associated with simplicity; the more orthogonal the design, the fewer exceptions. This makes it easier to learn, read and write programs in a programming language. The meaning of an orthogonal feature is independent of context; the key parameters are symmetry and consistency." — [Orthogonality (wikipedia.org)](https://en.wikipedia.org/wiki/Orthogonality_(programming))

**How to apply it:**
- Changing one component should not require changes to unrelated components.
- Two features are orthogonal if using one does not affect or constrain the other.
- Strive for symmetry and consistency in API design.

**References:**
- [Orthogonality (wikipedia.org)](https://en.wikipedia.org/wiki/Orthogonality_(programming))
- [Be Orthogonal (artima.com)](https://www.artima.com/intv/dry3.html)
