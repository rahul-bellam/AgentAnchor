# PR_REVIEW.md — Pull Request Standards

## Purpose
PRs are the primary checkpoint for quality. This document defines how PRs are structured, reviewed, and merged.

## Core Rule
**A PR is a unit of reviewable intent. If it cannot be reviewed in under 15 minutes, it is too big.**

## PR Size Limits
Per AI_AGENT_CONSTITUTION.md Rule 6:
- Target: ≤ 300 changed lines.
- Hard limit: 500 changed lines.
- If a task exceeds the limit, split it into stacked PRs. [28](https://www.buildmvpfast.com/blog/git-workflow-ai-assisted-development-agent-commits-2026)

## PR Description Template
```markdown
## What
One-paragraph summary of the change.

## Why
Link to issue / spec / ADR. Explain the problem being solved.

## How
Key implementation decisions and trade-offs.

## Testing
- Unit tests added/updated
- Integration tests run
- Manual verification steps

## Security / Performance Notes
Any risks or special considerations.

## Screenshots (UI only)
Before/after if applicable.
```

## Required Labels
- `ai-generated` — any PR containing AI-generated code.
- `security` — touches auth, crypto, payments, PII handling, infra.
- `performance` — touches hot paths or resource usage.
- `breaking` — changes public API or behavior.
- `ui` — changes user interface.

## Review Requirements

### Standard PR
- 1 human reviewer.
- CI passes.

### AI-Generated PR
- `ai-generated` label.
- 1 additional reviewer OR higher coverage threshold. [29](https://github.com/orgs/community/discussions/182197)
- Security scan passes.

### Security-Critical PR
- 2 senior reviewers.
- Security team approval.
- Manual verification.

### Performance-Critical PR
- Performance benchmark comparison.
- Review by performance owner.

## Review Steps
1. Author self-reviews the diff.
2. Automated checks run.
3. Reviewer examines intent, correctness, maintainability, security, performance.
4. Author addresses comments.
5. Reviewer re-checks.
6. Approver merges.

## Merge Rules
- Only squash or merge if commits are clean.
- Delete branch after merge.
- Verify post-merge CI on main.

## Agent Rules
### MUST
- Fill out the PR template completely.
- Attach the correct labels.
- Ensure CI passes before requesting review.
- Respond to review comments with code changes or explanations.

### MUST NOT
- Request review on a draft PR.
- Argue with reviewers using generated excuses.
- Merge its own PR.
