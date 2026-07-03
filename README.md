# AI Agent Governance Stack

A strict, production-ready governance system for teams building software with AI agents. This repo turns "vibe coding" into **agentic engineering**: spec-driven, review-gated, security-first, and human-accountable.

## Why This Exists

AI agents write code fast, but they also:
- Generate code nobody understands three months later
- Introduce security vulnerabilities in ~45% of samples (Veracode, 2025)
- Ship the same purple-gradient, Inter-font UI everywhere
- Produce giant, unreviewable PRs
- Skip architecture, tests, and rollback planning

This repo fixes that by giving your agents a rulebook, a team structure, and a decision trail.

## What's Inside

| File | Purpose |
|---|---|
| [AGENTS.md](AGENTS.md) | Master router — tells agents which rules to read |
| [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) | Non-negotiable rules that override everything |
| [AGENT_TEAM.md](AGENT_TEAM.md) | Multi-agent team skill: orchestrator, coder, tester, reviewer, security, etc. |
| [CLAUDE.md](CLAUDE.md) | Claude Code auto-loaded instructions |
| [.cursorrules](.cursorrules) | Cursor auto-loaded rules |
| [.clinerules](.clinerules) | Cline / Roo Code auto-loaded rules |
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | GitHub Copilot / Codex Agent instructions |
| [SKILL_USAGE.md](SKILL_USAGE.md) | How other people use this as an agent skill |
| [PUSH_GUIDE.md](PUSH_GUIDE.md) | How to publish this stack and adopt it in other repos |
| [.github/workflows/governance-gates.yml](.github/workflows/governance-gates.yml) | CI gates for diff size, AI attribution, and governance docs |
| [PRODUCT.md](PRODUCT.md) | Validate ideas before writing code |
| [DOCUMENTATION.md](DOCUMENTATION.md) | Single chronological decision log |
| [ARCHITECTURE.md](ARCHITECTURE.md) | ADRs, boundaries, maintainability rules |
| [DEVELOPMENT_PROCESS.md](DEVELOPMENT_PROCESS.md) | Spec-driven workflow with web-search alternatives review |
| [CODING_RULES.md](CODING_RULES.md) | Dead code, complexity, redundancy, dependency rules |
| [UI_RULES.md](UI_RULES.md) | Avoid the AI look |
| [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) | Tokens, components, patterns |
| [SECURITY.md](SECURITY.md) | Red lines, scanning, compliance |
| [PERFORMANCE.md](PERFORMANCE.md) | Footprint and latency targets |
| [TESTING.md](TESTING.md) | Behavior-focused AI-TDD |
| [REVIEW_PROCESS.md](REVIEW_PROCESS.md) + [PR_REVIEW.md](PR_REVIEW.md) | Human review protocol |
| [AUDIT.md](AUDIT.md) | Senior-team audit process |
| [RELEASE.md](RELEASE.md) | Safe release and rollback |
| [GIT_WORKFLOW.md](GIT_WORKFLOW.md) | Branch/commit discipline |
| [ANDROID_RULES.md](ANDROID_RULES.md) | Jetpack Compose / Kotlin specifics |
| [CHECKLISTS.md](CHECKLISTS.md) | Pre-flight, pre-review, pre-release checklists |
| [DEFINITION_OF_DONE.md](DEFINITION_OF_DONE.md) | What "done" actually means |
| [VALIDATION.md](VALIDATION.md) | Evidence for the rules |

## Quick Start

See [QUICKSTART.md](QUICKSTART.md) for:
- How to install this as an agent skill
- How to run the multi-agent team
- How to plug it into Cursor, Claude Code, GitHub Copilot, or any generic agent
- A first task walkthrough

## Core Principles

1. **Agents propose; humans approve.**
2. **Spec before code.**
3. **Small, reviewable changes.**
4. **Security is non-negotiable.**
5. **Document why, not just what.**
6. **Every decision is traceable.**

## Who This Is For

- Startups shipping production code with AI assistance
- Teams tired of debugging AI slop
- Engineering managers who need guardrails, not bottlenecks
- Anyone building under EU AI Act, SOC 2, HIPAA, or GDPR pressure

## Status

Version: 1.0.0  
Last validated: 2026-07-03  
Review cycle: Every 2 weeks or after any production incident

## License

This governance stack is a living operational document. Adapt it to your team, enforce it in CI, and update it as your product matures.
