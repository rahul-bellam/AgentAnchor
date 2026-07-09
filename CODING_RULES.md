# CODING_RULES.md — Constant Code Quality

## Purpose
AI-generated code is reverted 41% more often than human-written code within two weeks. [10](https://www.ofashandfire.com/blog/ai-coding-standards-guidelines) This document prevents the most common failure modes: dead code, redundancy, complexity, hallucinated dependencies, and tests that don't test anything.

## Core Rule
**Every line of code must be necessary, understandable, and testable. If an agent cannot explain why a line exists, it must be removed.**

## The Vibe Coding Tax
Common complaints from senior developers:
- "AI writes code that AI has trouble understanding." [11](https://www.reddit.com/r/vibecoding/comments/1su03dk/)
- "Every problem you want it to solve, it translates into 'more code' rather than 'less code'." [12](https://news.ycombinator.com/item?id=48139148)
- "Thousands of lines to accomplish simple tasks." [13](https://medium.com/@kombib/7-brutal-tech-industry-realities-f78bd2305fbd)
- "AI-generated code optimizes for working immediately, not for long-term maintainability." [14](https://medium.com/@addyosmani/vibe-coding-is-not-the-same-as-ai-assisted-engineering-3f81088d5b98)

## Code Quality Rules

### 1. Necessity
#### MUST
- Remove unused imports, variables, functions, and files.
- Delete commented-out code before committing.
- Avoid speculative generality ("we might need this later").
- Keep the codebase smaller after each refactor than before.

#### MUST NOT
- Leave dead code because "it might be useful."
- Add wrapper functions that only call another function.
- Generate boilerplate that is not immediately used.

### 2. Simplicity
#### MUST
- Prefer the simplest solution that satisfies the spec.
- Keep functions small (target ≤ 30 lines, hard limit 60).
- Limit cyclomatic complexity to ≤ 10 for AI-generated code. [15](https://www.ofashandfire.com/blog/ai-coding-standards-guidelines)
- Use early returns to reduce nesting.

#### MUST NOT
- Over-abstract.
- Introduce "frameworks inside frameworks."
- Use meta-programming unless justified by ADR.
- Optimize prematurely.

### 3. Clarity
#### MUST
- Name variables and functions after intent, not implementation.
- Write code that a new team member can understand in one read.
- Add comments only to explain *why*, not *what*.
- Keep comments close to the code they explain and keep them current.

#### MUST NOT
- Use clever one-liners that sacrifice readability.
- Leave generic or auto-generated comments that don't add meaning.
- Use abbreviations or domain shorthand without context.

### 4. Consistency
#### MUST
- Follow the existing patterns in the file and project.
- Use the project's linter and formatter without overrides.
- Run static analysis locally before pushing.

#### MUST NOT
- Mix different styles in the same module.
- Introduce a new pattern because it's "cleaner" without ADR.

### 5. Dependencies
#### MUST
- Prefer existing utilities over new libraries.
- Vet any new dependency for maintenance, security, and license.
- Pin versions and record the rationale.

#### MUST NOT
- Add a dependency for a function that can be written in 20 lines.
- Install packages that the agent hallucinated (verify on the registry first).
- Use git dependencies, remote tarballs, or install scripts without senior review. [16](https://github.com/orgs/community/discussions/182197)

## Database Operations
### MUST
- Present a structured risk assessment to the human before any destructive database operation (per AI_AGENT_CONSTITUTION.md Rule 12).
- Prefer additive changes (new columns, new tables) over destructive ones (drop, truncate, delete).
- Write migrations as reversible where possible — include a `down` migration.
- Test migrations against a copy of production data before running on production.
- Lock the migration to a specific point in time — no open-ended "run this script until complete."

### MUST NOT
- Drop a column or table without verifying nothing depends on it.
- Delete data without first confirming a recent, verified backup exists.
- Run `DELETE` or `UPDATE` without a `WHERE` clause (unless truncating with explicit approval).
- Alter production data without a logged approval in `team-memory/decision-log.md`.
- Assume a migration is safe because it worked on a local database with 10 rows.

## Hallucination Defense
- Verify every import, function name, and API signature before committing.
- If a package name looks unfamiliar, check the registry.
- Never trust that "this library has a function for that."
- Run the build and tests after every change.

## Refactoring Rules
- Refactor only with a goal: reduce complexity, remove duplication, or clarify intent.
- Refactor in small, behavior-preserving steps.
- Each refactor commit must pass the full test suite.
- Do not mix refactoring and feature changes in the same PR.

## Static Analysis Checklist
Before any PR, the agent MUST confirm:
- [ ] Linter passes with zero warnings (or explicit, reviewed suppressions).
- [ ] Type checker passes.
- [ ] Complexity metrics are within limits.
- [ ] No dead code detected.
- [ ] No secrets or credentials in code.
- [ ] No SQL injection, eval, or unsafe deserialization patterns.

## Code Review Pre-Flight
Before requesting review, the agent MUST:
1. Re-read the diff as if reviewing someone else's code.
2. Explain every deletion and every non-obvious addition.
3. Confirm tests cover new behavior, not just lines.
4. Verify no AI slop patterns (see [UI_RULES.md](UI_RULES.md)) where applicable.
