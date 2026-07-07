---
name: programming-principles
description: Use when reviewing code quality, making design decisions, discussing architecture, naming principles during refactoring, or when a principle name comes up (SOLID, KISS, DRY, YAGNI, SRP, coupling, cohesion, Law of Demeter, composition over inheritance, etc.)
---

# Programming Principles

Canonical reference for programming principles and design patterns, structured for AI agents and LLMs. Contains 31 principles across 4 categories, ordered by impact.

## When to Apply

Reference these guidelines when:
- Reviewing code for quality, design smells, or architectural issues
- Making design decisions (coupling, cohesion, inheritance vs. composition)
- A principle name comes up in discussion (SOLID, KISS, DRY, YAGNI, LSP, etc.)
- Refactoring and looking for the right abstraction
- Writing or reviewing tests

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Generic Principles | CRITICAL | `generic-` |
| 2 | Relationships Between Components | HIGH | `relationships-` |
| 3 | Module & Class Design | HIGH | `module-` |
| 4 | Testing Principles | MEDIUM | `testing-` |

## Quick Reference

### 1. Generic Principles (CRITICAL)

- `generic-kiss` — Keep it simple; complexity is the root of most bugs
- `generic-yagni` — Don't implement until it is necessary
- `generic-simplest-thing` — Do the simplest thing that could possibly work
- `generic-separation-of-concerns` — Separate sections by distinct concern
- `generic-code-for-the-maintainer` — Write code for the person who will maintain it
- `generic-avoid-premature-optimization` — Profile first, optimize second
- `generic-optimize-for-deletion` — Easy to delete = easy to change
- `generic-dry` — Every piece of knowledge in one authoritative place
- `generic-boy-scout-rule` — Leave the code cleaner than you found it

### 2. Relationships Between Components (HIGH)

- `relationships-connascence` — Vocabulary for measuring and reducing coupling
- `relationships-minimise-coupling` — Lower interdependence between modules
- `relationships-law-of-demeter` — Only talk to immediate collaborators
- `relationships-composition-over-inheritance` — Prefer "has a" over "is a"
- `relationships-orthogonality` — Unrelated things should not affect each other
- `relationships-robustness-principle` — Conservative output, liberal input
- `relationships-inversion-of-control` — Frameworks call you, you don't call them

### 3. Module & Class Design (HIGH)

- `module-maximise-cohesion` — Responsibilities within a module form a meaningful unit
- `module-liskov-substitution` — Subtypes must be substitutable for their base types (L in SOLID)
- `module-open-closed` — Open for extension, closed for modification (O in SOLID)
- `module-single-responsibility` — One reason to change (S in SOLID)
- `module-hide-implementation-details` — Expose interface, hide internals
- `module-curlys-law` — Do one thing
- `module-encapsulate-what-changes` — Put likely-to-change behavior behind an interface
- `module-interface-segregation` — Many small interfaces over one fat one (I in SOLID)
- `module-command-query-separation` — Methods either act or return data, not both
- `module-dependency-inversion` — Depend on abstractions, not concretions (D in SOLID)
- `module-solid` — S + O + L + I + D combined reference

### 4. Testing Principles (MEDIUM)

- `testing-first-principles` — Fast, Isolated, Repeatable, Self-validating, Timely
- `testing-arrange-act-assert` — Structure tests: Arrange → Act → Assert

## How to Use

Read individual rule files for full definitions, rationale, and references:

```
rules/generic-kiss.md
rules/module-single-responsibility.md
rules/relationships-law-of-demeter.md
```

Each rule file contains:
- Definition and why it matters
- How to apply it
- References and further reading

## Full Compiled Document

For all principles expanded in one document: `AGENTS.md`
