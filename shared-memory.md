# Shared Memory Protocol

## Purpose
Agents have limited context windows. Shared memory files provide a durable, structured record of the current task, decisions, risks, and review queue. Every agent reads and writes these files.

## File Locations
All files live in `team-memory/`:
- `current-task.md`
- `decision-log.md`
- `feature-plan.md`
- `risks.md`
- `review-queue.md`

## current-task.md
Single source of truth for the active task.

```markdown
# Current Task

**Task ID:** TSK-2026-0001
**Title:** Add user invitation flow
**Requested by:** @product-owner
**Priority:** High
**Status:** In Progress
**Current Agent:** @coder-agent
**Started:** 2026-07-03 10:00 IST
**Last Updated:** 2026-07-03 11:30 IST

## Request
Allow existing users to invite new users via email.

## Acceptance Criteria
- [ ] User can enter an email address
- [ ] System sends invitation email
- [ ] Invitation expires after 7 days
- [ ] Existing user cannot invite themselves

## Related Documents
- [PRODUCT.md](PRODUCT.md)
- docs/product-briefs/2026-07-03-invitation-flow.md
- docs/architecture/adr/0003-invitation.md

## Completed Gates
- [x] Product validation
- [x] Architecture design
- [ ] UI design
- [ ] Security review
- [ ] Implementation
- [ ] Testing
- [ ] Code review
- [ ] Release prep

## Blockers
None.

## Notes
<append-only notes>
```

## decision-log.md
Append-only log of decisions made during the task. Also records human approvals for red-line areas — once logged, agents may proceed without re-escalating within the same task (per AI_AGENT_CONSTITUTION.md Rule 5).

```markdown
# Decision Log

## DEC-2026-0042 — Use email-based invitations — 2026-07-03 10:15 IST
**Agent:** @product-agent
**Decision:** Use email-based invitations instead of magic links or SMS.
**Why:** Email is the primary user identifier; SMS adds cost and complexity.
**Tradeoffs:** Lower conversion than SMS; acceptable for MVP.

## DEC-2026-0043 — Store invitations in PostgreSQL — 2026-07-03 10:45 IST
**Agent:** @architect-agent
**Decision:** Store invitation records in existing PostgreSQL database.
**Why:** Reuses existing infrastructure; no new storage system needed.
**Tradeoffs:** Must write migration.

## APPROVAL-2026-0001 — Human approved login auth implementation — 2026-07-09 14:00 IST
**Granted by:** @user
**Scope:** Authentication flow per ADR-0004. Covers login endpoint, session creation, password hashing.
**Valid for:** Task TSK-2026-0042
**Status:** active
```

## feature-plan.md
The decomposed plan for the current feature.

```markdown
# Feature Plan: User Invitation Flow

## Out of Scope
- Bulk invitations
- Invitation analytics
- Admin controls

## Tasks
| Order | Branch | Agent | Contains | Status |
|---|---|---|---|---|
| 1 | feat/invite-schema | @coder-agent | DB schema + migration | Done |
| 2 | feat/invite-model | @coder-agent | Domain model + validation | In Progress |
| 3 | feat/invite-service | @coder-agent | Business logic | Pending |
| 4 | feat/invite-api | @coder-agent | API handlers | Pending |
| 5 | feat/invite-ui | @ui-agent | Screen integration | Pending |
```

## risks.md
Active risks and mitigations.

```markdown
# Active Risks

| ID | Risk | Severity | Owner | Mitigation | Status |
|---|---|---|---|---|---|
| R-001 | Invitation token could be guessable | High | @security-agent | Use cryptographically secure random tokens | Open |
| R-002 | Email delivery failures not handled | Medium | @coder-agent | Add retry queue and dead-letter logging | Open |
```

## review-queue.md
Pending and completed reviews.

```markdown
# Review Queue

## Pending
- PR #42: feat/invite-schema — @reviewer-agent

## Completed
- PR #41: feat/auth-middleware — Approved by @reviewer-agent
```

## Agent Rules
### MUST
- Read `current-task.md` before starting work.
- Append decisions to `decision-log.md` with timestamp.
- Update `current-task.md` status and blockers before handoff.
- Log new risks in `risks.md` immediately.
- Add PRs to `review-queue.md`.

### MUST NOT
- Overwrite decision log entries; append only.
- Delete risk entries; mark as mitigated instead.
- Leave the current task file stale after a handoff.
