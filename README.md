# AgentAnchor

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
| [.cursorrules](.cursorrules) | Cursor rules (legacy format) |
| [.cursor/rules/agent-anchor.mdc](.cursor/rules/agent-anchor.mdc) | Cursor project rules (new .mdc format) |
| [.clinerules](.clinerules) | Cline / Roo Code auto-loaded rules |
| [.github/copilot-instructions.md](.github/copilot-instructions.md) | GitHub Copilot / Codex Agent instructions |
| [.github/workflows/governance-gates.yml](.github/workflows/governance-gates.yml) | CI gates for diff size, AI attribution, security scans, and governance docs |
| [INCIDENT_RESPONSE.md](INCIDENT_RESPONSE.md) | Incident response, kill switch, and post-mortem protocol |
| [AI_MODEL_GOVERNANCE.md](AI_MODEL_GOVERNANCE.md) | Approved models, providers, data classification, and compliance |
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

## Adopt in 5 Minutes

```bash
# 1. Copy everything into your project
cp -r AgentAnchor/* /your-project/
cd /your-project

# 2. Add the CI gate (one file, zero config)
#    .github/workflows/governance-gates.yml already exists — uncomment your stack

# 3. Tell your AI agent to read AGENTS.md first
#    For Cursor:     .cursor/rules/agent-anchor.mdc loads automatically
#    For Claude:     CLAUDE.md loads automatically
#    For Copilot:    .github/copilot-instructions.md loads automatically
#    For any agent:  paste "Read AGENTS.md" as your system prompt

# 4. Start your first task
#    See QUICKSTART.md for a full walkthrough
```

**Week 1 enforcement (start here, add more later):**
- `Co-Authored-By` trailer on AI commits
- PR size ≤ 500 lines (per AI_AGENT_CONSTITUTION.md Rule 6)
- Agent must read `AGENTS.md` before coding

**Week 2+:** Enable security scans, require spec before code, run the multi-agent team.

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

Version: 1.1.0  
Last validated: 2026-07-09  
Review cycle: Every 2 weeks or after any production incident

## License

MIT — see [LICENSE](LICENSE) for details.

This governance stack is a living operational document. Adapt it to your team, enforce it in CI, and update it as your product matures.
