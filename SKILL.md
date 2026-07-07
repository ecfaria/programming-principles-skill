---
name: programming-principles
description: Use when reviewing code quality, making design decisions, discussing architecture, naming principles during refactoring, when a principle name comes up (SOLID, KISS, DRY, YAGNI, SRP, coupling, cohesion, etc.), or when reviewing an implementation plan produced by the writing-plans skill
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
- Reviewing an implementation plan (e.g. produced by the writing-plans skill) to check if proposed architecture, scope, and task design follow best practices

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

## Plan Review Checklist

Use this when reviewing an implementation plan (e.g. from the writing-plans skill) to check if the proposed design follows best practices before any code is written. Plans describe proposed code — all principles apply.

### Generic Principles

| Principle | Plan-level question |
|-----------|---------------------|
| KISS | Is the proposed architecture the simplest that could work, or is it over-engineered? |
| YAGNI | Does the plan implement anything not explicitly required right now? |
| Do The Simplest Thing | Is the chosen approach the simplest viable one, or are there simpler alternatives not considered? |
| Separation of Concerns | Does each proposed component/task address a single concern, or are multiple concerns mixed? |
| Code For The Maintainer | Is the proposed naming, structure, and documentation clear to someone with no context? |
| Avoid Premature Optimization | Does the plan include caching, indexing, or performance work without a proven bottleneck? |
| Optimize for Deletion | Is the design modular enough that a component could be removed without cascading changes? |
| DRY | Is any logic, data structure, or behaviour duplicated across tasks or proposed files? |
| Boy Scout Rule | If the plan touches existing code, does it account for cleaning up tech debt in those areas? |

### Relationships Between Components

| Principle | Plan-level question |
|-----------|---------------------|
| Connascence | Does the proposed design create unnecessary connascence (components that must change together for unrelated reasons)? |
| Minimise Coupling | Are proposed components tightly coupled in ways that will make future changes expensive? |
| Law of Demeter | Does any proposed method or component reach through intermediaries to get what it needs? |
| Composition Over Inheritance | Does the plan propose inheritance hierarchies where composition would be simpler and more flexible? |
| Orthogonality | Are proposed components independent — does a change to one imply a change to another that's conceptually unrelated? |
| Robustness Principle | If the plan involves inter-service or cross-boundary communication, does it account for tolerant input handling? |
| Inversion of Control | Does the plan wire components to concrete implementations where abstractions/interfaces would reduce coupling? |

### Module & Class Design

| Principle | Plan-level question |
|-----------|---------------------|
| Maximise Cohesion | Are related responsibilities grouped together in the proposed structure, or scattered across components? |
| Liskov Substitution | If the plan proposes subtypes or implementations, can they be substituted for their base type without breaking behaviour? |
| Open/Closed | Is the proposed design open to extension without modifying existing components? |
| Single Responsibility | Does each proposed class/module have exactly one reason to change? |
| Hide Implementation Details | Does the plan expose internals that should be private behind an interface? |
| Curly's Law | Does each proposed function/class do one thing? |
| Encapsulate What Changes | Does the plan identify the most likely change-points and hide them behind interfaces? |
| Interface Segregation | Are proposed interfaces focused, or do they force implementors to depend on methods they won't use? |
| Command Query Separation | Do any proposed methods both perform an action and return data? |
| Dependency Inversion | Does the plan depend on concretions where depending on abstractions would be more appropriate? |

### Testing

| Principle | Plan-level question |
|-----------|---------------------|
| FIRST | Does the plan's test strategy produce tests that will be Fast, Isolated, Repeatable, Self-validating, and Timely? |
| Arrange-Act-Assert | Does the proposed test structure follow a clear Arrange → Act → Assert pattern? |

## Full Compiled Document

For all principles expanded in one document: `AGENTS.md`
