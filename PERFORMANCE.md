# PERFORMANCE.md — Footprint and Latency First

## Purpose
AI-generated code often works on small datasets but collapses under real load. [19](https://medium.com/@addyosmani/vibe-coding-is-not-the-same-as-ai-assisted-engineering-3f81088d5b98) Performance is a system property, not a component property, and must be designed in from the first sprint. [20](https://www.infoq.com/articles/metrics-driven-approach-ios-performance/)

## Core Rule
**Every feature must be measured against footprint and latency targets before release. "It works on my machine" is not acceptable.**

## Universal Targets

| Metric | Target | Hard Limit |
|---|---|---|
| Time to First Byte (TTFB) | < 200ms | 400ms |
| Largest Contentful Paint (LCP) — mobile | < 2.0s | 2.5s |
| Largest Contentful Paint (LCP) — desktop | < 1.5s | 2.5s |
| Interaction to Next Paint (INP) | < 150ms | 200ms |
| Cumulative Layout Shift (CLS) | < 0.05 | 0.10 |
| Page load time | < 2.5s | 3.0s |
| Warm start latency (mobile) | < 1.5s | 2.0s |
| Idle memory growth per hour | 0% | 5% |
| Battery / thermal impact | Low | Medium |

Adjust targets per product with ADR; never remove targets entirely.

## Agent Rules

### MUST
- Set performance budgets before implementation.
- Measure on real devices and real networks, not just emulators.
- Profile after every significant change.
- Optimize for mobile first.
- Defer heavy work off the main thread / UI thread.
- Use pagination, virtualization, and lazy loading for lists.
- Cache deliberately with eviction policies.
- Minimize bundle / app size: remove unused code and assets.

### MUST NOT
- Poll in busy-wait loops. [21](https://www.reddit.com/r/vibecoding/comments/1rxkqju/)
- Load large datasets into memory unbounded.
- Block the UI thread with synchronous I/O.
- Add animations that cause dropped frames.
- Include full libraries for one function.
- Optimize without profiling first.

## Web-Specific Rules
- Lazy-load images, fonts, and non-critical JavaScript.
- Self-host critical fonts; avoid render-blocking requests.
- Minimize third-party scripts.
- Use code splitting and tree shaking.
- Set explicit width/height on images to prevent layout shift.

## Mobile-Specific Rules
- See [ANDROID_RULES.md](ANDROID_RULES.md) for Jetpack Compose guidance.
- Avoid recompositions that fire on every frame.
- Collect flows with lifecycle awareness.
- Profile startup, memory, and battery with Xcode Instruments / Android Profiler.

## Backend-Specific Rules
- Set query budgets (max execution time, row limits).
- Use database indexes intentionally.
- Avoid N+1 queries.
- Rate-limit public endpoints.
- Scale horizontally only after optimizing the single node.

## Measurement Checklist
Before release:
- [ ] Performance tests run in CI.
- [ ] Real-user monitoring (RUM) or equivalent is configured.
- [ ] Largest content / interaction paths are profiled.
- [ ] Load tests match expected peak traffic.
- [ ] Memory leaks checked on long-running sessions.
- [ ] Bundle / binary size is within budget.

## Regression Policy
Any change that regresses a performance metric beyond its target MUST be rejected unless explicitly approved with a mitigation plan.
