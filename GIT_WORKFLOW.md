# GIT_WORKFLOW.md — Source Control Discipline

## Purpose
Git history is the narrative of the project. Vibe coding often produces messy, unreviewable diffs. This document keeps history clean, attributable, and reversible.

## Core Rule
**Every change flows through a short-lived branch, a PR, and human review. No direct pushes to protected branches.**

## Branching Model

### Protected Branches
- `main` — production-ready code.
- `release/*` — release candidates.
- No direct commits. Only merge via PR.

### Feature Branches
- Prefix: `feat/`, `fix/`, `refactor/`, `docs/`, `security/`, `agent/`
- Must be short-lived (< 1 week ideally).
- Must be stacked if the feature spans multiple concerns. [25](https://www.reddit.com/r/ExperiencedDevs/comments/1rqwfjj/)

### Agent Branches
- Prefix: `agent/<task-name>-<date>`
- One agent task per branch.
- Use git worktrees for parallel agent work to avoid file lock conflicts. [26](https://www.buildmvpfast.com/blog/git-workflow-ai-assisted-development-agent-commits-2026)

## Commit Rules

### MUST
- Use conventional commits: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `security:`, `perf:`.
- Write commit messages in plain English describing the change.
- Reference issue/ticket numbers.
- Add `Co-Authored-By: <Model> <model@example.com>` trailer for AI-assisted commits. [27](https://www.buildmvpfast.com/blog/git-workflow-ai-assisted-development-agent-commits-2026)

### MUST NOT
- Commit broken code.
- Use vague messages like "fix stuff" or "WIP."
- Squash meaningful history unless the PR is approved for squash.

## Commit Message Template
```
feat: add user invitation flow

- Add invitation repository and service
- Send email via notification service
- Validate expiry and reuse

Refs: #123
Co-Authored-By: Claude Opus 4 <claude@anthropic.com>
```

## Stacked Branch Workflow
For multi-step features:
1. `feat/name-schema` → `main`
2. `feat/name-models` → `feat/name-schema`
3. `feat/name-service` → `feat/name-models`
4. `feat/name-api` → `feat/name-service`
5. `feat/name-ui` → `feat/name-api`

Merge in order. Rebase stacked branches when the base changes.

## Agent Workflow Rules
### MUST
- Create a branch before any code change.
- Commit working code before large agent operations.
- Push frequently to remote for backup.
- Keep PRs small and reviewable.

### MUST NOT
- Push directly to `main` or `release/*`.
- Mix unrelated concerns in one branch.
- Leave long-lived branches stale.

## Pre-Push Checklist
- [ ] Branch is up to date with target.
- [ ] Commits are atomic and well-described.
- [ ] No secrets in diff.
- [ ] CI passes locally if feasible.
