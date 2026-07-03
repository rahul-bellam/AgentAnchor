# DEFINITION_OF_DONE.md — When Is It Actually Done?

## Purpose
"It works on my machine" and "tests pass" are not done. This document defines the complete standard for completing a task, feature, or release.

## Core Rule
**Done means the change is safe to leave in production without further attention.**

## Task-Level Definition of Done
A task is done when ALL of the following are true:

### Implementation
- [ ] Code implements the approved spec.
- [ ] Code follows [CODING_RULES.md](CODING_RULES.md) and domain-specific rules.
- [ ] No dead code, duplication, or unexplained complexity.
- [ ] State management follows the project's architecture.

### Quality
- [ ] Unit tests written and passing.
- [ ] Integration tests written and passing where applicable.
- [ ] Static analysis passes with zero warnings (or reviewed suppressions).
- [ ] Type checker passes.
- [ ] Code reviewed and approved by a human.

### Documentation
- [ ] Spec/ADR updated if the implementation revealed gaps.
- [ ] Code comments explain why, not what.
- [ ] README or developer docs updated if behavior changed.
- [ ] API docs updated if contracts changed.

### UI / UX (if applicable)
- [ ] UI matches [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md).
- [ ] No AI slop tells (see [UI_RULES.md](UI_RULES.md)).
- [ ] Screenshots reviewed.
- [ ] Accessibility checks pass.

### Security
- [ ] No secrets in code.
- [ ] Input validated at boundaries.
- [ ] Security scan passes.
- [ ] If touching sensitive areas, security review passed.

### Performance
- [ ] Performance targets met or explicitly accepted.
- [ ] No main-thread blocking.
- [ ] No unbounded memory growth.

### Operations
- [ ] Feature flags configured if partially released.
- [ ] Monitoring / logging added for critical paths.
- [ ] Rollback considerations documented for release-bound changes.

## Feature-Level Definition of Done
A feature is done when:
- All tasks meet the task-level definition.
- End-to-end tests pass.
- Acceptance criteria verified.
- Product owner signs off.
- Documentation is complete.
- Release notes entry drafted.

## Release-Level Definition of Done
A release is done when:
- All features in the release are done.
- Release candidate passes full test suite.
- Security and performance audits pass.
- Rollback plan is tested.
- Release notes are published.
- On-call owner is briefed.
- Post-release monitoring shows stable metrics for the defined period.

## Anti-Definitions of Done
The following do NOT mean done:
- "It compiles."
- "The tests pass." (without verifying test quality)
- "It looks good in the preview."
- "I ran it locally."
- "The agent said it's done."

## Agent Accountability
Agents must produce evidence for each checklist item. A task is not closed by the agent; it is closed by the human owner after verifying evidence.
