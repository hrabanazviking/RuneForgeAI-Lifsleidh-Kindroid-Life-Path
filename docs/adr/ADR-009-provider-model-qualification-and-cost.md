# ADR-009 — Provider model qualification and cost

**Status:** Open — measurement required · **Date:** 2026-12-24 · **Roadmap:** LF-007, LF-010, LF-063 – LF-067, LF-079

## Constraints

- Default auxiliary model: **Gemma 4 E2B instruction-tuned** (charter F09). The operator may choose others; local or external inference is interchangeable, while Hugr Gate remains mandatory.
- No hidden token or cost fallback, and no silent routing of private content to the cloud. Stronger-model escalation requires per-identity data consent and policy.
- Free and open-source orchestration does not mean provider inference is cost-free; every capacity and cost figure is labelled **measured** or **estimated**.

## What must be measured before any claim

- Exact model revision, quantization, runtime, RAM/VRAM, context behaviour and task quality for E2B on target hardware. Start text-only with realistic bounded contexts (candidate 8–16K effective) and measured token limits; do not require a whole long manuscript in one prompt.
- Per-provider contract behaviour: Ollama, OpenAI-compatible HTTP, OpenRouter (opt-in, with routing/privacy/cost gates), Aesir/Ugla (adapters only once their APIs are proven — currently **planned, not working**).
- Kindroid-side budgets: REST request allowances and Apps credit metering at household scale (~70 identities), priced from real workflows before broad enablement.
- Workload scenarios from the research dossier are planning estimates, not guarantees (e.g. worst-case generation time at 70 active identities); queues ageing is an acceptable outcome.

## Decision

**Unknown** until LF-007/LF-079 record benchmarks: intent fidelity, narrative-era preservation, long-form coherence, structured-data validity, source handling and completion rate for the default model. If the configured model cannot complete a task within its resource/error budget, the system returns a truthful partial/failure checkpoint — it does not ask the Kindroid to micromanage, fabricate results, or silently swap models.

## Conditions for revisiting

- A new model revision or provider materially changes measured quality, cost or privacy posture.

## Test

Provider contract matrix and resource/load programme in the validation specification; model-quality evaluation LF-079.
