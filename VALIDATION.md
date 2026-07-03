# VALIDATION.md — Evidence for Governance Rules

## Purpose
This document records the web-search validation performed on the governance rules. It links each major claim to a current source and notes any adjustments made to the docs as a result.

## How to Read This File
- **Claim:** A rule or statement in the governance docs.
- **Evidence:** What current sources say.
- **Action:** Whether the rule was confirmed, tightened, or corrected.

---

## 1. Architecture Decision Records (ADRs)

**Claim:** ADRs are the highest-ROI documentation; they capture why decisions were made.

**Evidence:**
- Microsoft Azure Well-Architected Framework: "An architecture decision record (ADR) is one of the most important deliverables of a solution architect. Your architecture is the accumulation of its decisions." [1](https://learn.microsoft.com/en-us/azure/well-architected/architect-role/architecture-decision-record)
- ADRs should include context, alternatives considered, decision, consequences, and status (Proposed / Accepted / Superseded).
- ADRs are append-only; superseded decisions link forward to new ones.

**Action:** ✅ Confirmed. [ARCHITECTURE.md](ARCHITECTURE.md) and [DOCUMENTATION.md](DOCUMENTATION.md) already follow this format.

---

## 2. Vibe Coding Creates Technical Debt

**Claim:** Vibe-coded projects hit a maintainability wall, often around three months.

**Evidence:**
- Practitioners call it the "Spaghetti Point": vibe coding feels faster in week one, but the lines cross around month 3, where adding new features starts breaking existing ones. [2](https://www.buildthisnow.com/blog/guide/mechanics/vibe-coding-technical-debt)
- Augment Code: "Vibe coding ships prototypes fast but hits a documented three-month wall where technical debt compounds into significant maintenance overhead." [3](https://www.augmentcode.com/guides/vibe-coding-vs-spec-driven-development)
- GitClear: refactoring activity dropped ~60% from 2021 to 2024 while copy-paste instances rose ~48%.

**Action:** ✅ Confirmed. [PRODUCT.md](PRODUCT.md), [CODING_RULES.md](CODING_RULES.md), and [AGENT_TEAM.md](AGENT_TEAM.md) all address this.

---

## 3. AI-Generated Code Security Vulnerabilities

**Claim:** AI-generated code commonly contains security flaws.

**Evidence:**
- Veracode 2025 GenAI Code Security Report (100+ LLMs, 80 tasks, 4 languages): **45%** of AI-generated code samples contain OWASP Top 10 vulnerabilities; Java failure rate above 70%. [4](https://www.paperclipped.de/en/blog/ai-generated-code-security-vulnerabilities/)
- Apiiro Fortune 50 study (62,000 repos, 7,000+ developers): AI-assisted developers commit 3–4× faster but monthly security findings rose **10×** in six months. [5](https://hackernoon.com/dawnguard-raises-63m-led-by-bnvt-capital-as-ai-code-vulnerabilities-jump-13x-in-a-quarter)
- Cloud Security Alliance: ~20% of AI-generated code samples reference packages that do not exist, enabling "slopsquatting" attacks. [6](https://labs.cloudsecurityalliance.org/research/csa-research-note-ai-generated-code-security-vibe-coding-202/)
- AppSec Santa 2026 benchmark: 25.1% of 534 samples had confirmed OWASP Top 10 vulnerabilities.

**Action:** ⚠️ Updated. [SECURITY.md](SECURITY.md) now cites the 25–45% range with Veracode's 45% as the headline enterprise figure, replacing the earlier single-source 48% claim.

---

## 4. AI Slop UI / Generic AI Design

**Claim:** AI-generated UIs converge on purple gradients, Inter font, glassmorphism, three-card heroes, etc.

**Evidence:**
- Superdesign.dev names the mechanism "distributional convergence": LLMs predict the statistical center of training data, so default output is Inter, purple-indigo gradient, centered hero, three rounded cards. [7](https://superdesign.dev/blog/why-ai-design-looks-generic)
- Vibecodekit.dev catalogs specific tells: purple→blue gradients, Inter/Poppins/Geist, glassmorphism, three feature cards, badge-above-H1, "1·2·3" step rows, permanent dark mode. [8](https://vibecodekit.dev/ai-slop-design)
- Anthropic's own frontend-design skill explicitly forbids overused fonts, cliched color schemes, and purple gradients.

**Action:** ✅ Confirmed. [UI_RULES.md](UI_RULES.md) and [DESIGN_SYSTEM.md](DESIGN_SYSTEM.md) already ban these patterns by default.

---

## 5. Test-Driven Development with AI

**Claim:** Writing tests first and making them behavior-focused catches AI-generated defects.

**Evidence:**
- TDAD (Test-Driven Agentic Development), evaluated on SWE-bench Verified, reduced regressions by **70%** (6.08% → 1.82%) by telling the agent which tests to verify. [9](https://arxiv.org/abs/2603.17973)
- Procedural TDD instructions without contextual test information actually *increased* regressions to 9.94%.
- Best practice: use real objects where possible, mock only external I/O, assert behavior not implementation, commit tests before implementation to prevent the agent from weakening assertions. [10](https://www.fundesk.io/test-driven-development-ai-agents-guide)

**Action:** ✅ Confirmed. [TESTING.md](TESTING.md) already emphasizes behavior-first tests, minimal mocking, and tests that fail first.

---

## 6. Human-in-the-Loop Is Mandatory

**Claim:** Agents must not autonomously merge, deploy, or modify security-critical systems; humans must approve.

**Evidence:**
- EU AI Act Article 14 (enforceable August 2, 2026): high-risk AI systems must enable effective human oversight by qualified persons who can intervene, stop, or override the system. [11](https://galileo.ai/blog/human-in-the-loop-agent-oversight)
- Measuring Agents in Production study (2025): 68% of production agents run ten steps or fewer before a human steps in. [12](https://alphasignalai.substack.com/p/most-developers-do-not-need-agent)
- Martin Fowler: humans should be "on the loop" — designing and managing the loop, not leaving agents unsupervised. [13](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html)

**Action:** ✅ Confirmed. [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md), [SECURITY.md](SECURITY.md), and [AGENT_TEAM.md](AGENT_TEAM.md) enforce this.

---

## 7. Small Pull Requests

**Claim:** PRs should be small and reviewable; our target is ≤300 changed lines with a hard limit of 500.

**Evidence:**
- Google engineering research: ideal PR <200 lines; many high-performing teams use soft limit 400, hard limit 600. [14](https://www.em-tools.io/engineering-metrics/pull-request-size)
- SmartBear/Cisco: 200–400 LOC per review, with strong warnings above 400.
- AI-generated PRs contain ~1.7× more issues per change than human PRs, and large AI PRs hide more defects per line. [15](https://mcsee.medium.com/ai-coding-tip-023-shrink-your-ais-pull-request-cbf62b40919c)

**Action:** ✅ Confirmed. Our 300/500 limit sits safely inside the evidence-based range.

---

## 8. AI Commit Attribution

**Claim:** AI-assisted commits should use a `Co-Authored-By` trailer.

**Evidence:**
- Claude Code appends `Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>` by default. [16](https://codingcocoon.com/posts/removing-claude-code-attribution-from-commits-and-prs/)
- GitHub renders Co-Authored-By trailers as co-authors.
- KubeVirt AI contribution policy accepts `Co-authored-by`, `Assisted-by`, or `Generated-by` trailers. [17](https://github.com/kubevirt/community/blob/main/ai-contribution-policy.md)
- OpenAI Codex CLI community discussion supports the same convention.

**Action:** ✅ Confirmed. [GIT_WORKFLOW.md](GIT_WORKFLOW.md) already requires `Co-Authored-By`.

---

## 9. EU AI Act Compliance

**Claim:** High-risk AI systems need documentation, logging, risk management, human oversight, and QMS.

**Evidence:**
- High-risk obligations take effect August 2, 2026: continuous risk management (Art. 9), data governance (Art. 10), technical documentation (Art. 11), tamper-evident logs retained ≥6 months (Art. 12), transparency (Art. 13), human oversight (Art. 14), cybersecurity (Art. 15), QMS (Art. 17), post-market monitoring (Art. 72). [18](https://salt.security/eu-ai-act-compliance)
- Article 11 technical documentation must be drawn up before market placement and kept up to date; Article 18 requires 10-year retention. [19](https://www.augmentcode.com/guides/eu-ai-act-2026)

**Action:** ✅ Confirmed. [SECURITY.md](SECURITY.md), [AUDIT.md](AUDIT.md), [DOCUMENTATION.md](DOCUMENTATION.md), and [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) cover these obligations.

---

## 10. Jetpack Compose State Management

**Claim:** Use ViewModel + StateFlow, `collectAsStateWithLifecycle`, state hoisting, and immutable state.

**Evidence:**
- Android developer docs and community best practice: hoist state to the lowest appropriate owner; use ViewModel for state that survives config changes; use `remember` for ephemeral UI state. [20](https://developer.android.com/develop/ui/compose/state-hoisting)
- Medium analysis: Compose recomposition issues are commonly fixed by using immutable UiState in StateFlow, collecting with `collectAsStateWithLifecycle`, and localizing collection. [21](https://pankajjangid.medium.com/jetpack-compose-state-management-what-android-developers-get-wrong-ca3a22c2a2a9)

**Action:** ✅ Confirmed. [ANDROID_RULES.md](ANDROID_RULES.md) already mandates these patterns.

---

## 11. Cyclomatic Complexity Limit

**Claim:** Keep cyclomatic complexity ≤10 for AI-generated code.

**Evidence:**
- Thomas McCabe's original 1976 recommendation: upper bound of 10 as a "reasonable, but not magical, upper limit." [22](https://blog.feabhas.com/2018/07/code-quality-cyclomatic-complexity/)
- Empirical studies: modules with V(G) ≥10 averaged ~21.2 errors per 100 statements vs. 4.6 for modules below 10. [23](https://grokipedia.com/page/Cyclomatic_complexity)
- Common tool defaults: OCLint 10, Lizard 15.

**Action:** ✅ Confirmed. [CODING_RULES.md](CODING_RULES.md) already sets the limit at 10.

---

## 12. Web Performance Targets

**Claim:** LCP <2.5s, INP <200ms, CLS <0.1; we also set stricter internal targets.

**Evidence:**
- Google's official thresholds: LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 (75th percentile of real users). [24](https://toolspivot.com/blog/core-web-vitals-guide)
- 2026 guidance recommends "comfortably good" targets: LCP <2.0s, INP <150ms, CLS <0.05, to leave buffer and maintain compliance as thresholds tighten. [25](https://www.digitalapplied.com/blog/core-web-vitals-2026-inp-lcp-cls-optimization-guide)

**Action:** ⚠️ Updated. [PERFORMANCE.md](PERFORMANCE.md) now sets internal targets at LCP <2.0s, INP <150ms, CLS <0.05 while keeping the official hard limits at 2.5s / 200ms / 0.1.

---

## 13. Agent Constitution / Governance Separation

**Claim:** The governor must be separate from the governed; agents cannot be their own final arbiter.

**Evidence:**
- ArbiterOS paper: "Expecting a model to enforce these systemic rules on itself is a category error... the governor must be separate from the governed." [26](https://arxiv.org/html/2510.13857v1)
- Constitutional frameworks and separation-of-power models are increasingly proposed for agentic AI economies. [27](https://arxiv.org/html/2603.25100v1)

**Action:** ✅ Confirmed. [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) and [AGENT_TEAM.md](AGENT_TEAM.md) embody this principle.

---

## Adjustments Made
1. **SECURITY.md** — replaced the single-source 48% vulnerability claim with the broader, better-supported 25–45% range (Veracode 45% headline).
2. **PERFORMANCE.md** — moved internal LCP target from <2.5s to <2.0s and INP target from <200ms to <150ms, while keeping official limits as hard caps.

## Conclusion
The governance docs are well-aligned with current industry consensus, academic research, and regulatory requirements. The two numeric updates above make the documents more accurate without weakening any rule.
