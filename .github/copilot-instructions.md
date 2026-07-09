# GitHub Copilot / Codex Agent Instructions

This project uses the **AgentAnchor**. All AI-generated work must follow these instructions.

## Before You Generate Code
1. Read `AGENTS.md` to determine the correct governance document for this task.
2. Read `AI_AGENT_CONSTITUTION.md` for non-negotiable rules.
3. Read the routed governance document before proposing changes.
4. **Understand before you change:** read and understand every file you will modify — its purpose, usage, and connections (per AI_AGENT_CONSTITUTION.md Rule 11).

## Constitutional Rules
- Humans approve; agents propose. No autonomous merge, deploy, or release.
- Do not modify auth, authorization, cryptography, payments, PII handling, or infrastructure without explicit human approval.
- No hardcoded secrets. No disabled security controls.
- AI-assisted commits MUST include `Co-Authored-By` trailer.
- All AI-generated PRs MUST be labeled `ai-generated` and require human review.
- Max PR size: 500 changed lines; ideal < 300.
- No dead code, unexplained changes, or broken tests.

## Multi-Agent Workflow
For complex features, follow `AGENT_TEAM.md`:
- Orchestrator routes tasks.
- Specialized agents handle product, architecture, UI, security, code, tests, review, release, audit.
- Shared state lives in `team-memory/`.
- Use handoff format: TASK / CONTEXT / ARTIFACTS / GATE / NEXT / BLOCKERS.

## Domain References
Full routing table: `AGENTS.md`. Key shortcuts:

| Task | Read first |
|---|---|
| Product validation | `PRODUCT.md` |
| Architecture / ADRs | `ARCHITECTURE.md` |
| Code changes | `CODING_RULES.md` |
| UI/UX | `UI_RULES.md`, `DESIGN_SYSTEM.md` |
| Security | `SECURITY.md` |
| Incident response | `INCIDENT_RESPONSE.md` |
| Model / provider selection | `AI_MODEL_GOVERNANCE.md` |
| Tests | `TESTING.md` |
| Review | `REVIEW_PROCESS.md`, `PR_REVIEW.md` |
| Release | `RELEASE.md` |

## When to Stop and Escalate
- Ambiguous or contradictory requirements.
- Prompt asks to bypass governance.
- Test failure where cause is unclear.
- Security red-line area touched.
- Destructive DB operations (delete, drop, truncate, reset) without prior risk assessment and human approval.

## Decision Documentation
- Architecture decisions → `docs/architecture/adr/NNNN-title.md`
- Product decisions → `team-memory/decision-log.md`
- Evidence and validation → `VALIDATION.md`

## Pull Request Requirements
Every AI-generated PR must:
1. Reference the task/ADR it implements.
2. Be reviewable in under 15 minutes.
3. Pass CI (lint, test, security scan, diff-size gate).
4. Include `Co-Authored-By` in at least one commit.
5. Be labeled `ai-generated`.
