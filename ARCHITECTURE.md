# ARCHITECTURE.md — Scalable, Maintainable, Human-Readable Systems

## Purpose
Vibe coding produces code that "works" but is hostile to future change. This document ensures every architectural decision is deliberate, documented, and reviewable. Architecture is the set of constraints that makes the codebase maintainable as it grows.

## Core Rule
**Every significant architectural decision MUST be recorded as an Architecture Decision Record (ADR).** If the agent cannot explain the trade-off, it is not allowed to make the decision.

## Common Failures from Vibe Coding
- **Invisible assumptions:** AI-generated logic bakes in assumptions that no human ever reviewed. [4](https://www.reddit.com/r/AI_Agents/comments/1t9re6s/)
- **Architectural drift:** Each prompt adds a slightly different structure until the codebase becomes unnavigable. [5](https://developers.redhat.com/articles/2026/02/17/uncomfortable-truth-about-vibe-coding)
- **God objects and shotgun surgery:** A single change ripples through many files. [6](https://www.oreilly.com/radar/building-ai-resistant-technical-debt/)
- **Five different auth flows:** The AI generates a new solution each time instead of reusing existing patterns. [7](https://www.baytechconsulting.com/blog/vibe-coding-hangover-security)

## Architectural Principles

### 1. One Source of Truth per Concept
- Business logic lives in one layer.
- UI state, domain state, and persistent state have defined ownership.
- No duplicated validation rules across client and server.

### 2. Boundaries Are Explicit
- Modules expose narrow interfaces.
- Internal details are not leaked across boundaries.
- Dependencies point inward (Clean Architecture / Ports & Adapters where applicable).

### 3. Change Is Local
- A requirement change should touch the fewest files possible.
- Prefer composition over deep inheritance hierarchies.
- Avoid global state and singletons unless justified by ADR.

### 4. Readability Over Cleverness
- Boring code survives. Fancy code rots. [8](https://github.com/orgs/community/discussions/182197)
- Shallow abstractions only.
- No meta-programming, frameworks-inside-frameworks, or premature optimization without ADR.

### 5. Big Files Must Be Readable
- A single file should be readable in one sitting (target < 400 lines).
- If a file exceeds 600 lines, it MUST be split and the split reason documented.
- Multiple files calling each other is preferred over one file that does everything.

## Mandatory Architectural Outputs

For every project or major feature, the agent MUST produce:

1. **`docs/architecture/overview.md`**
   - System context diagram
   - Component boundaries
   - Data flow
   - External dependencies

2. **`docs/architecture/adr/NNNN-title.md`** for every significant decision
   - Context
   - Decision
   - Consequences
   - Alternatives considered
   - Status (proposed / accepted / deprecated / superseded)

3. **`docs/architecture/ownership.md`**
   - Which component owns which concern
   - Who reviews changes in each area

## Layer Rules

| Layer | Owns | Must NOT do |
|---|---|---|
| Presentation / UI | Render state, capture events | Business logic, direct API calls |
| Application / Use Case | Orchestrate workflows, translate events | Direct DB/network access |
| Domain | Business rules, invariants | I/O, framework specifics |
| Infrastructure | I/O, storage, external APIs | Business decisions |

## File and Module Rules

### MUST
- Split code by responsibility, not by convenience.
- Name files after what they contain, not after the prompt that created them.
- Keep public APIs small; expose only what callers need.
- Use dependency injection or inversion of control.
- Write module-level READMEs for complex packages.

### MUST NOT
- Dump unrelated concerns into one file because the prompt asked for a feature.
- Create circular dependencies.
- Expose internal data structures to callers.
- Copy-paste patterns instead of reusing shared utilities.
- Add a new technology or dependency without ADR approval.

## Decision Thresholds
The following require an ADR:
- New programming language, framework, or major library.
- New database or storage system.
- Authentication or authorization mechanism.
- Public API shape or versioning strategy.
- Async / event-driven architecture.
- Multi-tenant or multi-region design.
- Caching strategy.
- Data retention / deletion strategy.

## Review Gate
Architecture documents are reviewed by a senior engineer before implementation. Agents may propose architecture but cannot finalize it.
