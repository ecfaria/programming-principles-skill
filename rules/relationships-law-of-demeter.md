---
title: Law of Demeter
impact: HIGH
impactDescription: Talking to strangers tightens coupling and leaks implementation details
tags: coupling, encapsulation, design
---

## Law of Demeter

**Impact: HIGH (talking to strangers tightens coupling and leaks implementation details)**

Don't talk to strangers. A method should only interact with its immediate collaborators.

**Why it matters:**
- Chaining through intermediate objects tightens coupling to their internal structure.
- It reveals too much implementation detail across boundaries.

**The rule — a method of an object may only call methods of:**
1. The object itself.
2. An argument of the method.
3. Any object created within the method.
4. Any direct properties/fields of the object.

**Violation example:**
```
user.getAccount().getSettings().getNotifications().isEnabled()
```
Each `.get...()` reaches through a stranger. A restructuring of `Account`, `Settings`, or `Notifications` breaks the caller.

**Fix:** push the query down — `user.isNotificationsEnabled()`.

**References:**
- [Law of Demeter (wikipedia.org)](https://en.wikipedia.org/wiki/Law_of_Demeter)
- [The Law of Demeter Is Not A Dot Counting Exercise (haacked.com)](https://haacked.com/archive/2009/07/14/law-of-demeter-dot-counting.aspx/)
