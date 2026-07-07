---
title: Encapsulate What Changes
impact: HIGH
impactDescription: Unencapsulated change points ripple modifications throughout the codebase
tags: encapsulation, design, changeability
---

## Encapsulate What Changes

**Impact: HIGH (unencapsulated change points ripple modifications throughout the codebase)**

A good design identifies the hotspots that are most likely to change and encapsulates them behind an interface. When an anticipated change then occurs, the modifications are kept local.

**Why it matters:**
- To minimize required modifications when a change occurs.

**How to apply it:**
- Encapsulate the concept that varies behind an interface.
- Possibly separate the varying concept into its own module.
- Ask: what in this design is most likely to change? Then make sure it's behind an abstraction.

**References:**
- [Encapsulate the Concept that Varies (principles-wiki.net)](http://principles-wiki.net/principles:encapsulate_the_concept_that_varies)
- [Information hiding (wikipedia.org)](https://en.wikipedia.org/wiki/Information_hiding)
