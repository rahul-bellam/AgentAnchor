# RELEASE.md — Safe Shipping

## Purpose
Releases introduce the most risk. This document ensures every release is deliberate, tested, and reversible.

## Core Rule
**No release without a rollback plan, a verification checklist, and an on-call owner.**

## Release Types

### Hotfix
- Fixes production incident or critical security issue.
- Requires expedited review but still requires human approval.
- Rollback plan is mandatory.

### Scheduled Release
- Normal feature / bugfix bundle.
- Goes through full pipeline and review.
- Release notes required.

### Canary / Staged Release
- New features released to a subset of users.
- Monitored with automated health checks.
- Auto-rollback on error thresholds.

## Release Checklist
- [ ] All PRs reviewed and merged.
- [ ] CI passes on release branch.
- [ ] Security scan passes.
- [ ] Performance benchmarks pass.
- [ ] Database migrations are backward-compatible or have explicit downtime plan.
- [ ] Feature flags are configured.
- [ ] Monitoring and alerting are in place.
- [ ] Rollback plan documented and tested.
- [ ] Release notes written.
- [ ] On-call owner assigned.

## Rollback Plan
Every release must define:
1. Conditions that trigger rollback (error rate, latency, business metric).
2. Steps to revert (database migration rollback, config revert, deploy previous version).
3. Time to complete rollback (< 15 minutes target).
4. Communication plan.

## Post-Release Monitoring
- Watch error rates, latency, and key business metrics for 4 hours.
- Compare to baseline.
- Respond to anomalies immediately.
- Document any issues in incident log.

## Agent Rules
### MUST
- Prepare release notes from merged PRs and specs.
- Verify checklist completion before release.
- Generate rollback scripts where possible.
- Monitor post-release metrics and flag anomalies.

### MUST NOT
- Trigger production deployment autonomously.
- Skip rollback planning.
- Release without human approval.
