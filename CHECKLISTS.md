# CHECKLISTS.md — Pre-Flight, Pre-Review, Pre-Release

## Purpose
Checklists convert rules into repeatable actions. Agents must run the relevant checklist before moving to the next phase.

## 1. Pre-Task Checklist
Before starting any work:
- [ ] I have read [AGENTS.md](AGENTS.md) and the relevant domain documents.
- [ ] The task is linked to an approved spec, issue, or product brief.
- [ ] I understand the user intent, not just the literal prompt.
- [ ] I understand how every file I am about to change works and what it connects to (per AI_AGENT_CONSTITUTION.md Rule 11).
- [ ] I have identified security, performance, and compliance implications.
- [ ] The task is small enough for one reviewable PR.

## 2. Pre-Implementation Checklist
Before writing code:
- [ ] The spec or ADR exists and is approved.
- [ ] The acceptance criteria are clear.
- [ ] Edge cases and error cases are documented.
- [ ] Design tokens/components are identified for UI work.
- [ ] A test plan exists.

## 3. Pre-Commit Checklist
Before committing:
- [ ] The code compiles / builds.
- [ ] Linter and formatter pass with zero warnings.
- [ ] Type checker passes.
- [ ] No dead code, commented code, or unused imports.
- [ ] No secrets in code or config.
- [ ] Commit message follows conventional commit format.
- [ ] `Co-Authored-By` trailer added for AI assistance.

## 4. Pre-Push Checklist
Before pushing:
- [ ] Branch is correctly named and based on the right target.
- [ ] All tests pass locally.
- [ ] Diff is within limits per AI_AGENT_CONSTITUTION.md Rule 6 (≤ 500 changed lines).
- [ ] No merge conflicts.
- [ ] PR description drafted.

## 5. Pre-Review Checklist
Before requesting review:
- [ ] PR template is complete.
- [ ] Correct labels applied (`ai-generated` if applicable).
- [ ] CI passes.
- [ ] Diff reviewed by the agent as if it were someone else's code.
- [ ] Every non-obvious change is explained.
- [ ] UI changes include screenshots.
- [ ] Security-sensitive changes are flagged.

## 6. Pre-Merge Checklist
Before merging:
- [ ] All blocking review comments resolved.
- [ ] CI passes on the latest commit.
- [ ] Security scan passes.
- [ ] Test coverage meets thresholds.
- [ ] Diff size is within limits.
- [ ] No unresolved TODOs or FIXMEs.

## 6b. Pre-Migration Checklist
Before running any database migration that modifies or deletes data:
- [ ] Risk assessment presented to human (per AI_AGENT_CONSTITUTION.md Rule 12) — what is deleted, irreversibility, downstream impact, estimated data loss.
- [ ] Human has explicitly approved after reviewing risks.
- [ ] Backup exists and is verified.
- [ ] Migration has a reversible `down` script.
- [ ] Migration tested against a production-data copy.
- [ ] Approval logged in `team-memory/decision-log.md`.

## 7. Pre-Release Checklist
Before release:
- [ ] All planned PRs merged.
- [ ] Release notes written.
- [ ] Security and performance scans pass.
- [ ] Database migrations are safe.
- [ ] Feature flags configured.
- [ ] Monitoring and alerting active.
- [ ] Rollback plan documented and tested.
- [ ] On-call owner assigned.

## 8. Pre-Audit Checklist
Before an audit:
- [ ] Architecture docs are current.
- [ ] ADRs are organized and up to date.
- [ ] Security scan reports available.
- [ ] Performance metrics exported.
- [ ] Test coverage report generated.
- [ ] Dependency inventory exported.
