# AI_MODEL_GOVERNANCE.md — Which Models, When, and How

## Purpose
AI models vary wildly in capability, safety, cost, and compliance posture. This document governs which models and providers agents may use, how they are evaluated, and what data may be sent where.

## Core Rule
**No model is used without approval. No data is sent to an unapproved provider.**

## Approved Models & Providers

| Provider | Models | Status | Permitted Data | Cost Model |
|----------|--------|--------|----------------|------------|
| Anthropic | Claude Opus 4.7, Sonnet 4.5, Haiku 4.0 | ✅ Approved | Public, Internal | Per-token |
| OpenAI | GPT-5.5, GPT-5, GPT-4.1 | ✅ Approved | Public, Internal | Per-token |
| Google | Gemini 3 Pro, Gemini 2.5 Flash | ✅ Approved | Public, Internal | Per-token |
| GitHub Copilot | Copilot Agent (GPT-4.1 based) | ✅ Approved | Codebase, Internal | Per-seat |
| xAI | Grok 3, Grok Build | ⚠️ Review required | Public only | Per-token |
| DeepSeek | V4 Flash, V4 Pro | ⚠️ Review required | Public only | Per-token |
| OSS / Self-hosted | Llama 4, Mistral, Qwen | ❌ Requires infra review | N/A | Self-hosted cost |

### Status Meanings
- **✅ Approved** — Can be used for any task within data classification limits.
- **⚠️ Review required** — Must be approved by lead engineer or security before use. No confidential or internal data.
- **❌ Requires infra review** — Self-hosted models need infrastructure, security, and compliance review before adoption.

## Data Classification & Model Suitability

| Data Class | Definition | Permitted Model Types |
|------------|------------|----------------------|
| Public | Open-source code, public docs, no secrets | Any approved model |
| Internal | Proprietary code, internal docs, business logic | ✅ Approved models only |
| Confidential | PII, customer data, financial records | Self-hosted or approved with DPA |
| Secret | Credentials, keys, access tokens | Never sent to any LLM |

### Rules
- Never send credentials, API keys, or secrets to an LLM.
- Never send PII to an external model without a Data Processing Agreement (DPA).
- Code reviews and architectural discussions using Internal data may use any ✅ Approved model.
- For Confidential data, prefer self-hosted models or providers with a signed DPA.

## Model Evaluation Criteria

Before approving a new model:

1. **Capability** — Does it pass the required benchmarks for the task?
2. **Safety** — Is there published safety evaluation data?
3. **Security** — Does the provider have a vulnerability disclosure program?
4. **Compliance** — SOC 2, ISO 27001, or equivalent certification?
5. **Data handling** — Is training data opt-out available? Are prompts retained?
6. **Cost** — Is the cost per task within budget?
7. **Latency** — Is the response time acceptable for the use case?

Evaluation results are logged in `team-memory/decision-log.md`.

## Provider Compliance

| Provider | SOC 2 | ISO 27001 | EU AI Act | DPA Available | Training Data Opt-Out |
|----------|-------|-----------|-----------|---------------|----------------------|
| Anthropic | ✅ | ✅ | In progress | ✅ | ✅ |
| OpenAI | ✅ | ✅ | In progress | ✅ | ✅ |
| Google | ✅ | ✅ | In progress | ✅ | ✅ |
| GitHub | ✅ | ✅ | Via Microsoft | ✅ | N/A (code context) |
| xAI | ❌ | ❌ | Unknown | ❌ | ❌ |
| DeepSeek | ❌ | ❌ | Unknown | ❌ | ❌ |

## Agent Rules

### MUST
- Announce which model and provider are being used at the start of a task.
- Refuse to send classified data to non-compliant providers.
- Flag if a prompt references data that exceeds the permitted classification for the current model.
- Log model version and provider in significant decision entries.

### MUST NOT
- Switch providers mid-task without announcement.
- Send code containing secrets, credentials, or tokens to any LLM.
- Assume a model is approved because it is popular.

## EU AI Act Compliance

For teams operating under the EU AI Act:

1. Maintain a register of all AI models used in development.
2. Document the intended purpose and scope of each model.
3. Ensure human oversight for high-risk use cases.
4. Maintain technical documentation as required by Articles 11-13.
5. Register models in the EU database if required by Article 49.

The registers and documentation live in `docs/compliance/`.

## Model Version Tracking

Every significant change should record:
- Model name and version
- Provider
- Date of use
- Task identifier

This data enables traceability for audits and incident investigations.

## Related Documents
- [SECURITY.md](SECURITY.md) — Data classification and compliance
- [AI_AGENT_CONSTITUTION.md](AI_AGENT_CONSTITUTION.md) — Non-negotiable rules
- [AUDIT.md](AUDIT.md) — Model usage audit process
