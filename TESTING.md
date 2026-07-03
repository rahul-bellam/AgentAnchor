# TESTING.md — Trust Through Verification

## Purpose
AI-generated tests often pass without testing anything: they assert implementation details, use mocks that hide real behavior, or skip edge cases. [22](https://www.reddit.com/r/ClaudeAI/comments/1n5i7is/) This document makes tests a real safety net.

## Core Rule
**Tests define behavior, not implementation. A test that cannot fail meaningfully is worse than no test.**

## Testing Philosophy
- Use **AI-TDD**: write or verify a failing test first, then generate minimal code to pass it. [23](https://www.reddit.com/r/ChatGPTCoding/comments/1jwzpq7/)
- Keep tests small, behavior-focused, and deterministic.
- Avoid tests that mirror the implementation.
- Treat tests as living documentation of the contract.

## Required Test Levels

### 1. Unit Tests
- Target pure functions and domain logic.
- One logical assertion per test.
- Cover happy path, boundaries, and error cases.
- Do not mock what you don't own unless necessary.

### 2. Integration Tests
- Verify components interact correctly.
- Use real dependencies where feasible (test DB, HTTP server).
- Cover serialization, repository calls, and API contracts.

### 3. Contract / API Tests
- Validate request/response schemas.
- Cover validation errors and status codes.
- Document public API behavior.

### 4. End-to-End Tests
- Cover critical user journeys.
- Use resilient selectors (test IDs, semantic roles).
- Run against staging or ephemeral environments.

### 5. Visual / Accessibility Tests (UI)
- Catch unintended UI regressions.
- Verify contrast and screen-reader labels.

## Agent Rules

### MUST
- Write tests before or alongside implementation.
- Structure tests around behavior, not method names.
- Include edge cases: nulls, empties, max lengths, timeouts, failures.
- Make tests fail first to prove they catch real defects.
- Use test IDs and semantic selectors, not brittle CSS/XPath.
- Keep tests fast and deterministic.

### MUST NOT
- Write tests that just confirm the code does what the code does.
- Skip tests because "it's obvious."
- Use `assert(true)` or equivalent to force a pass.
- Write tests with excessive mocking that hide real behavior.
- Leave skipped or commented tests in the codebase.

## Coverage Policy
- Minimum line coverage: 70% for new code.
- Critical paths (auth, payments, data integrity) require 90%+ coverage.
- Coverage is a guardrail, not a goal. A 100% covered bad test suite is still bad.

## Test Quality Checklist
Every test must:
- [ ] Have a descriptive name that explains the behavior.
- [ ] Set up only what it needs.
- [ ] Assert on outcome, not implementation.
- [ ] Fail if the behavior regresses.
- [ ] Run in isolation.
- [ ] Complete in under 1 second (unit) or under 30 seconds (integration).

## Anti-Patterns
- **The mirror test:** asserts that `foo()` calls `bar()` without checking the result.
- **The mock fortress:** every dependency is mocked, so nothing real is tested.
- **The false positive:** test passes even when the code is broken.
- **The snapshot graveyard:** huge snapshots that hide real changes.

## Continuous Testing
- All tests run on every PR.
- Flaky tests are quarantined and fixed within 24 hours.
- Nightly runs include full E2E and performance suites.
