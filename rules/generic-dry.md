---
title: Keep Things DRY
impact: CRITICAL
impactDescription: Duplication leads to maintenance nightmares and logical contradictions
tags: duplication, abstraction, maintainability
---

## Keep Things DRY

**Impact: CRITICAL (duplication leads to maintenance nightmares and logical contradictions)**

**Don't Repeat Yourself**: Every piece of knowledge must have a single, unambiguous, authoritative representation within a system.

Each significant piece of functionality in a program should be implemented in just one place in the source code. Where similar functions are carried out by distinct pieces of code, it is generally beneficial to combine them into one by abstracting out the varying parts.

**Why it matters:**
- Duplication (inadvertent or purposeful) can lead to maintenance nightmares, poor factoring, and logical contradictions.
- A modification of any single element of a system does not require a change in other logically unrelated elements.
- Elements that are logically related all change predictably and uniformly, and are thus kept in sync.

**How to apply it:**
- Put business rules, long expressions, if statements, math formulas, metadata, etc. in only one place.
- Identify the single, definitive source of every piece of knowledge used in your system.
- Apply the [Rule of three](https://en.wikipedia.org/wiki/Rule_of_three_(computer_programming)): don't abstract until you see duplication three times.

**Related concepts:**
- A violation of DRY is [WET](http://thedailywtf.com/articles/The-WET-Cart) (Write Everything Twice)
- [Once And Only Once (wiki.c2.com)](http://wiki.c2.com/?OnceAndOnlyOnce) is a subset of DRY
- [Single Source of Truth (wikipedia.org)](https://en.wikipedia.org/wiki/Single_Source_of_Truth)

**References:**
- [Dont Repeat Yourself (wiki.c2.com)](http://wiki.c2.com/?DontRepeatYourself)
- [Don't repeat yourself (wikipedia.org)](https://en.wikipedia.org/wiki/Don't_repeat_yourself)
- [DRY Principle: Its Benefit and Cost with Examples (thevaluable.dev)](https://thevaluable.dev/dry-principle-cost-benefit-example/)
- [Be careful with the code metric "duplicated lines" (rachelcarmena.github.io)](https://rachelcarmena.github.io/2018/02/27/duplication-you-are-welcome.html)
