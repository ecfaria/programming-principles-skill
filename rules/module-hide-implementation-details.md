---
title: Hide Implementation Details
impact: HIGH
impactDescription: Exposed internals force callers to change when internals change
tags: encapsulation, coupling, interfaces
---

## Hide Implementation Details

**Impact: HIGH (exposed internals force callers to change when internals change)**

A software module hides information (i.e. implementation details) by providing an interface, and does not leak any unnecessary information.

**Why it matters:**
- When the implementation changes, the interface clients are using does not have to change.

**How to apply it:**
- Minimize accessibility of classes and members (prefer private/protected over public).
- Don't expose member data in public.
- Avoid putting private implementation details into a class's interface.
- Decrease coupling to hide more implementation details.

**References:**
- [Information hiding (wikipedia.org)](https://en.wikipedia.org/wiki/Information_hiding)
