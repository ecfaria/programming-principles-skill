---
title: Boy Scout Rule
impact: MEDIUM
impactDescription: Continuous small improvements prevent technical debt accumulation
tags: refactoring, technical-debt, maintainability
---

## Boy Scout Rule

**Impact: MEDIUM (continuous small improvements prevent technical debt accumulation)**

"Leave the campground cleaner than you found it." Always leave the code cleaner than you found it.

**Why it matters:**
- When making changes to an existing codebase the code quality tends to degrade, accumulating technical debt.
- Technical debt is resisted by continuous refactoring, no matter how small.

**How to apply it:**
- With each commit, make sure it does not degrade the codebase quality.
- Any time someone sees code that isn't as clear as it should be, take the opportunity to fix it right there and then.
- Small improvements compound over time.

**References:**
- [Opportunistic Refactoring (martinfowler.com)](https://martinfowler.com/bliki/OpportunisticRefactoring.html)
