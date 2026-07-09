# DEVELOPMENT_PROCESS.md — Rules of Work

## Purpose
This document defines how work is planned, executed, and tracked. It exists because vibe-coded projects collapse when intent is lost and no one can trace why code exists. [9](https://developers.redhat.com/articles/2026/02/17/uncomfortable-truth-about-vibe-coding)

## Core Rule
**Spec-driven development is mandatory. Code is a derivative of a written, approved spec. The spec is the source of truth, not the code.**

## Work Phases

### 1. Discovery
- Output: `PRODUCT.md` brief.
- Gate: Human product owner approval.

### 2. Specification
- Output: Feature spec with acceptance criteria, edge cases, error cases, and non-functional requirements.
- Gate: Human review.

### 3. Architecture
- Output: ADRs and component design.
- Gate: Senior engineer review.

### 4. Alternatives Review
Before implementation begins, the agent MUST:
1. Search the web for better alternatives to the chosen approach.
2. Evaluate each alternative against:
   - **Readability:** Will another engineer understand this without explanation?
   - **Performance:** Does it meet or beat the targets in [PERFORMANCE.md](PERFORMANCE.md)?
   - **Security:** Does it reduce attack surface or avoid risky patterns in [SECURITY.md](SECURITY.md)?
   - **Maintainability:** Does it fit the existing architecture and reduce future debt?
   - **Ecosystem:** Is it well-maintained, documented, and used in production?
3. Document the top 2–3 alternatives in `docs/decisions/alternatives-YYYYMMDD-feature.md`.
4. Recommend one option with clear pros/cons.

If the recommended alternative differs significantly from the approved spec or introduces a new technology, pattern, or dependency:
- STOP and escalate to a human.
- Present the comparison:
  - Current plan
  - Proposed alternative
  - Pros and cons of each
  - Why it is better or worse for this specific product/code
  - Risks and migration cost
- Await human approval before proceeding.

### 5. Implementation
- Output: Small PRs against stacked branches.
- Gate: Automated CI + human review.

### 6. Validation
- Output: Passing tests, performance benchmarks, security scan.
- Gate: QA + security review for sensitive areas.

### 7. Release
- Output: Deployed artifact with rollback plan.
- Gate: Release manager approval.

## Planning Rules

### MUST
- Break every feature into tasks that each fit in one PR (target ≤ 300 changed lines, per AI_AGENT_CONSTITUTION.md Rule 6).
- Write a `FEATURE_PLAN.md` before multi-step work.
- Identify dependencies between tasks before starting.
- Define done for each task using [DEFINITION_OF_DONE.md](DEFINITION_OF_DONE.md).

### MUST NOT
- Start implementation before the spec is approved.
- Allow a single PR to mix schema changes, business logic, and UI.
- Estimate based on "it should be easy."

## FEATURE_PLAN.md Template
```markdown
# Feature: <name>

## Problem
<one paragraph>

## Success Criteria
- <measurable outcome>

## Out of Scope
- <explicit non-goals>

## Tasks (each is one PR)
| Order | Branch | Contains | Depends on |
|---|---|---|---|
| 1 | feat/name-schema | Schema + migrations | - |
| 2 | feat/name-models | Domain models + validation | 1 |
| 3 | feat/name-service | Business logic | 2 |
| 4 | feat/name-api | API / route handlers | 3 |
| 5 | feat/name-ui | UI integration | 4 |

## Risks
- <risk and mitigation>

## Security / Compliance Notes
- <classification>
```

## Agent Execution Rules

### MUST
- Read the spec before writing code.
- Ask for clarification if the spec is incomplete or ambiguous.
- Update the spec if the implementation reveals a gap, then re-approve.
- Work on one concern per branch/PR.
- Record blockers immediately.
- Commit working code before large agent refactors.
- Search the web for better alternatives before committing to a significant approach.
- Escalate to a human when a better alternative is found, with full pros/cons.

### MUST NOT
- Skip the spec and "just vibe it."
- Rewrite large sections of the codebase to add one feature.
- Hide implementation surprises in unrelated PRs.
- Treat passing tests as proof that the feature matches user intent.
- Commit to a new technology, pattern, or dependency without human approval.

## Context Management
- Agents operate with limited context. The spec compensates for this.
- Every branch must include a `CONTEXT.md` or reference the relevant `FEATURE_PLAN.md`.
- Long-running work must be checkpointed daily with commits and status updates.

## Daily Standup Output
Agents must produce a concise status update:
- What was completed
- What is blocked
- What changed in the plan and why
- What risks are emerging
