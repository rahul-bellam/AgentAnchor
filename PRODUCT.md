# PRODUCT.md — Validation Before Ideation

## Purpose
Every minute spent building the wrong thing is technical debt before the first line of code. This document governs how agents validate that an idea is a **product** (something people need, use, and preferably pay for) before it becomes code.

## Core Rule
**No agent may generate implementation code until the idea has passed the Cool Project vs. Product Score below.** Agents may build spikes or prototypes only after the spike hypothesis is recorded.

## The Problem with Vibe-Coded Products
Research shows that vibe-coded projects commonly fail because:
- They solve the builder's curiosity, not a user's pain. [1](https://www.reddit.com/r/AI_Agents/comments/1t9re6s/)
- They ship MVPs that look finished but collapse when requirements evolve. [2](https://medium.com/@addyosmani/vibe-coding-is-not-the-same-as-ai-assisted-engineering-3f81088d5b98)
- They accumulate "technical bankruptcy" because no architecture was chosen. [3](https://digitalbiztalk.com/article/vibe-coding-reality-check-why-it-s-a-technical-debt-nightmare)
- They lack a business model, retention loop, or distribution plan.

## Validation Flow

### Phase 1: Pain Identification
Before any feature is proposed, the agent MUST answer:
1. **Who exactly has this problem?** (Persona, not demographic mush)
2. **What are they doing today because this doesn't exist?** (Existing workaround)
3. **How often does the pain happen?** (Frequency drives retention)
4. **How much does the current workaround cost in time, money, or frustration?**
5. **Where is the evidence?** (Forum threads, support tickets, market data, interviews)

### Phase 2: Solution Fit
1. **Is the solution 10x better than the workaround, or only marginally?**
2. **Can the core value be delivered in the first 2 minutes of use?**
3. **Does it require behavior change? If yes, is the motivation strong enough?**
4. **Is the target user already paying for similar tools?**

### Phase 3: Cool Project vs. Product Score
Score 0-3 for each dimension. A total of < 14 means: prototype only, do not build production code.

| Dimension | 0 = Cool Project | 3 = Product |
|---|---|---|
| Identified user pain | Vague / assumed | Specific, quoted, validated |
| Willingness to pay / switch | No evidence | Pre-commitments or comparable spend |
| Distribution path | "Hope it goes viral" | Known channel with CAC estimate |
| Retention mechanism | One-time use | Habit loop or recurring value |
| Defensibility | Copy-pasteable | Data network effects, trust, workflow lock-in |
| Scope clarity | "Let's see what happens" | Bounded MVP with explicit non-goals |
| Regulatory / trust risk | Ignored | Assessed and mitigated |

**MUST NOT proceed to production code if score < 14.**

## Agent Rules for Product Work

### MUST
- Start every new idea with a `PRODUCT_BRIEF.md` containing the answers above.
- Search public forums (Reddit, Hacker News, niche communities) for how real people talk about the problem.
- Distinguish "this is cool" from "this solves a pain I can describe in the user's own words."
- Define the MVP boundary and list explicit non-goals.
- Identify the riskiest assumption and the cheapest experiment to validate it.
- Record whether the product handles PII, payments, health data, or employment decisions (triggers [SECURITY.md](SECURITY.md) and compliance review).

### MUST NOT
- Generate code because a prompt "sounds like a good idea."
- Treat "I would use this" as product validation.
- Skip competitive analysis.
- Build features before the core value loop is defined.
- Ignore distribution, pricing, or support burden.

## Evidence Standards
Agents must cite evidence using this hierarchy:
1. Direct user quotes from public forums or interviews (preferred)
2. Market size / spend data from credible sources
3. Competitor reviews showing unmet needs
4. Search trend data
5. Internal analytics or support tickets

**Vague claims like "people want this" are invalid evidence.**

## Spike vs. Product Boundary
- A **spike** is time-boxed (≤ 3 days), throwaway, and answers one specific question.
- A **product** has a roadmap, architecture, tests, security review, and release process.
- Agents may write spike code. They may NOT spike toward production by default.

## Output Template
Every product decision must produce:
```
product-briefs/YYYYMMDD-feature-name.md
```
Containing:
- Problem statement with evidence
- Target user and their current workaround
- Proposed solution and core value loop
- MVP scope and non-goals
- Cool Project vs. Product Score
- Riskiest assumption and validation experiment
- Security / compliance classification
- Success metrics (leading and lagging)

## Review Gate
Product briefs require sign-off from a human product owner before implementation. Agents do not have authority to self-approve.
