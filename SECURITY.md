# SECURITY.md — Strictly No Compromise

## Purpose
AI agents confidently generate insecure code. Studies show **25–45%** of AI-generated code contains security vulnerabilities depending on methodology, with Veracode's large 2025 study of 100+ LLMs across 80 tasks finding **45%** contain OWASP Top 10 flaws. AI-assisted developers also commit 3–4× faster but introduce security findings at **10×** the rate of non-AI peers. [18](https://www.paperclipped.de/en/blog/ai-generated-code-security-vulnerabilities/) [19](https://hackernoon.com/dawnguard-raises-63m-led-by-bnvt-capital-as-ai-code-vulnerabilities-jump-13x-in-a-quarter) This document is non-negotiable.

## Core Rule
**Security is not a feature. It is a precondition for shipping. Any conflict between security and speed is resolved in favor of security.**

## Critical Ban List
The following are **never** generated or modified by an agent without senior engineering review and explicit approval. Once approval is logged in `team-memory/decision-log.md`, the agent may proceed with files covered by that approval without re-escalating (per AI_AGENT_CONSTITUTION.md Rule 5):

1. Authentication and authorization flows
2. Cryptography (hashing, encryption, signing, randomness)
3. Payment processing
4. Session management
5. Password handling
6. API keys, secrets, or credential storage
7. Database migrations that touch PII
8. Public API input validation boundaries
9. Infrastructure / Terraform / CloudFormation / Kubernetes manifests
10. CORS, CSP, or security headers
11. Database schema changes that delete, drop, truncate, or reset data (see AI_AGENT_CONSTITUTION.md Rule 12)
12. Data deletion or bulk destruction operations

## Mandatory Security Practices

### Input Handling
- Validate and sanitize all external input at the boundary.
- Use parameterized queries / ORM; never concatenate SQL.
- Reject unexpected types, lengths, and encodings early.
- Treat all user input as untrusted, including file uploads.

### Secrets
- Secrets are never hardcoded.
- Secrets are never logged.
- Secrets are injected via environment or a secrets manager.
- `.env` files and credential files are in `.gitignore`.

### Dependencies
- Verify every package on the registry before installation.
- Run `npm audit`, `pip-audit`, `cargo audit`, or equivalent.
- Pin versions. Record rationale for new dependencies.
- Never install packages with install scripts or post-build hooks without review.

### Auth
- Use established libraries (e.g., OAuth2/OIDC providers, bcrypt/Argon2).
- Never roll custom crypto or session schemes.
- Enforce MFA where appropriate.
- Principle of least privilege for all roles.

### Data
- Encrypt data at rest and in transit.
- Minimize PII collection.
- Define data retention and deletion policies.
- Classify data: public, internal, confidential, secret.

### Infrastructure
- Security groups / firewalls default-deny.
- Public exposure is intentional and documented.
- State files and manifests are scanned before apply.

## Scanning Requirements
Every PR MUST pass:
- Static Application Security Testing (SAST)
- Dependency vulnerability scan
- Secret scan (e.g., GitHub secret scanning, TruffleHog, Gitleaks)
- CodeQL or equivalent for compiled languages
- For web: OWASP ZAP or equivalent DAST on staging

## Agent Rules

### MUST
- Treat security-critical modules as red-line areas.
- Stop and escalate when asked to touch banned areas.
- Write tests for security boundaries (auth, validation, authorization).
- Log security events without logging sensitive data.
- Use security linters (Bandit, ESLint security, SonarQube).

### MUST NOT
- "Just make it work" for auth, crypto, or payments.
- Trust client-side validation.
- Add CORS `*` to fix frontend errors.
- Disable security headers to resolve issues.
- Store secrets in code, config files, or logs.

## Incident Response
If a security issue is found:
1. Stop deployment.
2. Assess scope and impact.
3. Patch with senior review.
4. Rotate affected credentials.
5. Document in incident log.
6. Post-incident review within 5 business days.

## OWASP Agentic Top 10 Mapping

This governance stack maps to the OWASP Agentic Top 10 (2026) to ensure coverage of known AI agent risks:

| # | Risk | Covered In |
|---|------|------------|
| AM1 | Prompt injection | `ARCHITECTURE.md` — input validation; `CODING_RULES.md` — sanitization |
| AM2 | Agent-to-agent data leakage | `AI_MODEL_GOVERNANCE.md` — data classification |
| AM3 | Insecure agent delegation | `AGENT_TEAM.md` — handoff protocol; `SHARED_MEMORY.md` — context boundaries |
| AM4 | Excessive agency | `AI_AGENT_CONSTITUTION.md` — Rule 1: human authority; `SECURITY.md` — red-line areas |
| AM5 | Unauthorized tool access | `SECURITY.md` — secrets management; `CODING_RULES.md` — dependency discipline |
| AM6 | Agent hallucination of tools | `TESTING.md` — behavior-focused tests; `CODING_RULES.md` — verifiability |
| AM7 | Poisoned training data | `AI_MODEL_GOVERNANCE.md` — model evaluation criteria |
| AM8 | Agent ID confusion | `AI_AGENT_CONSTITUTION.md` — Rule 7: provenance; `GIT_WORKFLOW.md` — Co-Authored-By |
| AM9 | Non-deterministic output | `AI_AGENT_CONSTITUTION.md` — Rule 8: design over vibe |
| AM10 | Agent supply chain | `SECURITY.md` — dependency verification; `CODING_RULES.md` — dependency minimalism |

## Compliance
Agents must flag when a feature may be subject to:
- GDPR / EU AI Act
- HIPAA
- SOC 2
- PCI-DSS
- CCPA / CPRA
- Colorado AI Act / TRAIGA (if applicable)

When in doubt, escalate to compliance.
