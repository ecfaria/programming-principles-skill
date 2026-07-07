# Programming Principles

**Version 1.0.0**
webpro (Lars Kappert)
2025

> **Note:**
> This document is for agents and LLMs to reference when reviewing, generating, or
> refactoring code. It provides canonical definitions and rationale for programming
> principles and design patterns.

---

## Abstract

Categorized overview of programming principles and design patterns, structured for AI agents and LLMs. Contains 31 principles across 4 categories, ordered by impact from critical (foundational principles) to incremental (testing patterns). Each principle includes a definition, rationale, application guidance, and references.

Source: https://github.com/webpro/programming-principles

---

## When to Use

Reference these guidelines when:
- Reviewing code for quality, design smells, or architectural issues
- Making design decisions (coupling, cohesion, inheritance vs. composition)
- A principle name comes up in discussion (SOLID, KISS, DRY, YAGNI, LSP, etc.)
- Refactoring and looking for the right abstraction
- Writing or reviewing tests
- Reviewing an implementation plan (e.g. produced by the writing-plans skill) to check if proposed architecture, scope, and task design follow best practices

---

## Table of Contents

1. [Generic Principles](#1-generic-principles) — **CRITICAL**
   - 1.1 [KISS](#11-kiss)
   - 1.2 [YAGNI](#12-yagni)
   - 1.3 [Do The Simplest Thing That Could Possibly Work](#13-do-the-simplest-thing-that-could-possibly-work)
   - 1.4 [Separation of Concerns](#14-separation-of-concerns)
   - 1.5 [Code For The Maintainer](#15-code-for-the-maintainer)
   - 1.6 [Avoid Premature Optimization](#16-avoid-premature-optimization)
   - 1.7 [Optimize for Deletion](#17-optimize-for-deletion)
   - 1.8 [Keep Things DRY](#18-keep-things-dry)
   - 1.9 [Boy Scout Rule](#19-boy-scout-rule)
2. [Relationships Between Components](#2-relationships-between-components) — **HIGH**
   - 2.1 [Connascence](#21-connascence)
   - 2.2 [Minimise Coupling](#22-minimise-coupling)
   - 2.3 [Law of Demeter](#23-law-of-demeter)
   - 2.4 [Composition Over Inheritance](#24-composition-over-inheritance)
   - 2.5 [Orthogonality](#25-orthogonality)
   - 2.6 [Robustness Principle](#26-robustness-principle)
   - 2.7 [Inversion of Control](#27-inversion-of-control)
3. [Module & Class Design](#3-module--class-design) — **HIGH**
   - 3.1 [Maximise Cohesion](#31-maximise-cohesion)
   - 3.2 [Liskov Substitution Principle](#32-liskov-substitution-principle)
   - 3.3 [Open/Closed Principle](#33-openclosed-principle)
   - 3.4 [Single Responsibility Principle](#34-single-responsibility-principle)
   - 3.5 [Hide Implementation Details](#35-hide-implementation-details)
   - 3.6 [Curly's Law](#36-curlys-law)
   - 3.7 [Encapsulate What Changes](#37-encapsulate-what-changes)
   - 3.8 [Interface Segregation Principle](#38-interface-segregation-principle)
   - 3.9 [Command Query Separation](#39-command-query-separation)
   - 3.10 [Dependency Inversion Principle](#310-dependency-inversion-principle)
   - 3.11 [SOLID](#311-solid)
4. [Testing Principles](#4-testing-principles) — **MEDIUM**
   - 4.1 [FIRST Principles of Testing](#41-first-principles-of-testing)
   - 4.2 [Arrange, Act, Assert](#42-arrange-act-assert)

---

## 1. Generic Principles

**Impact: CRITICAL**

Foundational principles every programmer should internalize. Higher-ranked principles usually beat lower-ranked ones. Trade-offs between conflicting principles are always context-dependent.

### 1.1 KISS

**Impact: CRITICAL (complexity is the root cause of most bugs and maintenance costs)**

**Keep It Simple, Stupid**: most systems work and are understood better if they are kept simple rather than made complex.

**Why it matters:**
- Less code takes less time to write, has less bugs, and is easier to modify.
- Simplicity is the ultimate sophistication.
- It seems that perfection is reached not when there is nothing left to add, but when there is nothing left to take away.

**How to apply it:**
- Before adding complexity, ask: is this necessary right now?
- Prefer the obvious solution over the clever one.
- Measure complexity by how long it takes a new reader to understand the code.

**References:**
- [KISS principle (wikipedia.org)](https://en.wikipedia.org/wiki/KISS_principle)
- [Keep It Simple Stupid (KISS) (principles-wiki.net)](http://principles-wiki.net/principles:keep_it_simple_stupid)
- [Cognitive Load is what matters (github.com)](https://github.com/zakirullin/cognitive-load)
- [Simplicity is An Advantage but Sadly Complexity Sells Better (eugeneyan.com)](https://eugeneyan.com/writing/simplicity/)
- [What Makes Code Hard To Read: Visual Patterns of Complexity (seeinglogic.com)](https://seeinglogic.com/posts/visual-readability-patterns/)

---

### 1.2 YAGNI

**Impact: CRITICAL (speculative features waste time and inflate codebases)**

**You Aren't Gonna Need It**: don't implement something until it is necessary.

**Why it matters:**
- Any work that's only used for a feature that's needed tomorrow means losing effort from features that need to be done for the current iteration.
- It leads to code bloat; the software becomes larger and more complicated.

**How to apply it:**
- Always implement things when you actually need them, never when you just foresee that you need them.
- When tempted to add "future-proofing," ask: is there a real requirement for this today?

**References:**
- [You Arent Gonna Need It (wiki.c2.com)](http://c2.com/xp/YouArentGonnaNeedIt.html)
- [You're NOT gonna need it! (ronjeffries.com)](https://ronjeffries.com/xprog/articles/practices/pracnotneed/)
- [You aren't gonna need it (wikipedia.org)](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)

---

### 1.3 Do The Simplest Thing That Could Possibly Work

**Impact: HIGH (keeps progress focused on the real problem)**

Real progress against the real problem is maximized if we just work on what the problem really is.

**How to apply it:**
- Ask yourself: "What is the simplest thing that could possibly work?"
- Implement that, then iterate if needed — don't pre-optimize for problems you haven't encountered.

**References:**
- [Do The Simplest Thing That Could Possibly Work (wiki.c2.com)](http://c2.com/xp/DoTheSimplestThingThatCouldPossiblyWork.html)

---

### 1.4 Separation of Concerns

**Impact: CRITICAL (entangled concerns make changes expensive and error-prone)**

Separation of concerns is a design principle for separating a computer program into distinct sections, such that each section addresses a separate concern. For example, the business logic and the user interface of an application are separate concerns. Changing the user interface should not require changes to the business logic and vice versa.

> "It is what I sometimes have called 'the separation of concerns', which, even if not perfectly possible, is yet the only available technique for effective ordering of one's thoughts, that I know of." — Edsger W. Dijkstra (1974)

**Why it matters:**
- Simplifies development and maintenance of software applications.
- When concerns are well-separated, individual sections can be reused, as well as developed and updated independently.

**How to apply it:**
- Break program functionality into separate modules that overlap as little as possible.
- A useful test: can I change this concern without touching any other?

**References:**
- [Separation of Concerns (wikipedia.org)](https://en.wikipedia.org/wiki/Separation_of_concerns)

---

### 1.5 Code For The Maintainer

**Impact: HIGH (maintenance is the most expensive phase of any project)**

Maintenance is by far the most expensive phase of any project. Write code for the person who will maintain it — which is often you, six months from now.

**How to apply it:**
- *Be* the maintainer. Read your own code as if you've never seen it.
- Always code as if the person who ends up maintaining your code is a violent psychopath who knows where you live.
- Always code and comment in such a way that if someone a few notches junior picks up the code, they will take pleasure in reading and learning from it.
- Use the [Principle of Least Astonishment](https://en.wikipedia.org/wiki/Principle_of_least_astonishment): code should do what a reasonable person would expect.

**References:**
- [Code For The Maintainer (wiki.c2.com)](http://wiki.c2.com/?CodeForTheMaintainer)
- [The Noble Art of Maintenance Programming (blog.codinghorror.com)](https://blog.codinghorror.com/the-noble-art-of-maintenance-programming/)

---

### 1.6 Avoid Premature Optimization

**Impact: HIGH (optimizing before profiling wastes time and degrades maintainability)**

> "Programmers waste enormous amounts of time thinking about, or worrying about, the speed of non-critical parts of their programs, and these attempts at efficiency actually have a strong negative impact when debugging and maintenance are considered. We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil. Yet we should not pass up our opportunities in that critical 3%." — Donald Knuth

**Why it matters:**
- It is unknown upfront where the bottlenecks will be.
- After optimization, it might be harder to read and thus maintain.

**How to apply it:**
- Make It Work → Make It Right → Make It Fast.
- Don't optimize until you need to, and only after profiling reveals an actual bottleneck.

**References:**
- [Program optimization (wikipedia.org)](https://en.wikipedia.org/wiki/Program_optimization)
- [Premature Optimization (wiki.c2.com)](http://wiki.c2.com/?PrematureOptimization)
- [Make It Work Make It Right Make It Fast (wiki.c2.com)](http://wiki.c2.com/?MakeItWorkMakeItRightMakeItFast)

---

### 1.7 Optimize for Deletion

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

---

### 1.8 Keep Things DRY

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

---

### 1.9 Boy Scout Rule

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

---

## 2. Relationships Between Components

**Impact: HIGH**

Principles governing how modules, classes, and components relate to and depend on each other.

### 2.1 Connascence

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

---

### 2.2 Minimise Coupling

**Impact: CRITICAL (high coupling causes ripple effects and makes code hard to change safely)**

Coupling between modules or components is their degree of mutual interdependence; lower coupling is better. Coupling is the probability that code unit "B" will "break" after an unknown change to code unit "A".

**Why it matters:**
- A change in one module usually forces a ripple effect of changes in other modules.
- Assembly of modules might require more effort and/or time due to the increased inter-module dependency.
- A particular module might be harder to reuse and/or test because dependent modules must be included.
- Developers might be afraid to change code because they aren't sure what might be affected.

**How to apply it:**
- Eliminate, minimise, and reduce complexity of necessary relationships.
- By hiding implementation details, coupling is reduced.
- Apply the Law of Demeter.
- Depend on abstractions, not concretions.

**References:**
- [Coupling (wikipedia.org)](https://en.wikipedia.org/wiki/Coupling_(computer_programming))
- [Coupling And Cohesion (wiki.c2.com)](http://wiki.c2.com/?CouplingAndCohesion)

---

### 2.3 Law of Demeter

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

---

### 2.4 Composition Over Inheritance

**Impact: HIGH (inheritance hierarchies are brittle; composition is flexible)**

It is better to compose what an object can do than extend what it is. Compose when there is a "has a" (or "uses a") relationship, inherit when "is a".

**Why it matters:**
- Less coupling between classes.
- Using inheritance, subclasses easily make assumptions, and break LSP.
- Composition increases flexibility: accommodates future requirements changes without restructuring the inheritance model.
- Avoids problems caused by relatively minor changes to an inheritance-based model including several generations of classes.

**How to apply it:**
- Identify system object behaviors in separate interfaces instead of creating a hierarchical relationship.
- Test for LSP to decide when to inherit: can you substitute the subtype everywhere the parent is used without breaking behavior?

**References:**
- [Composition over inheritance (wikipedia.org)](https://en.wikipedia.org/wiki/Composition_over_inheritance)
- [Favor Composition Over Inheritance (docs.microsoft.com)](https://docs.microsoft.com/en-us/archive/blogs/thalesc/favor-composition-over-inheritance)

---

### 2.5 Orthogonality

**Impact: HIGH (non-orthogonal systems have hidden side effects that cause surprising bugs)**

> "The basic idea of orthogonality is that things that are not related conceptually should not be related in the system." — [Be Orthogonal](https://www.artima.com/intv/dry3.html)

> "It is associated with simplicity; the more orthogonal the design, the fewer exceptions. This makes it easier to learn, read and write programs in a programming language. The meaning of an orthogonal feature is independent of context; the key parameters are symmetry and consistency." — [Orthogonality (wikipedia.org)](https://en.wikipedia.org/wiki/Orthogonality_(programming))

**How to apply it:**
- Changing one component should not require changes to unrelated components.
- Two features are orthogonal if using one does not affect or constrain the other.
- Strive for symmetry and consistency in API design.

**References:**
- [Orthogonality (wikipedia.org)](https://en.wikipedia.org/wiki/Orthogonality_(programming))
- [Be Orthogonal (artima.com)](https://www.artima.com/intv/dry3.html)

---

### 2.6 Robustness Principle

**Impact: MEDIUM (strict output, tolerant input allows interfaces to evolve without breaking clients)**

> "Be conservative in what you do, be liberal in what you accept from others."

Collaborating services depend on each other's interfaces. Often the interfaces need to evolve, causing the other end to receive unspecified data. A naive implementation refuses to collaborate if the received data does not strictly follow the specification. A more sophisticated implementation will still work, ignoring the data it does not recognize.

**Why it matters:**
- Ensures that a provider can make changes to support new demands, while causing minimal breakage to their existing clients.

**How to apply it:**
- Code that sends commands or data to other programs or machines should conform completely to the specifications.
- Code that receives input should accept non-conformant input as long as the meaning is clear.

**References:**
- [Robustness Principle (wikipedia.org)](https://en.wikipedia.org/wiki/Robustness_principle)
- [Tolerant Reader (martinfowler.com)](https://martinfowler.com/bliki/TolerantReader.html)

---

### 2.7 Inversion of Control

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

---

## 3. Module & Class Design

**Impact: HIGH**

Principles for designing the internals of modules, classes, components, and entities.

### 3.1 Maximise Cohesion

**Impact: HIGH (low cohesion creates modules that are hard to understand and reuse)**

Cohesion of a single module or component is the degree to which its responsibilities form a meaningful unit. Higher cohesion is better.

**Why it matters:**
- Reduced module complexity.
- Increased system maintainability: logical changes in the domain affect fewer modules, and changes in one module require fewer changes in other modules.
- Increased module reusability: application developers will find the component they need more easily among the cohesive set of operations provided by the module.

**How to apply it:**
- Group related functionalities sharing a single responsibility (e.g. in a module or class).
- If you struggle to name a module, it probably has too many unrelated responsibilities.

**References:**
- [Cohesion (wikipedia.org)](https://en.wikipedia.org/wiki/Cohesion_(computer_science))
- [Coupling And Cohesion (wiki.c2.com)](http://wiki.c2.com/?CouplingAndCohesion)

---

### 3.2 Liskov Substitution Principle

**Impact: HIGH (violated LSP causes unexpected failures when substituting subtypes)**

**LSP** is the **L** in SOLID.

> "Objects in a program should be replaceable with instances of their subtypes without altering the correctness of that program."

The LSP is all about expected behavior of objects: a subtype must honor all the contracts (preconditions, postconditions, invariants) of its parent type.

**Violation example:** A `Square` that extends `Rectangle` and overrides `setWidth`/`setHeight` to keep them equal breaks any code that relies on setting width and height independently — a valid assumption for `Rectangle`.

**How to apply it:**
- Before using inheritance, ask: can I truly substitute the subtype everywhere the parent is used?
- If the answer is no, prefer composition over inheritance.

**References:**
- [Liskov substitution principle (wikipedia.org)](https://en.wikipedia.org/wiki/Liskov_substitution_principle)
- [The Liskov Substitution Principle Explained (reflectoring.io)](https://reflectoring.io/lsp-explained/)

---

### 3.3 Open/Closed Principle

**Impact: HIGH (modifying existing code to add behavior risks introducing bugs)**

**Open/Closed** is the **O** in SOLID.

Software entities (e.g. classes) should be **open for extension, but closed for modification**. Such an entity can allow its behavior to be modified without altering its source code.

**Why it matters:**
- Improves maintainability and stability by minimizing changes to existing, tested code.

**How to apply it:**
- Write classes that can be extended (as opposed to classes that can be modified).
- Expose only the moving parts that need to change; hide everything else.
- Use abstractions (interfaces, abstract classes) so new behavior can be added by implementing them, not by editing existing implementations.

**References:**
- [Open Closed Principle (wikipedia.org)](https://en.wikipedia.org/wiki/Open/closed_principle)
- [The Open Closed Principle (blog.cleancoder.com)](https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html)

---

### 3.4 Single Responsibility Principle

**Impact: CRITICAL (multiple responsibilities in one class mean multiple reasons to change it and break it)**

**SRP** is the **S** in SOLID.

A class should never have more than one reason to change. Every class should have a single responsibility, and that responsibility should be entirely encapsulated by the class. Responsibility can be defined as a reason to change.

**Why it matters:**
- Maintainability: changes should be necessary only in one module or class.
- A class doing too much will be changed by unrelated teams for unrelated reasons, increasing the risk of regressions.

**How to apply it:**
- Apply Curly's Law: do one thing.
- A useful test: can you describe what this class does without using the word "and"?

**References:**
- [Single responsibility principle (wikipedia.org)](https://en.wikipedia.org/wiki/Single_responsibility_principle)

---

### 3.5 Hide Implementation Details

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

---

### 3.6 Curly's Law

**Impact: HIGH (code that does more than one thing is harder to name, test, and reuse)**

Curly's Law is about choosing a single, clearly defined goal for any particular bit of code: **Do One Thing**.

A function, class, or module that does one thing can be named clearly, tested in isolation, and reused confidently. One that does many things can be none of these.

**How to apply it:**
- If you struggle to name a function, it probably does more than one thing.
- If a function needs a comment to explain what it does, consider splitting it.

**References:**
- [Curly's Law: Do One Thing (blog.codinghorror.com)](https://blog.codinghorror.com/curlys-law-do-one-thing/)
- [The Rule of One or Curly's Law (grsmentor.com)](https://web.archive.org/web/20260317070705/https://grsmentor.com/blog/the-rule-of-one-or-curlys-law/)

---

### 3.7 Encapsulate What Changes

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

---

### 3.8 Interface Segregation Principle

**Impact: HIGH (fat interfaces force clients to depend on methods they don't use)**

**ISP** is the **I** in SOLID.

Reduce fat interfaces into multiple smaller and more specific client-specific interfaces. An interface should be more dependent on the code that calls it than the code that implements it.

**Why it matters:**
- Keeps a system decoupled and thus easier to refactor, change, and redeploy.

**How to apply it:**
- Avoid fat interfaces. Classes should never have to implement methods that violate the Single Responsibility Principle.
- Split interfaces along the lines of what clients actually need, not what the implementation can provide.

**References:**
- [Interface segregation principle (wikipedia.org)](https://en.wikipedia.org/wiki/Interface_segregation_principle)

---

### 3.9 Command Query Separation

**Impact: MEDIUM (methods that both act and return data are harder to reason about and compose)**

Each method should be either a **command** that performs an action, or a **query** that returns data to the caller — but not both. Asking a question should not modify the answer.

**Why it matters:**
- Query methods can be used anywhere and in any order since they do not mutate the state.
- Commands require care; mixing the two makes code harder to reason about.

**How to apply it:**
- Implement each method as either a query or a command.
- Apply naming conventions that make it clear which is which (e.g. `getUser()` vs `deleteUser()`).

**References:**
- [Command Query Separation (wikipedia.org)](https://en.wikipedia.org/wiki/Command%E2%80%93query_separation)
- [Command Query Separation (martinfowler.com)](https://martinfowler.com/bliki/CommandQuerySeparation.html)

---

### 3.10 Dependency Inversion Principle

**Impact: HIGH (depending on concretions ties high-level logic to low-level details)**

**DIP** is the **D** in SOLID.

Dependency Inversion is the strategy of depending upon interfaces or abstract functions and classes rather than upon concrete functions and classes. When components have dependencies, we don't directly inject a component's dependency into another — we use a level of abstraction between them.

**Why it matters:**
- Decoupling high-level modules from low-level modules makes high-level modules more reusable and maintainable.
- Facilitates unit testing by allowing the use of mock objects.
- Allows adding new implementations without changing existing code.
- Concrete classes change frequently; abstractions change much less.

**How to apply it:**
- Define interfaces to capture behavior and use them to define the dependencies of a class.
- Depend on abstractions, not on concretions.
- Use patterns like Factory, Service Locator, and Dependency Injection.

**References:**
- [Dependency inversion principle (wikipedia.org)](https://en.wikipedia.org/wiki/Dependency_inversion_principle)
- [SOLID — Dependency Inversion Principle](https://medium.com/@inzuael/solid-dependency-inversion-principle-part-5-f5bec43ab22e)
- [System Design: Dependency Inversion Principle](https://www.baeldung.com/cs/dip)

---

### 3.11 SOLID

**Impact: CRITICAL (SOLID principles together produce maintainable, extensible, testable object-oriented code)**

SOLID is an acronym for five object-oriented design principles that, when applied together, make software easier to maintain, extend, and test.

| Letter | Principle | Summary |
|--------|-----------|---------|
| **S** | Single Responsibility Principle | A class should have one, and only one, reason to change. |
| **O** | Open/Closed Principle | Open for extension, closed for modification. |
| **L** | Liskov Substitution Principle | Subtypes must be substitutable for their base types. |
| **I** | Interface Segregation Principle | Many client-specific interfaces are better than one general-purpose interface. |
| **D** | Dependency Inversion Principle | Depend on abstractions, not concretions. |

**References:**
- [SOLID (wikipedia.org)](https://en.wikipedia.org/wiki/SOLID)
- [The Principles of OOD (butunclebob.com)](http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod)

---

## 4. Testing Principles

**Impact: MEDIUM**

Principles for writing effective, reliable tests.

### 4.1 FIRST Principles of Testing

**Impact: HIGH (tests that violate FIRST are slow, fragile, or misleading)**

The FIRST testing principles mean that tests should be:

| Letter | Property | Meaning |
|--------|----------|---------|
| **F** | Fast | Tests should run quickly so developers run them often. |
| **I** | Isolated | Tests should not depend on each other or on external state. |
| **R** | Repeatable | Tests should produce the same result in any environment. |
| **S** | Self-validating | Tests should have a boolean output: pass or fail. No manual inspection. |
| **T** | Timely | Tests should be written at the right time — ideally before the code (TDD). |

**How to apply it:**
- If a test is slow, find what it's waiting on and mock or eliminate it.
- If a test order matters, you have a shared state problem — isolate each test.
- If a test fails on CI but passes locally, you have an environment dependency.

**References:**
- [F.I.R.S.T. (agileinaflash.blogspot.com)](https://agileinaflash.blogspot.com/2009/02/first.html)

---

### 4.2 Arrange, Act, Assert

**Impact: MEDIUM (unstructured tests are hard to read and debug)**

The 3A's are a pattern to arrange and format code in unit tests:

1. **Arrange** — Set up all necessary preconditions and inputs.
2. **Act** — Execute the object or method under test.
3. **Assert** — Verify that the expected results have occurred.

**Why it matters:**
- Makes the purpose of each test immediately clear.
- A consistent structure reduces cognitive load when reading or debugging tests.
- Easy to spot when a test is doing too much (multiple Act phases = multiple tests).

**Example structure:**
```
// Arrange
const user = createUser({ role: 'admin' })

// Act
const result = canDeletePost(user, post)

// Assert
expect(result).toBe(true)
```

**References:**
- [Arrange Act Assert (wiki.c2.com)](https://wiki.c2.com/?ArrangeActAssert)
- [3A - Arrange, Act, Assert (xp123.com)](https://xp123.com/articles/3a-arrange-act-assert/)

---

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
