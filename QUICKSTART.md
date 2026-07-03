# QUICKSTART.md — Get the Agent Team Running in 10 Minutes

## What You Will Achieve
By the end of this guide, your AI agents will:
- Read the right governance doc for every task
- Work as a coordinated team instead of one confused agent
- Produce small, reviewable PRs
- Stop on security/compliance red lines
- Document every significant decision

---

## Step 1: Drop the Repo Into Your Project

Copy all `.md` files into your repo root:

```bash
cp -r ai-agent-governance-stack/* ./your-project/
```

Or, if you want to keep them in a subfolder:
```
your-project/
  .ai-governance/
    AGENTS.md
    AI_AGENT_CONSTITUTION.md
    ...
```

If you move them, update cross-references in `AGENTS.md`.

---

## Step 2: Choose Your Agent Platform

### Option A: Claude Code
1. Ensure `CLAUDE.md`, `AGENTS.md`, and `AI_AGENT_CONSTITUTION.md` are at repo root.
2. Claude Code reads `CLAUDE.md` automatically; it will route to the other docs.
3. Instruct Claude: *"Read AGENTS.md and follow the agent team workflow."*
4. For every task, Claude will read the relevant governance doc first.

### Option B: Cursor
1. `.cursorrules` is at repo root and loads automatically.
2. Mention `AGENT_TEAM.md` when starting a multi-step task.
3. Cursor will enforce the rules in `.cursorrules` for every edit.

### Option C: GitHub Copilot / Codex Agent
1. `.github/copilot-instructions.md` is included and picked up by Copilot Workspace / Codex Agent.
2. Use `AGENT_TEAM.md` as the orchestration prompt.
3. Ensure every PR is labeled `ai-generated` and requires human review.

### Option D: Generic / Custom Agent
1. Load `AGENTS.md` as the system prompt.
2. Load the relevant skill file from `skills/` based on the task.
3. Maintain `team-memory/` files as shared context.

---

## Step 3: Start the Shared Memory

The templates in `team-memory/` are already named to match the skill files. Use them directly as the active shared memory:

```bash
ls team-memory/
# current-task.md  decision-log.md  feature-plan.md  review-queue.md  risks.md
```

Tell your orchestrator agent to read and update these files on every handoff.

---

## Step 4: How to Use Each Agent Type

Use these prompts to invoke a specific agent directly. Each prompt tells the agent which skill file and governance docs to read, and what shared-memory files to update.

### Orchestrator Agent
**When to use:** Any multi-step task where you are not sure which specialist should start.

**Prompt:**
```
@orchestrator TASK: <describe the user request>
Read skills/orchestrator.md and AGENT_TEAM.md. Create or update team-memory/current-task.md, then route to the correct specialist agent using the handoff protocol. Stop at every mandatory human gate.
```

**Expected output:**
- Updated `team-memory/current-task.md`
- A handoff command to the next agent

---

### Product Agent
**When to use:** You have a new idea or feature and need validation before building.

**Prompt:**
```
@product-agent TASK: Validate <feature idea>
Read skills/product-agent.md and PRODUCT.md. Search the web for evidence that this problem is real. Write a product brief in product-briefs/YYYYMMDD-feature-name.md, score it using the Cool Project vs. Product Score, and append the decision to team-memory/decision-log.md.
```

**Expected output:**
- `product-briefs/YYYYMMDD-feature-name.md`
- Decision logged in `team-memory/decision-log.md`
- Gate result: PASS (score ≥ 14), FAIL, or ESCALATE

---

### Architect Agent
**When to use:** You need system design, technology choice, or a new ADR.

**Prompt:**
```
@architect-agent TASK: Design architecture for <feature>
Read skills/architect-agent.md and ARCHITECTURE.md. Read the product brief at <path>. Evaluate alternatives, search the web for current best practices, and write ADRs in docs/architecture/adr/NNNN-title.md. Append decisions to team-memory/decision-log.md.
```

**Expected output:**
- `docs/architecture/adr/NNNN-title.md`
- Updated architecture overview if boundaries changed
- Gate result: PASS, FAIL, or ESCALATE

---

### UI/UX Agent
**When to use:** You need a screen, flow, or component design.

**Prompt:**
```
@ui-agent TASK: Design <screen or flow>
Read skills/ui-agent.md, UI_RULES.md, and DESIGN_SYSTEM.md. Read the product brief and ADRs. Produce docs/design/screen-or-flow-name.md with tokens, states, accessibility notes, and an AI-slop audit. Append design decisions to team-memory/decision-log.md.
```

**Expected output:**
- `docs/design/screen-or-flow-name.md`
- Token usage list
- Gate result: PASS, FAIL, or ESCALATE

