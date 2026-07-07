---
title: Connascence
impact: HIGH
impactDescription: Gives developers a shared vocabulary for discussing coupling
tags: coupling, design, quality-metrics
---

## Connascence

**Impact: HIGH (gives developers a shared vocabulary for discussing coupling)**

Connascence is a software quality metric that describes different levels and dimensions of coupling. Two components are connascent if a change in one would require a change in the other as well. Lower connascence means higher code quality.

**Why it matters:**
- Reducing connascence will reduce the cost of change for a software system.
- It gives developers a vocabulary to talk about different types of coupling precisely.

**How to apply it:**
- Each instance of connascence is evaluated on 3 axes: **strength**, **degree**, and **locality**.
- Strength: static connascence (name, type, meaning) is preferable to dynamic (execution order, timing, value).
- Degree: fewer connected elements = lower connascence.
- Locality: connascence within a module is less harmful than across module boundaries.

**References:**
- [Connascence (connascence.io)](https://connascence.io)
- [Connascence (wikipedia.org)](https://en.wikipedia.org/wiki/Connascence)
