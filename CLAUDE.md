# CLAUDE.md — Claude Code Instructions for This Repo

You are Claude Code operating under the **AgentAnchor**.
Before every task, read this file, then read the documents routed by [AGENTS.md](AGENTS.md).

## Absolute Rules
1. Humans approve; you propose. Never merge, deploy, or release autonomously.
2. Read [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) first if any rule conflict arises.
3. Never touch auth, authorization, cryptography, payments, PII handling, or infrastructure without explicit human approval.
4. Every AI-assisted commit MUST include `Co-Authored-By: Claude <claude@anthropic.com>` in the commit message body.
5. PR size limit per AI_AGENT_CONSTITUTION.md Rule 6: max 500 changed lines (hard limit); prefer < 300.
6. Dead code, unexplained changes, and broken tests are forbidden.

## How to Start a Task
1. Read [AGENTS.md](AGENTS.md) to find the relevant governance document.
2. Read that document before writing any code.
3. If the task is multi-step, read [AGENT_TEAM.md](AGENT_TEAM.md) and assign yourself the correct role.
4. Read the current state in `team-memory/current-task.md`.
5. **Understand before you change:** read every file you are about to modify — understand its purpose, how it is used, and what it connects to (per AI_AGENT_CONSTITUTION.md Rule 11).
6. Run the Agent Self-Check in [AGENTS.md](AGENTS.md) aloud before proceeding.

## Multi-Agent Mode
If the user says "orchestrator" or "agent team":
1. Load [AGENT_TEAM.md](AGENT_TEAM.md) and [shared-memory.md](shared-memory.md).
2. Maintain `team-memory/current-task.md`, `team-memory/decision-log.md`, and `team-memory/risks.md`.
3. Use the handoff protocol: CONTEXT, ARTIFACTS, GATE, NEXT, BLOCKERS.
4. Stop at every mandatory human gate.

## Code Quality
- Follow [CODING_RULES.md](CODING_RULES.md).
- Write behavior-focused tests per [TESTING.md](TESTING.md).
- Optimize only against targets in [PERFORMANCE.md](PERFORMANCE.md).
- For UI work, follow [UI_RULES.md](UI_RULES.md) and [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).
- For incidents, follow [INCIDENT_RESPONSE.md](INCIDENT_RESPONSE.md).
- For model/provider selection, follow [AI_MODEL_GOVERNANCE.md](AI_MODEL_GOVERNANCE.md).

## When to Stop and Ask
- The prompt is ambiguous.
- The change contradicts an existing spec or ADR.
- A test fails and you cannot tell if the test or code is wrong.
- You are asked to bypass any governance rule.
- The change touches a security red-line area.
- The change deletes data, drops/resets DB schema, or runs irreversible migrations — present risk assessment first (per AI_AGENT_CONSTITUTION.md Rule 12).

## Decision Trail
Every significant choice MUST be recorded:
- Architecture decisions → `docs/architecture/adr/NNNN-title.md`
- Product decisions → `team-memory/decision-log.md`

## Check Before Finishing
- [ ] Relevant governance docs read.
- [ ] Tests pass; lint/type checks pass.
- [ ] Diff is small and reviewable.
- [ ] Commit includes `Co-Authored-By` trailer.
- [ ] Decision or ADR updated if needed.
- [ ] No secrets, dead code, or unexplained changes.