---

### Security Agent
**When to use:** Any change touching auth, crypto, payments, PII, infra, or before final merge/release.

**Prompt:**
```
@security-agent TASK: Security review for <change>
Read skills/security-agent.md, SECURITY.md, and AI_AGENT_CONSTITUTION.md. Review the artifacts at <paths>. Log risks in team-memory/risks.md. Return PASS, BLOCK, or ESCALATE. BLOCK immediately on any red-line area without documented human approval.
```

**Expected output:**
- Security review comments
- Updated `team-memory/risks.md`
- Gate result: PASS, BLOCK, or ESCALATE

---

### Coder Agent
**When to use:** You have an approved spec and ADR and need implementation.

**Prompt:**
```
@coder-agent TASK: Implement <concern> for <feature>
Read skills/coder-agent.md, CODING_RULES.md, DEVELOPMENT_PROCESS.md, and GIT_WORKFLOW.md. Read the spec/ADR/design docs. Create a branch named feat/<name> or fix/<name>. Implement one concern per PR, keep the diff under 300 lines, run local lint/type/tests, and commit with a Co-Authored-By trailer.
```

**Expected output:**
- Code changes in a short-lived branch
- A PR labeled `ai-generated`
- Gate result: PASS, FAIL, or ESCALATE

---

### Tester Agent
**When to use:** Code is implemented and needs tests or verification.

**Prompt:**
```
@tester-agent TASK: Verify <feature> implementation
Read skills/tester-agent.md and TESTING.md. Read the spec, ADRs, and PR diff. Write behavior-focused tests covering happy path, edge cases, and error paths. Run the test suite and report defects. Gate result: PASS, FAIL, or ESCALATE.
```

**Expected output:**
- New or updated tests
- Test report with defects
- Gate result: PASS, FAIL, or ESCALATE

---

### Reviewer Agent
**When to use:** A PR is ready and needs code review before human/security final gate.

**Prompt:**
```
@reviewer-agent TASK: Review PR <link>
Read skills/reviewer-agent.md, REVIEW_PROCESS.md, and PR_REVIEW.md. Read the PR diff, spec, ADRs, and test report. Verify diff size, labels, CI status, and governance compliance. Post structured comments and return PASS, REQUEST CHANGES, or ESCALATE.
```

**Expected output:**
- Structured review comments
- Review summary
- Gate result: PASS, REQUEST CHANGES, or ESCALATE

---

### Release Agent
**When to use:** You are cutting a release or rollback.

**Prompt:**
```
@release-agent TASK: Prepare release vX.Y.Z
Read skills/release-agent.md and RELEASE.md. Compile release notes, verify all gates, document rollback steps, and prepare monitoring plan. Request explicit human approval before any deploy.
```

**Expected output:**
- Release notes
- Rollback plan
- Release checklist
- Gate result: PASS, FAIL, or ESCALATE

---

### Auditor Agent
**When to use:** Periodic health check or after an incident.

**Prompt:**
```
@auditor-agent TASK: Run <security|quality|performance|architecture|compliance> audit
Read skills/auditor-agent.md and AUDIT.md. Run static analysis, security scans, and review ADRs/decisions against the codebase. Write findings to audits/YYYY-MM-DD-audit-type.md and propose governance updates if systemic gaps are found.
```

**Expected output:**
- `audits/YYYY-MM-DD-audit-type.md`
- Findings with severity and owners
- Gate result: PASS or ESCALATE

---

## Step 5: Run Your First Full Task

### Example: Add a user invitation feature

**You (human):**
> "Orchestrator, start task TSK-2026-0001: add user invitation flow."

**Orchestrator agent does:**
1. Creates `team-memory/current-task.md`.
2. Hands off to **Product Agent**.

**Product Agent does:**
1. Reads [PRODUCT.md](PRODUCT.md).
2. Searches the web for evidence that invitation flows solve a real problem.
3. Writes `product-briefs/2026-07-03-invitation-flow.md`.
4. Scores it using the Cool Project vs. Product Score.
5. If score ≥ 14, hands off to **Architect Agent**.

**Architect Agent does:**
1. Reads [ARCHITECTURE.md](ARCHITECTURE.md).
2. Writes `docs/architecture/adr/0003-invitation.md`.
3. Hands off to **Security Agent**.

**Security Agent does:**
1. Reads [SECURITY.md](SECURITY.md).
2. Reviews the ADR and product brief.
3. Logs risks in `team-memory/risks.md`.
4. If no red lines, hands off to **UI/UX Agent** (if UI) or **Coder Agent**.

