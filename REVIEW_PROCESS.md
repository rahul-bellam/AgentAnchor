# REVIEW_PROCESS.md — Human Accountability

## Purpose
AI agents are fast but overconfident. Code review is the primary defense against architectural drift, security flaws, and AI slop. This document ensures reviews are meaningful, not rubber stamps.

## Core Rule
**No AI-generated change ships without human review. Agents may propose; humans approve.**

## Reviewer Responsibilities
1. Understand the change and its intent.
2. Verify the change matches the spec.
3. Check security, performance, and edge cases.
4. Confirm tests are meaningful and pass.
5. Ensure the change follows all governance documents.

## Pre-Review Agent Checklist
Before submitting for review, the agent MUST:
- [ ] Link the PR to the relevant issue / spec / ADR.
- [ ] Keep the diff within limits per AI_AGENT_CONSTITUTION.md Rule 6 (≤ 300 target, 500 hard limit).
- [ ] Explain the "why" in the PR description.
- [ ] Call out non-obvious decisions and trade-offs.
- [ ] Confirm CI passes (lint, type check, tests, security scan).
- [ ] Include screenshots for UI changes.
- [ ] Verify no dead code, no hallucinated dependencies, no AI slop.

## Review Protocol

### First Pass: Intent
- Does the PR do what the spec says?
- Are the acceptance criteria met?
- Are there changes outside the stated scope?

### Second Pass: Correctness
- Are edge cases handled?
- Are error paths tested?
- Is there input validation?
- Are there race conditions or lifecycle issues?

### Third Pass: Maintainability
- Is the code readable?
- Are abstractions shallow?
- Is there duplication that should be shared?
- Are names clear?

### Fourth Pass: Security & Performance
- Does it touch auth, crypto, payments, PII handling, or infra?
- Are there new dependencies? Are they vetted?
- Are there N+1 queries, unnecessary allocations, or main-thread work?
- Are secrets handled correctly?

## Reviewer Comments
- Be specific: cite file and line.
- Distinguish "must fix" from "suggestion."
- Explain the reasoning, not just the request.
- Approve only when confident the change is safe to ship.

## Cross-Model Review
For high-risk changes, a different model may be used as a first-pass reviewer, but it does not replace human review. [24](https://www.buildmvpfast.com/blog/git-workflow-ai-assisted-development-agent-commits-2026)

## Escalation
Escalate to senior review if:
- The change touches security-critical areas.
- The change spans multiple architectural boundaries.
- The reviewer cannot explain the change in plain English.
- The PR introduces a new pattern or technology.

## Post-Review
- The author addresses all blocking comments.
- CI re-runs after changes.
- Reviewer re-verifies before final approval.
