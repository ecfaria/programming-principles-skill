---
title: Optimize for Deletion
impact: HIGH
impactDescription: Code easy to delete is easy to replace, change, or fix
tags: modularity, changeability, design
---

## Optimize for Deletion

**Impact: HIGH (code easy to delete is easy to replace, change, or fix)**

Code should be optimized for change. Code that's easy to delete is easy to replace or change. Don't try to predict future changes today; instead focus on deletable and rewriteable code.

**How to apply it:**
- Apply Separation of Concerns, low coupling, and SRP — they all increase deletability.
- High modularity helps: if you can remove a module without touching others, it's optimized for deletion.
- Avoid deep entanglement between components.

**References:**
- [The art of destroying software (youtube.com)](https://www.youtube.com/watch?v=Ed94CfxgsCA)
- [Optimize for Deletion (work.stevegrossi.com)](https://work.stevegrossi.com/2016/11/04/optimize-for-deletion/)
- [Deletability (kellysutton.com)](https://kellysutton.com/2017/05/29/deletability.html)
- [Write code that is easy to delete, not easy to extend](https://programmingisterrible.com/post/139222674273/write-code-that-is-easy-to-delete-not-easy-to)
