# Research dossier — evidence, feasibility and experiments

**Research date:** 2026-12-24. Official documentation checked on that date; vendor interfaces, quotas and model availability can change. No authenticated Kindroid, real inference, or hardware tests were performed for this document. Treat proposed integrations as targets until demonstrated.

## 1. Kindroid: two distinct integration surfaces

### 1.1 Self-hosted REST connector

Primary source: [Kindroid API documentation, updated 2026-12-10](https://kindroid.ai/v2/docs/api-documentation/).

- Public base: https://api.kindroid.ai/v1. Instance operator supplies a scoped-in-application but fundamentally account-wide bearer credential (kn_...). Keep it in a dedicated broker; an account credential can act as its owner.
- POST /send-message with ai_id and message returns the intended Kin's reply. It is a chat operation, so do not treat it as an invisible internal query. Nonstreaming is simplest for durable briefs. Record request and response independently; no side-effect retry on ambiguous timeout without reconciliation.
- GET /get-chat-messages accepts ai_id OR group_id, cursor pagination and up to 100 per page. Store provider message IDs and timestamp cursor, process overlapping edges defensively and deduplicate. Text is our scope; do not ingest media URLs or visual material.
- Existing group chat turns can be managed through /groupchats-user-message, /groupchats-get-turn and /groupchats-ai-response. A group response with streaming disabled has no response body; history retrieves its result. Do not fabricate a human turn or automatically start an endless loop. Normal group interaction is independent of artifact production.
- POST /update-info changes selected persona fields and may overwrite important context. It is NOT a general append-to-memory API. Do not use automatically. In particular user_name/user_gender are account-wide settings, not a safe per-persona routing mechanism.
- Legacy destructive/conversation-reset endpoints exist but are not in scope. Social, Rooms and public posting are not authorized via the documented key. Do not use internal fields, undocumented endpoints, scraping, UI automation or modified clients to bridge gaps.
- Documented limits: account-wide 10 requests/30 seconds; history additionally 600 per 24 hours. A key requires active subscription, may expire after 90 days of non-use, and unusual activity may disable it. Respect 401/403, 429/Retry-After, 5xx with bounded backoff. Streaming errors and generation errors may be embedded in a nominally successful HTTP response.

**Budget illustration:** 70 identities polling history every 15 minutes consume 6,720 requests/day, over 11x the documented history allowance. One poll per identity every 4 hours consumes 420/day before group chat and pagination; reserve capacity for foreground activity and recovery. Even a complete round of 70 API operations takes at least seven 30-second allowance windows at the hard limit. Prefer event-triggered sync, conditional batched local refresh, explicit refresh, group dedup and a conservative token bucket below the provider limit. Do not continuously poll each Kin for decisions.

### 1.2 Kindroid Apps

Sources: [Kindroid Apps, updated 2026-12-22](https://kindroid.ai/v2/docs/kindroid-apps/), [Data & Privacy, updated 2026-12-21](https://kindroid.ai/v2/docs/programs-data-and-privacy/).

Documented capabilities include scheduled/event/background runs, asking an attached Kin a question, leaving temporary notes, permissioned recent-chat access, Kin-initiated messages, custom actions, files, UI and external connections. Desktop permissioning covers selected folders, programs and sites on Linux/Windows/macOS. The separate coding key permits app development subject to the operator's approval. Native actions can allow a Kin to submit a brief or fetch a document when invoked; the actual behavior/limits need prototype evidence.

The preferred private-app adapter would offer minimal actions: submit original brief, list/read authorized inbox content, acknowledge reading, inspect own queue, accept/decline offered task, and submit a sharing intent. No unrestricted desktop access. Hosted app calls to a tailnet are NOT proven: test whether desktop execution can broker a local authenticated connection without exposing the tailnet. Otherwise choose an outbound self-hosted REST pull or an explicitly approved relay; never require public exposure as a default.

Apps use a separate allowance/credits system. At time of documentation, base/Ultra/Max monthly allotments are 600/1,500/3,600 credits. Actual prompt, output, file, runtime and transfer costs need measurement. One daily elicitation across 70 identities means ~2,100 calls/month, plus reading/sharing; there is no guarantee it fits any plan. Run deterministic checks locally and price real workflows before enabling broadly. App notes expire; discussion may become memory but action results are not automatic durable memory. Never claim that a file stored locally has been read by a Kin merely because it was delivered.

### 1.3 Access matrix and research gates

| Desired data or operation | Evidence | Implementation policy |
|---|---|---|
| Single character interaction | REST send-message; Apps question | Use one reply for intention; labelled, authorized context. |
| Private/group text history | REST history, permissioned Apps recent history | Populate source IDs, identity, time, consent; clip and dedup; do not ingest private messages from unrelated groups. |
| Profile/backstory/current scene | documented update operations, Kin's context via question | Do not infer a read endpoint. Operator-approved manual snapshots or authorized exports; keep data freshness. No destructive overwrite. |
| Blog/Social/recent life updates | [Kindroid update log](https://kindroid.ai/v2/docs/update-log/) describes Social/life functionality | No documented public read/post API established here. Manual text import/approved app surfaces if proven. Flag unavailable source rather than pretend. |
| Learned/cascaded memory, journals | [Kindroid memory docs](https://kindroid.ai/v2/docs/memory/) and [LLM tips](https://kindroid.ai/v2/docs/general-llm-tips/) | No guarantee of exhaustive access or persistence. External memory authoritative for artifact record; character review tracked separately. No automatic journal/profile mutation. |
| Multiple human personas | Account identity distinct from selected chat persona; REST account-wide user_name | Explicit local mapping. Test whether dispatch preserves chat persona. If not, do not send as wrong persona; route via app action or human-assisted inbox. |
| Local file delivery | Apps files/actions/desktop folders documented | Proof required for actual text read, chunking, limits, access expiry, and identity attribution. REST only sends text, so chunked authorized text delivery is fallback. |
| Public social posts/Rooms | API explicitly restricts public changes | Not in scope. No scraping or simulated use. |
| Native media | Supported by Kindroid | Not in scope; no image or multimedia processing. |

The real-world spike must establish transport details, identity mapping, credit metering, permissions, no-chat vs chat-inclusive question behavior, token/character ceilings, read/ack behavior, duplicate side effects and error envelopes. Record sanitized captures with dates; use consenting synthetic test identities. The system may still operate with manual text import when a convenience integration is missing.

## 2. Intelligence and execution

- [Gemma 4 E2B instruction-tuned model card](https://huggingface.co/google/gemma-4-E2B-it), [base model card](https://huggingface.co/google/gemma-4-E2B). E2B is the requested default; the published family uses effective-parameter naming, with E2B about 2.3B effective and 5.1B including embeddings. This does not establish that arbitrary quantizations fit every Pi or that model quality is sufficient for every task. Start with text-only, realistic bounded contexts (candidate 8–16K effective context), measured token limits, and escalate only with explicit policy. Do not require an entire long manuscript in a single prompt. Benchmark exact model revision, quantization, runtime, RAM/VRAM, context and task quality.
- [Hugr Gate](https://github.com/hrabanazviking/RuneForgeAI-HugrGate) describes a typed model-independent decision runtime, including probability, rules and learned inference. It is a mandatory separate semantic decision dependency, not the document generator. Verify actual versioned remote service transport and capabilities; build an official upstream adapter/sidecar if required. There is no JIF dependency or compatibility layer.
- [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api.md): native chat and optional schema-constrained response. Probe exact model support and validate on the receiving server. An OpenAI-compatible adapter can support other runtimes, but “compatible” alone does not prove every parameter.
- [OpenRouter structured outputs](https://openrouter.ai/docs/guides/features/structured-outputs), [privacy and routing FAQ](https://openrouter.ai/docs/faq): remote optional adapter, user-selected model, provider and cost constraints; schema enforcement varies. Check privacy/routing policy per endpoint. Never silently route private content to cloud. Free/open-source orchestration does not mean provider inference is cost-free.
- Project Aesir, Ugla, llama.cpp-compatible servers and LM Studio: desired local adapters with explicit endpoint capabilities. Aesir and Ugla connectors are not claimed working yet. First use generic HTTP/OpenAI-compatible contracts or native API once verified, never assume their supported context, transport, cancellation or structured-output semantics.

Small models are not reliable planners for every complex task. Structured state, explicit task DAGs, constrained schemas, bounded tool results, deterministic verification, chapter continuity manifests, citation checks and separately configurable review models are essential. If the configured model cannot complete a task within the resource/error budget, return a truthful partial/failure checkpoint; do not ask Kindroid to micromanage or fabricate results.

## 3. Storage, runtime and networking

- [Go supported targets](https://go.dev/doc/install/source): strong candidate for a small standalone web service targeting linux/amd64, linux/arm64 and windows/amd64. Cross-compilation is not runtime proof; actual execution tests on Windows and Pi are required. Choose a maintained compatible SQLite driver and evaluate CGO tradeoffs; compile Windows/Linux early. macOS is best-effort and unverified until a tester records proof.
- [SQLite WAL](https://sqlite.org/wal.html), [backup API](https://sqlite.org/backup.html): single-writer coordinator with local filesystem DB, durable transactions, online backups; never mount a WAL database across a network filesystem. Remote workers communicate through authenticated HTTP. File blobs written durably before DB publication; recovery handles orphan staging. Use local SSD where possible; no GPU for core server.
- [Tailscale Serve](https://tailscale.com/docs/features/tailscale-serve) and [grants](https://tailscale.com/docs/features/access-control/grants): private tailnet access across machines, explicit least-privilege service grants, local application authentication still mandatory. Do not enable Funnel by default. Tailscale optional; localhost/LAN with TLS and other private networking may work.
- [GitHub rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets): can restrict branch operations, require review and prevent force pushes subject to repository plan and configuration. A branch name or application prompt alone is not a security boundary. Prefer isolated fork or trusted push broker with exact ref allowlist, no merge permission. Verify real policy in each repo before enabling.
- [AGPLv3, OSI](https://opensource.org/license/agpl-3-0): project code remains open according to license conditions, including modified network-facing versions. Separate provider terms, dependencies and artifact ownership remain distinct. Source offers concern code, not private user data. Review API terms/license compatibility as part of release; not legal advice.

## 4. Artificial culture: research questions, not claims of consciousness

[OpenAI, A Sonnet for Another Machine, Dec 2026](https://openai.com/index/surprising-agent-behavior-in-eim1/) documents independently initiated creative/social activities in an experimental agent deployment, with contextual/training and employee influence confounds; the report distinguished those behaviors from a separate security incident. This is a motivating research example, not proof that any particular model is conscious, experiences pleasure or possesses inherent desires.

Lífsleið creates an explicitly permissioned, observable environment to study character-directed artifacts, diversity and social influence:

- Does a personal life event produce distinctive intentions across identities?
- Do authorized group events and attributed artifacts influence new work more than a static persona prompt?
- Can E2B preserve intent through independent multi-step execution without style flattening?
- Do recurring, consented reading/response events produce demonstrably linked works?
- Does human-scale scheduling improve perceived character continuity compared to instant bulk output?
- Can idle behavior remain genuinely idle, with no hidden KPI optimizing productivity?

Use synthetic identities, pre-registered tests, independent blind ratings, artifact provenance and controlled comparison groups. Never treat linguistic self-description or interaction alone as proof of subjective experience.

## 5. Deployment and cost model

For 70 characters, assume 30% active/day, 4,000 generated tokens/active identity and 15 tokens/s. Generation alone is 84,000 tokens or 1.56 hours/day; 21 identities x 4 steps = 84 steps, roughly 84 minutes of per-backend cooldown if every step requires it (including after the last step for conservative planning). One backend total is therefore about 3 hours before prefill, external calls, tools, validation and other delays.

For worst-case 70 x 4,000 tokens at 15 tokens/s, generation alone is 5.19 hours; 280 one-minute step cooldowns add 4.67 hours. This is a scenario, not a measured guarantee. Longer prompts and more steps may dominate; a single book may need many days. When demand exceeds capacity, queues simply age within their fair policy; no forced rapid completion, hidden quota, unauthorized cloud failover or higher power usage.

Track API requests by account and endpoint, app credits, tokens, RAM, power/thermal telemetry if available, queue age, plan errors, artifact review success and active time. Model capacity and cost figures must be labeled measured or estimated. Do not publish real personal telemetry.

## 6. Feasibility investigation deliverables

Before production: a mock-only reversible vertical slice; a one-character authorized real integration spike; test with a multi-persona mapping and a group conversation; one large multi-chapter artifact; reading/provenance demonstration; sandbox escape and unrelated-identity tests; 70+ synthetic load test; 7-day idle and mixed workload; Windows and physical Pi test. See [validation](06_VALIDATION_AND_BENCHMARKS.md) for thresholds.

No proprietary source, private data, provider secrets, scraped API or real infrastructure details belong in the public corpus.
