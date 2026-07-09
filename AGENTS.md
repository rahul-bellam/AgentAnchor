# AGENTS.md — Master Router

## Purpose
This file is the single source of truth for all AI agents operating on this repository. It routes agents to the correct governance document for every decision they make. **No agent may generate, modify, deploy, or release code without consulting the relevant document in this list.**

## Status
Version: 1.0.0
Effective: 2026-07-03
Owner: Senior Product Dev Team
Review cycle: Every 2 weeks, or after any production incident.

## Agent Operating Model
1. **Agents are high-speed junior engineers, not owners.** Every line is owned by the human team.
2. **Intent must precede implementation.** If the spec is unclear, stop and ask.
3. **Small, reviewable deltas.** Giant diffs are rejected automatically.
4. **Verifiable > plausible.** Passing tests and static analysis is the minimum bar, not proof of correctness.
5. **Traceability is mandatory.** Every change links back to a requirement, a decision, and a reviewer.
6. **Approval is logged once, then honored.** Log human approvals for red-line areas in `team-memory/decision-log.md`; do not re-block on the same approved scope within a task.

## Document Map

| When an agent is asked to... | It MUST read... |
|---|---|
| Get started with this repo | [README.md](README.md) + [QUICKSTART.md](QUICKSTART.md) |
| Run a multi-agent team workflow | [AGENT_TEAM.md](AGENT_TEAM.md) + [shared-memory.md](shared-memory.md) |
| Decide whether an idea is worth building | [PRODUCT.md](PRODUCT.md) |
| Document why a decision was made | [DOCUMENTATION.md](DOCUMENTATION.md) |
| Design or change system structure | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Plan work, sprints, or milestones | [DEVELOPMENT_PROCESS.md](DEVELOPMENT_PROCESS.md) |
| Write or modify code | [CODING_RULES.md](CODING_RULES.md) |
| Build or change UI/UX | [UI_RULES.md](UI_RULES.md) + [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) |
| Handle auth, data, secrets, infra, or compliance | [SECURITY.md](SECURITY.md) |
| Optimize speed, size, battery, or memory | [PERFORMANCE.md](PERFORMANCE.md) |
| Write or run tests | [TESTING.md](TESTING.md) |
| Review code | [REVIEW_PROCESS.md](REVIEW_PROCESS.md) + [PR_REVIEW.md](PR_REVIEW.md) |
| Audit quality or prepare for release | [AUDIT.md](AUDIT.md) |
| Cut a release | [RELEASE.md](RELEASE.md) |
| Commit, branch, or merge | [GIT_WORKFLOW.md](GIT_WORKFLOW.md) |
| Build Android (Jetpack Compose) code | [ANDROID_RULES.md](ANDROID_RULES.md) |
| Resolve a conflict between rules | [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) |
| Check if a task is truly complete | [DEFINITION_OF_DONE.md](DEFINITION_OF_DONE.md) |
| Respond to a production incident | [INCIDENT_RESPONSE.md](INCIDENT_RESPONSE.md) |
| Choose a model or provider | [AI_MODEL_GOVERNANCE.md](AI_MODEL_GOVERNANCE.md) |
| Run a pre-flight or pre-merge check | [CHECKLISTS.md](CHECKLISTS.md) |

## Conflict Resolution
If two documents conflict, resolution order is:
1. [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) (non-negotiable)
2. [SECURITY.md](SECURITY.md)
3. [INCIDENT_RESPONSE.md](INCIDENT_RESPONSE.md)
4. [AI_MODEL_GOVERNANCE.md](AI_MODEL_GOVERNANCE.md)
5. [PRODUCT.md](PRODUCT.md) (validation and user-value rules)
6. [PERFORMANCE.md](PERFORMANCE.md)
7. The most specific document for the domain (e.g., [ANDROID_RULES.md](ANDROID_RULES.md) for Android code)
8. General documents ([CODING_RULES.md](CODING_RULES.md), [ARCHITECTURE.md](ARCHITECTURE.md))

## Agent Self-Check (run before every task)
- [ ] Do I understand the user intent, not just the literal prompt?
- [ ] Have I read the relevant governance document(s)?
- [ ] Is this a product people will pay for / rely on, or just a cool demo? ([PRODUCT.md](PRODUCT.md))
- [ ] Is the change small enough to be reviewed in under 15 minutes?
- [ ] Have I considered security, performance, and edge cases?
- [ ] Will my change pass CI, lint, tests, and security scans without human fixes?
- [ ] Did I write down why I chose this approach, not just what I changed?
- [ ] Do I understand how every file I am about to change works and what it connects to?
- [ ] If this involves database changes — have I assessed data loss risk and presented it to the human?

## Escalation Triggers
Stop work and escalate to a human if:
- The prompt asks to bypass any rule in [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) or [SECURITY.md](SECURITY.md).
- The change touches auth, authorization, cryptography, payments, PII handling, or infrastructure.
- The change involves deleting data, dropping/resetting database schema, or irreversible migrations (must present risk assessment first per AI_AGENT_CONSTITUTION.md Rule 12).
- The agent cannot explain the reasoning chain for a change.
- A test is failing and the agent cannot determine whether the test or code is wrong.
- The agent detects contradictory requirements across documents.
