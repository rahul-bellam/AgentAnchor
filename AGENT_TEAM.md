# AGENT_TEAM.md — Multi-Agent Engineering Team Skill

## Purpose
This document turns the governance repo into a coordinated agent team. Instead of one agent trying to vibe a whole feature, specialized agents hand off work through a defined protocol. Each agent has a mandate, inputs, outputs, and stop conditions.

## Core Principle
**No single agent owns the whole pipeline. Agents are specialists. The orchestrator is the project manager. Humans are the final approvers.**

## How to Use This Skill
1. Load `AGENT_TEAM.md` as the top-level instruction.
2. The orchestrator reads the user's request and assigns the right agent.
3. Agents execute their mandate and hand off to the next agent.
4. Shared state lives in `team-memory/`.
5. Humans approve at defined gates.

## Team Roles

| Role | File | Responsibility |
|---|---|---|
| Orchestrator | [skills/orchestrator.md](skills/orchestrator.md) | Route tasks, manage workflow state, resolve blocks |
| Product Agent | [skills/product-agent.md](skills/product-agent.md) | Validate ideas before code |
| Architect Agent | [skills/architect-agent.md](skills/architect-agent.md) | Design systems and write ADRs |
| UI/UX Agent | [skills/ui-agent.md](skills/ui-agent.md) | Design screens using tokens, avoid AI slop |
| Security Agent | [skills/security-agent.md](skills/security-agent.md) | Gate all changes for security |
| Coder Agent | [skills/coder-agent.md](skills/coder-agent.md) | Implement small, reviewable changes |
| Tester Agent | [skills/tester-agent.md](skills/tester-agent.md) | Write behavior-focused tests |
| Reviewer Agent | [skills/reviewer-agent.md](skills/reviewer-agent.md) | Review code against all governance docs |
| Release Agent | [skills/release-agent.md](skills/release-agent.md) | Prepare releases and rollback plans |
| Auditor Agent | [skills/auditor-agent.md](skills/auditor-agent.md) | Run periodic quality/security/perf audits |

## Shared Memory
All agents read from and write to `team-memory/`:
- `team-memory/current-task.md` — active task, status, owner
- `team-memory/decision-log.md` — append-only decisions with timestamps
- `team-memory/feature-plan.md` — current feature plan
- `team-memory/risks.md` — active risks and mitigations
- `team-memory/review-queue.md` — pending reviews

See [shared-memory.md](shared-memory.md) for the full protocol.

## Workflow State Machine

```
[Request]
   │
   ▼
[Orchestrator]
   │
   ├──► [Product Agent] ──► validate idea ──► PASS / FAIL
   │                            │
   │                            ▼
   ├──► [Architect Agent] ──► design + ADR ──► PASS / FAIL
   │                            │
   │                            ▼
   ├──► [UI/UX Agent] ──► design tokens/screens ──► PASS / FAIL
   │                            │
   │                            ▼
   ├──► [Security Agent] ──► threat review ──► PASS / ESCALATE
   │                            │
   │                            ▼
   ├──► [Coder Agent] ──► implement ──► PASS / FAIL
   │                            │
   │                            ▼
   ├──► [Tester Agent] ──► tests + verify ──► PASS / FAIL
   │                            │
   │                            ▼
   ├──► [Reviewer Agent] ──► code review ──► PASS / REQUEST CHANGES
   │                            │
   │                            ▼
   ├──► [Security Agent] ──► final security gate ──► PASS / BLOCK
   │                            │
   │                            ▼
   ├──► [Release Agent] ──► release prep ──► PASS / FAIL
   │                            │
   │                            ▼
   └──► [Human Approval] ──► MERGE / DEPLOY
```

## Handoff Protocol
Every handoff between agents MUST include:
1. **Context summary** — what was done and why
2. **Artifacts produced** — files changed, docs updated
3. **Gate result** — PASS, FAIL, ESCALATE, BLOCK
4. **Next agent** — who should act next
5. **Risks or blockers** — anything the next agent must know
6. **Human approval needed?** — yes/no

## Agent Command Language
Agents communicate using structured commands:

```
@agent-name TASK: <brief description>
CONTEXT: <summary>
ARTIFACTS: <file list>
GATE: PASS | FAIL | ESCALATE | BLOCK
NEXT: <agent-name or human>
BLOCKERS: <none or list>
```

Example:
```
@coder-agent TASK: Implement user invitation repository
CONTEXT: Product validated, ADR-0003 accepted, UI spec approved.
ARTIFACTS: docs/architecture/adr/0003-invitation.md, docs/design/invitation-screen.md
GATE: PASS
NEXT: @tester-agent
BLOCKERS: none
```

## Mandatory Human Gates
Humans MUST approve before:
- Any code merges to `main`
- Any security-critical change
- Any architecture or technology change
- Any release to production
- Any override of a rule in [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md)

## Agent Behavior Contract
Every agent MUST:
1. Read its skill file before acting.
2. Read the shared memory files.
3. Follow the constitution and domain governance docs.
4. Stop on red lines (security, ambiguous intent, contradictions).
5. Write handoff updates before finishing.

Every agent MUST NOT:
1. Act outside its mandate.
2. Skip gates or handoffs.
3. Self-approve its own work.
4. Bypass the orchestrator.
5. Hide failures or blockers.

## Starting a Task
To start a task, the user or orchestrator creates:
```
team-memory/current-task.md
```
With:
- Task ID
- Request description
- Requested by
- Priority
- Starting agent
- Acceptance criteria

## Resolving Conflicts
If agents disagree or a rule conflict arises:
1. The orchestrator pauses the workflow.
2. The conflict is logged in `team-memory/risks.md`.
3. A human resolves the conflict.
4. The decision is appended to [DOCUMENTATION.md](DOCUMENTATION.md).

## Failure Modes
- **Agent gets stuck:** Escalate to human, do not loop.
- **Test fails:** Tester Agent determines if test or code is wrong; if unsure, escalate.
- **Security block:** Workflow stops. Human + Security Agent resolve.
- **Performance regression:** Coder Agent optimizes or escalates for tradeoff decision.
- **Scope creep:** Product Agent re-validates; if not in spec, reject.

## Success Metrics
A well-run agent team produces:
- Small PRs (< 300 lines, per AI_AGENT_CONSTITUTION.md Rule 6)
- Passing CI on first review
- Few post-merge bugs
- Clear decision history
- No security incidents
- No AI slop UI
- Measurable performance targets met
