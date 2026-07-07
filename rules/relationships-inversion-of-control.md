---
title: Inversion of Control
impact: HIGH
impactDescription: IoC decouples modules and makes systems extensible without modification
tags: design, decoupling, extensibility
---

## Inversion of Control

**Impact: HIGH (IoC decouples modules and makes systems extensible without modification)**

IoC inverts the flow of control. Also known as the Hollywood Principle: "Don't call us, we'll call you." A design principle in which custom-written portions of a computer program receive the flow of control from a generic framework. Reusable code and problem-specific code are developed independently even though they operate together.

**Why it matters:**
- Increases modularity and makes programs extensible.
- Decouples the execution of a task from its implementation.
- Frees modules from assumptions about other systems — they rely on contracts instead.
- Prevents side effects when replacing a module.

**How to apply it:**
- Using Factory pattern
- Using Service Locator pattern
- Using Dependency Injection
- Using Template Method pattern
- Using Strategy pattern

**References:**
- [Inversion of Control (wikipedia.org)](https://en.wikipedia.org/wiki/Inversion_of_control)
- [Inversion of Control Containers and the Dependency Injection pattern (martinfowler.com)](https://www.martinfowler.com/articles/injection.html)
