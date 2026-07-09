# INCIDENT_RESPONSE.md — When AI-Generated Code Goes Wrong

## Purpose
AI agents generate code confidently but incorrectly. Studies show 45% of AI-generated code contains OWASP Top 10 vulnerabilities, and 7.2% of AI-assisted deployments decrease delivery stability. This document defines the protocol when that code reaches production and fails.

## Core Rule
**Speed of recovery matters more than blame. Every incident is a governance signal, not a failure.**

## Severity Levels

| Level | Label | Definition | Response Time |
|-------|-------|------------|---------------|
| S1 | Critical | Data breach, service outage, payment failure, auth bypass | Immediate, < 1hr |
| S2 | High | Feature broken for many users, PII exposed to wrong users | < 4hr |
| S3 | Medium | Feature broken for subset of users, degraded performance | < 24hr |
| S4 | Low | Cosmetic issue, minor functionality, no user impact | Next sprint |

## Incident Response Steps

### 1. Detect & Classify
- Identify the severity level.
- If S1: immediately halt all agent deployments. Notify the on-call engineer.
- If the incident source is suspected AI-generated code, flag with `ai-incident` label.

### 2. Contain
- S1/S2: rollback the offending change using `RELEASE.md` rollback procedure.
- If rollback is not possible, feature-flag the code path to disabled.
- Do NOT let an agent diagnose or patch a live S1/S2 incident autonomously.

### 3. Triage
- Determine whether the root cause is AI-generated, human-written, or configuration.
- Check: was the code reviewed? Did it pass security scans? Was the prompt reviewed?
- Log findings in `team-memory/decision-log.md` with tag `incident`.

### 4. Patch
- Fix with human-authored or human-guided code. Agents may assist only under direct human supervision.
- The fix must include a regression test that would have caught the issue.
- The fix must pass all governance gates before deployment.

### 5. Post-Incident Review (PIR)
Within 5 business days of an S1/S2 incident, complete a PIR:

```markdown
## PIR-YYYY-NNNN — <Title>
**Date:** YYYY-MM-DD
**Severity:** S1/S2/S3/S4
**Source:** AI-generated / Human / Configuration / Unknown

### What happened
<Summary of the incident, timeline, and impact>

### Root cause
<What specifically went wrong>

### Why governance did not catch this
- [ ] Was the relevant governance document read by the agent?
- [ ] Was code review bypassed or rubber-stamped?
- [ ] Did security scans fail to detect the issue?
- [ ] Was the change too large to review effectively?
- [ ] Was the prompt ambiguous or missing security context?

### Action items
| Action | Owner | Deadline |
|--------|-------|----------|
| <Fix the root cause> | | |
| <Update governance docs if gap found> | | |
| <Add scan rule or test> | | |

### Governance change
- [ ] This incident reveals a gap in `SECURITY.md`
- [ ] This incident reveals a gap in `AI_AGENT_CONSTITUTION.md`
- [ ] This incident reveals a gap in `CODING_RULES.md`
- [ ] This incident reveals a gap in `REVIEW_PROCESS.md`
- [ ] No governance change needed
```

### 6. Governance Tuning
If the PIR reveals a governance gap:
1. Update the relevant governance document(s).
2. Amend CI gates if a scan or check would have caught the issue.
3. Communicate the change to the team.
4. Log the governance update in `team-memory/decision-log.md`.

## Kill Switch Procedure

If an agent is producing bad code faster than it can be reviewed:

1. **Halt all agent activity** — Stop all AI-assisted PRs and deploys.
2. **Identify the pattern** — Review recent agent-generated changes for the defect pattern.
3. **Update rules** — Add explicit prohibitions or requirements in the relevant governance doc.
4. **Scan backlog** — Run scans on all unmerged agent PRs for the same pattern.
5. **Resume with tighter gates** — Require additional review step for the affected domain.

Invoke via:
> @human KILL-SWITCH: All agent activity halted pending review of <pattern>. Reason: <brief explanation>.

## Agent Rules

### MUST
- If you detect a potential incident in agent-generated code (even pre-merge), escalate immediately.
- Include incident reference in any related commit messages or PRs.
- Update `team-memory/risks.md` when you identify a new failure mode.

### MUST NOT
- Attempt to silently patch an incident without logging it.
- Blame the previous agent or developer in incident documentation.
- Dismiss a finding as "not my code" — governance is shared.

## Communication Template

For S1/S2 incidents, post to the team channel:

```
🚨 INCIDENT: <S1/S2> — <Brief title>
Impact: <what is broken, how many users affected>
Source: AI-generated / Human / Config
Action: Rolled back / Feature-flagged / Patching
Lead: @<on-call>
PIR scheduled: YYYY-MM-DD
```

## Related Documents
- [RELEASE.md](RELEASE.md) — Rollback procedure
- [SECURITY.md](SECURITY.md) — Security incident response
- [AUDIT.md](AUDIT.md) — Post-incident audit process
- [CHECKLISTS.md](CHECKLISTS.md) — Pre-release checklist