**UI/UX Agent does:**
1. Reads [UI_RULES.md](UI_RULES.md) + [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).
2. Produces `docs/design/invitation-screen.md`.
3. Hands off to **Coder Agent**.

**Coder Agent does:**
1. Reads [CODING_RULES.md](CODING_RULES.md), [GIT_WORKFLOW.md](GIT_WORKFLOW.md), [DEVELOPMENT_PROCESS.md](DEVELOPMENT_PROCESS.md).
2. Creates branch `feat/invitation-schema`.
3. Implements one concern per PR.
4. Pushes and hands off to **Tester Agent**.

**Tester Agent does:**
1. Reads [TESTING.md](TESTING.md).
2. Writes behavior-focused tests.
3. Hands off to **Reviewer Agent**.

**Reviewer Agent does:**
1. Reads [REVIEW_PROCESS.md](REVIEW_PROCESS.md) + [PR_REVIEW.md](PR_REVIEW.md).
2. Reviews the PR against all governance docs.
3. Hands off to **Security Agent** for final gate.

**Security Agent (final gate):**
- PASS → hands off to **Release Agent** or human for merge.
- BLOCK → stops workflow, human must resolve.

**Release Agent (if releasing):**
1. Reads [RELEASE.md](RELEASE.md).
2. Prepares release notes and rollback plan.
3. Requests human approval before deploy.

---

## Step 6: Enforce in CI

Add these checks to your CI pipeline:

```yaml
# .github/workflows/governance-gates.yml
name: Governance Gates
on: [pull_request]
jobs:
  governance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Diff size gate
        run: |
          LINES=$(git diff --stat origin/main | tail -1 | awk '{print $4}')
          if [ "$LINES" -gt 500 ]; then echo "PR too large"; exit 1; fi
      - name: Lint / type check / tests
        run: |
          # your language-specific commands
      - name: Security scan
        run: |
          # SAST, dependency audit, secret scan
      - name: Check AI attribution
        run: |
          git log --format=%B origin/main..HEAD | grep -q "Co-Authored-By" || true
```

---

## Step 7: Human Approval Points

Humans MUST approve before:
- Any merge to `main`
- Any security-critical change (auth, crypto, payments, PII, infra)
- Any architecture/technology change
- Any production release
- Any override of the constitution

Never let an agent self-approve.

---

## Step 8: Update the Decision Log

After every significant choice, append to `team-memory/decision-log.md`:

```markdown
## DEC-2026-0042 — Use email-based invitations — 2026-07-03 10:15 IST
**Agent:** @product-agent
**Decision:** Use email-based invitations instead of magic links or SMS.
**Why:** Email is the primary user identifier; SMS adds cost and complexity.
**Tradeoffs:** Lower conversion than SMS; acceptable for MVP.
```

---

## Agent Plugin / Skill Loaders

### Claude Code
```
Read AGENTS.md and AGENT_TEAM.md. For this task, follow the orchestrator workflow, read the relevant governance documents, and update team-memory/current-task.md on every handoff.
```

### Cursor
Paste into `.cursorrules`:
```
You are an agent operating under the rules in AGENTS.md and AI_AGENT_CONSTITUTION.md.
Before any code change, read the relevant governance document.
Produce small PRs, behavior-focused tests, and document decisions.
```

### GitHub Copilot
Add to project instructions:
```
This project uses AI agent governance in AGENTS.md.
All AI-generated code must pass governance gates, be reviewed by a human, and include Co-Authored-By attribution.
```

---

## Common Commands

```bash
# Find all AI-assisted commits
git log --grep="Co-Authored-By"

# Check current task status
cat team-memory/current-task.md

# Review active risks
cat team-memory/risks.md

# List pending reviews
cat team-memory/review-queue.md
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent ignores governance | Load `AGENTS.md` as system prompt; require it to acknowledge reading |
| Giant unreviewable PR | Enforce diff-size gate; break task into stacked branches |
| Agent skips tests | Use AI-TDD: failing test first, then minimal code |
| AI slop UI | Run UI audit against [UI_RULES.md](UI_RULES.md) banned list |
| Security issue | Stop workflow; escalate to human; do not let agent patch autonomously |
| Lost reasoning | Check `team-memory/decision-log.md` and ADRs |

---

## Publish This Stack

To push this governance stack to its own repo and adopt it in other projects, follow [PUSH_GUIDE.md](PUSH_GUIDE.md).

## Next Steps

1. Read [AGENTS.md](AGENTS.md) end-to-end once.
2. Pick one upcoming feature and run it through the workflow.
3. Tune the diff-size limit, coverage threshold, and performance targets to your project.
4. Schedule a monthly audit using [AUDIT.md](AUDIT.md).
