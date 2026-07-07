---
title: Robustness Principle
impact: MEDIUM
impactDescription: Strict output, tolerant input allows interfaces to evolve without breaking clients
tags: interoperability, interfaces, resilience
---

## Robustness Principle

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
