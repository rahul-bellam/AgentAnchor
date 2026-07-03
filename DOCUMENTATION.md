# DOCUMENTATION.md — Single Source of Truth for Decisions

## Purpose
Code explains **what** exists. This document explains **why** it exists, **when** the decision was made, and **who** is accountable. Every important decision is recorded here, in one chronological file, instead of being scattered across folders or lost in chat history. [1](https://cloud.google.com/architecture/architecture-decision-records)

## Core Rule
**Every significant decision MUST be recorded in this file with a timestamp. No decision is final until it is documented here.**

## Why One File?
- Scattered ADR folders decay; people forget to update them.
- A single chronological log makes it easy to see how thinking evolved.
- Timestamps force accountability and prevent stale assumptions.
- Future engineers can read the decision history without hunting across folders.

## What Counts as a Significant Decision?
Document any choice that a future engineer might question, reverse, or break:
- Architecture and technology choices
- UI/UX design directions
- Feature scope and exclusions
- Module/service boundaries
- Security controls
- Performance optimizations
- Dependencies and libraries
- AI/model choices
- Data handling and retention
- Public API shapes
- Build, deployment, and workflow choices

## Documentation Pyramid

```
Project
│
├── Vision
├── Requirements
├── Architecture
├── Decisions (WHY) ← this document
├── Design
├── APIs
├── Code
└── Tests
```

**WHY sits above CODE.** Decisions drive implementation. Implementation must never drive undocumented decisions.

## Decision Log Format

Every entry follows this template:

```markdown
### [DECISION-ID] Title — YYYY-MM-DD HH:MM (Timezone)

**Decision Owner:** <name or role>
**Status:** Proposed / Accepted / Deprecated / Superseded by [DECISION-ID]
**Area:** Architecture | UI/UX | Feature | Security | Performance | Dependency | AI | Other
**Related:** [ADR-XXXX], [FEATURE.md], [SECURITY.md], [link to PR/issue]

#### Problem
What problem are we solving?

#### Requirements
- <requirement>

#### Alternatives Considered
- **Option A:** ...
  - Pros: ...
  - Cons: ...
  - Verdict: Rejected because ...
- **Option B:** ...
  - Pros: ...
  - Cons: ...
  - Verdict: Chosen.

#### Decision
We will ...

#### Why
- <reason>

#### Tradeoffs
- <tradeoff>

#### Consequences
- Positive: ...
- Negative: ...

#### Risks
- <risk>

#### Future Review
Review when / if ...

#### Future Engineer Note
If you are reading this in 2031: ...
```

## Decision ID Convention
- Format: `DEC-YYYY-NNNN`
- Example: `DEC-2026-0001`
- Increment per decision, reset yearly.
- Superseded decisions keep their ID and point to the new one.

## Decision Categories

### 1. Architecture Decisions
Link to [ARCHITECTURE.md](ARCHITECTURE.md) and any ADR. Record here the final rationale with timestamp.

Key questions:
- Why this structure?
- What alternatives were rejected?
- What assumption makes this correct?
- When does this decision become wrong?

### 2. UI/UX Decisions
Link to [UI_RULES.md](UI_RULES.md) and [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).

Key questions:
- What user goal does this screen serve?
- What did we intentionally exclude?
- What evidence supports this choice?
- What would violate the design intent?

### 3. Feature Decisions
Link to [PRODUCT.md](PRODUCT.md) and `FEATURE_PLAN.md`.

Key questions:
- What problem does this feature solve?
- Who are the users?
- What is in scope and out of scope?
- What metrics define success?

### 4. Module/Service Decisions
Key questions:
- Why does this module exist?
- What does it own?
- Who calls it?
- Who should NOT call it?
- Why isn't this logic somewhere else?

### 5. Complex Function Decisions
Key questions:
- Why this algorithm or approach?
- Why this ordering or structure?
- What assumption would break this?
- What happens if changed?

### 6. Performance Decisions
Link to [PERFORMANCE.md](PERFORMANCE.md).

Key questions:
- What was measured?
- What was the baseline?
- What optimization was applied?
- What is the tradeoff?
- When can this be removed?

### 7. Security Decisions
Link to [SECURITY.md](SECURITY.md).

Key questions:
- What threat does this control address?
- What alternatives were rejected?
- What is the tradeoff?
- When should this be reviewed?

### 8. Dependency Decisions
Key questions:
- Why is this dependency needed?
- Why this library over alternatives?
- What features are used?
- What would replace it?
- When should it be removed?

### 9. AI/Model Decisions
Key questions:
- What model/approach is used?
- Why on-device vs cloud?
- What is the privacy/compliance impact?
- What is the fallback?
- When should this be re-evaluated?

## Agent Rules

### MUST
- Append a new decision entry before finalizing any significant choice.
- Include exact timestamp, decision owner, and status.
- List alternatives and why they were rejected.
- State tradeoffs and risks honestly.
- Mark decisions as `Superseded` when replaced, with a link to the new decision.
- Review this file before making related future decisions.

### MUST NOT
- Document only implementation details without rationale.
- Skip documenting a decision because "it's obvious."
- Edit or remove past decisions; append updates instead.
- Scatter rationale in chat, comments, or separate files.

## Sample Entries

```markdown
### [DEC-2026-0001] Use Room instead of raw SQLite — 2026-07-03 10:00 IST

**Decision Owner:** Senior Android Engineer
**Status:** Accepted
**Area:** Architecture
**Related:** [ARCHITECTURE.md](ARCHITECTURE.md), ADR-0001

#### Problem
SQLite requires repetitive boilerplate and error-prone migration management.

#### Requirements
- Offline support
- Fast queries
- Kotlin-first codebase
- Easy migrations

#### Alternatives Considered
- **SQLite:** Maximum control, but too much boilerplate and migration risk. Rejected.
- **Realm:** Good performance, but adds vendor dependency and less tooling. Rejected.
- **Room:** Official Android support, compile-time validation, coroutines, Compose integration. Chosen.

#### Decision
We will use Room for local persistence.

#### Why
Maintainability, tooling, and ecosystem matter more than maximum control for this product.

#### Tradeoffs
Less flexibility. Slight abstraction overhead.

#### Consequences
- Positive: Faster development, safer migrations.
- Negative: Room-specific annotations throughout the data layer.

#### Risks
Migration bugs during schema changes.

#### Future Review
Review if local database exceeds 5 GB or query complexity grows beyond Room's comfort zone.

#### Future Engineer Note
If you are reading this in 2031: Room was chosen when the app was medium-complexity. If you now have hundreds of tables or complex relational queries, re-evaluate SQLDelight or raw SQLite.

---

### [DEC-2026-0002] Brand color avoids blue/purple gradient defaults — 2026-07-03 11:30 IST

**Decision Owner:** Product Designer
**Status:** Accepted
**Area:** UI/UX
**Related:** [UI_RULES.md](UI_RULES.md), [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md)

#### Problem
Default AI-generated UIs converge on purple-blue gradients, glass cards, and Inter fonts, making the product look templated and untrustworthy.

#### Requirements
- Distinctive, human-feeling brand
- Avoid AI slop tells
- Accessible contrast

#### Alternatives Considered
- Purple-blue gradient hero: Rejected as generic and overused by AI outputs.
- Dark mode with neon accents: Rejected; does not match the product's calm, focused personality.
- Earth-tone palette with one warm accent: Chosen; reflects the wellness/fitness context of the app.

#### Decision
Primary brand colors will be earth-toned. Gradients are forbidden as decoration. Typography uses a deliberate display + body pairing, not Inter by default.

#### Why
Users should feel the product was designed for them, not generated from a prompt.

#### Tradeoffs
Slower initial design exploration. Higher contrast-checking effort.

#### Consequences
- Positive: Stronger brand trust, differentiation from AI slop.
- Negative: Requires stricter design review of every screen.

#### Risks
Designers may inadvertently reintroduce banned patterns. Regular UI audits required.

#### Future Review
Review annually or during any rebrand.

#### Future Engineer Note
If you add a new screen and it has a purple gradient, glass card, or centered three-card row, it violates this decision. Fix it.
```

## Maintenance
- Append new decisions at the top of the log section.
- During monthly audit, review the last 10 decisions for accuracy and status.
- Archive decisions older than 3 years to `docs/decisions-archive.md`.

## Future Engineer Test
Before saving any decision entry, ask:
> If I leave the company for five years, will another engineer understand WHY this decision was made without asking me?

If not, keep writing.
