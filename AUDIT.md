# AUDIT.md — Senior Product Dev Team Audit Level

## Purpose
Periodic audits catch the drift that daily reviews miss. This document defines the senior team audit process for architecture, security, quality, and compliance.

## Core Rule
**The codebase is audited at least monthly and after every major release. Audit findings are tracked to resolution.**

## Audit Types

### 1. Architecture Audit
- Review ADRs for currency.
- Check for architectural drift.
- Validate module boundaries and dependencies.
- Identify god objects, shotgun surgery patterns, and circular dependencies.

### 2. Security Audit
- Review access controls and auth flows.
- Check secret handling and rotation.
- Validate dependency vulnerabilities.
- Review incident logs and remediation.

### 3. Code Quality Audit
- Run static analysis and complexity reports.
- Identify dead code and duplication.
- Review test quality and coverage.
- Check documentation accuracy.

### 4. Performance Audit
- Review metrics against targets.
- Profile critical paths.
- Check for regressions.
- Validate resource usage.

### 5. Compliance Audit
- Verify regulatory requirements are met.
- Review data handling and retention.
- Check AI Act / GDPR / HIPAA obligations where applicable.
- Validate audit logs and provenance.

## Audit Process
1. **Schedule:** Monthly or post-release.
2. **Scope:** Select areas based on risk and recent change.
3. **Execute:** Run tools, review code, interview owners.
4. **Report:** Document findings with severity and owner.
5. **Remediate:** Track issues to closure.
6. **Retrospective:** Update rules if systemic issues are found.

## Severity Levels
- **P0 (Blocker):** Security risk, data loss, regulatory violation. Fix within 24 hours.
- **P1 (Critical):** Performance or reliability risk. Fix within 1 week.
- **P2 (Important):** Maintainability or correctness issue. Fix within 2 weeks.
- **P3 (Minor):** Cleanup or polish. Fix within 1 month.

## Audit Outputs
- `audits/YYYY-MM-DD-audit-type.md`
- Findings table with severity, owner, due date, status
- Trend analysis vs. previous audits
- Recommended rule changes

## Agent Role
Agents must:
- Generate audit reports from tools and data.
- Surface metrics and flagged files.
- Propose remediation plans.
- Update documentation to reflect audit outcomes.

Agents must NOT:
- Close audit findings without human approval.
- Hide findings to make metrics look better.
- Self-audit their own code without independent review.
