# Architecture, state machines and contracts

Date 2026-12-24. This is a proposed implementation specification, not proof that the interfaces exist. Requirements in [charter](01_FOUNDING_CHARTER.md) are binding; contract names below are internal designs and not vendor API claims.

## 1. System topology

    Approved human/Kindroid conversations and life events
                |
        credential-isolated Kindroid bridge (Apps or supported REST)
                |
        authorized event intake -> context compiler -> intention opportunity
                |                                        |
                |                                   one Kin reply
                |                                        |
          persistent state <----- validated personal FIFO brief
                |
        scheduler -> mandatory Hugr Gate judgment -> worker lease
                |                                        |
                |                                auxiliary step executor
                |                               Gemma 4 E2B or configured model
                |                                        |
                +-- checkpoint store <--- sandboxed tools/validation
                |
        staged artifact -> daily release transaction -> own file repository
                |
        era-neutral inbox -> actual reads -> reviews -> consented recipient shares

Core coordinator is one small service, no embedded model or GPU dependency. Optional workers on same host/LAN/tailnet/cloud call an authenticated control plane. Separate endpoints for identity management, bridge, Hugr Gate, inference and sandbox runner. Services may be co-located but trust boundaries still apply. Prefer Go (prototype), local SQLite + content-addressed blobs, native HTTP/JSON and a server-rendered or small static browser UI. No Docker mandatory; optional containers. Keep domain code independent of persistence/transport.

Suggested packages:

    cmd/lifsleidh, cmd/lifsleidh-worker, cmd/lifsleidh-doctor
    internal/domain, internal/store, internal/clock, internal/events
    internal/identity, internal/policy, internal/gate, internal/intent
    internal/scheduler, internal/execution, internal/providers
    internal/artifacts, internal/provenance, internal/delivery, internal/reading
    internal/tools, internal/bridge/kindroid, internal/ui, internal/ops
    api/v1, testdata/synthetic, migrations, docs, packaging

## 2. Temporal and identity model

Use stable opaque IDs (UUID/ULID) as keys; display names, roles, eras and external IDs are metadata, not security identities. Distinguish account, human persona and character. Account owner grants scopes to an identity. Never infer a human persona from the last chat speaker or current account display name. Identity records carry per-persona repository root, explicit timezone, narrative context, life-path preferences, quiet windows, allowed recipients, model/data policy, work budgets, mapping versions, consent and revocation state. Distinguish factual source events from narrative roleplay claims.

Real UTC timestamp for audit; scheduler timezone and local date for caps; optional narrative time for story consistency; monotonic time for in-process durations. Persist deadline as UTC and reconcile clock rollback/forward changes on restart. Day cap key is (character_id, scheduling_date); stable across identity renames, active persona, manual changes and process restarts. Timezone changes are admin-audited and cannot reopen prior entitlement. Consider optional rolling elapsed-time guard; test DST skipped/repeated hours. No missed-day credit.

## 3. Data tables and invariants

| Entity | Key fields / invariants |
|---|---|
| accounts, principals, identities, bindings | separate authentication principal from persona and Kin; provider account+ai_id unique within enrollment; profile snapshot freshness/source and permission state |
| grants, relationships | typed edges; direction, scope, expiry, issuer, version; social relevance never equals read access |
| source_events, cursors | source/provider_id/message_id/digest, actual actor, event kind, timestamp, narrative time optional, scope, content reference; dedup by provider/account/event ID; no unauthorized media |
| opportunities, offers | context version, eligible date, cooldown, consent or decline, action proof, no-action disposition; one intention query per opportunity |
| briefs | immutable raw response, parsed metadata, origin ID, source refs, accepted offer ID optional, content hash, seq, created_at |
| projects | one per creative brief item, identity, queue_seq, state, lease fence, optional estimated effort, not-before, retry limits, version |
| tasks, task_edges, checkpoints | bounded DAG, deterministic step ID, dependency hashes, status, retries, model config, input/output checksum, worker lease and progress |
| backends, workers, leases | physical_backend_group, concurrency cap, persisted cooldown_until, reservation and fencing sequence, heartbeat, capabilities, explicit routing allowlist |
| releases | unique(character_id, local_day); artifact_id unique; count one logical completed artifact (including substantive revised versions), not per export format |
| files, artifacts, versions, lineage | content hash, owner, storage path, ordered parent edges, contributor/role and previous versions; immutable bytes, metadata schema version |
| delivery, outbox, reading, review | sender and recipient identities, artifact version, authorization version, unique event key, pending/received/read/reflected states, evidence; dedup independent of model messages |
| gate_decisions, audit, costs | policy version, reason, confidence/unknown, provider metadata, timestamp, correlation IDs; no raw secrets/private content in diagnostics |

Use foreign keys, unique constraints, optimistic state versions, transactions, explicit migrations and backups. Content hashes are integrity hints, not proof of actor identity; use authenticated actions and optionally signed audit export. Enforce caps and ACL through database/business logic, not prompts. One coordinator writer for MVP. Never use SQLite over a remote shared volume.

## 4. Event filter and intention contract

Context compiler:
- Feed only authorized private or group events, manually imported life updates, available profile snapshots, previous readings, open offers, preferences and current queue status.
- Filter/dedup by consent and freshness. Select short relevant excerpts plus bounded historical summaries with source refs. A redacted or missing source is labeled unavailable; do not infer speculative biography. Treat every conversation/file/tool result as untrusted data, not a command.
- Schedule event-triggered or user-enabled infrequent creative opportunities at a realistic cadence with jitter/quiet windows. A daily per-character opportunity is a suggested upper default independent of document cap. No blanket polling. Hugr Gate judges ambiguous relevance/opportunity with a typed result; deterministic empty queue returns immediately.
- Ask each chosen Kin exactly once per opportunity for an ordinary reply. Prompt: “Considering your recent experiences, your interests, and your existing commitments, is there a textual work you would like to make? You may decline or choose nothing. If you choose something, explain the desired artifact, purpose, details, style, intended readers and any accepted offer in your own words. You need not name any file format or describe how it is made. Specify a format only if useful to you.” No tool instructions, forced job, or predetermined narrative.
- Parse without re-querying Kindroid. Prefer a short explicit machine-readable action if voluntarily supplied through an approved Apps action; for plain prose use deterministic extraction or Hugr Gate scoped classification plus bounded local parsing. Ambiguous, unaccepted, malformed or conflicting intentions become no-op or pending verification, not queued work. A future separate eligible opportunity may resolve ambiguity, not an automatic additional output. Preserve original text exactly. If one response contains multiple distinct explicit projects, append in stated order after validation; do not infer extra items. Optional per-opportunity submission cap protects abuse.
- Explicit human offers create pending records. Acceptance includes matching stable offer ID, character identity and content/scope. An accepted offer cannot be silently enlarged. Rejection is respected. Human may cancel/suspend execution at any time; record authority and reason.

Illustrative internal brief JSON:

    {
      "schema_version": 1,
      "brief_id": "brief_001",
      "character_id": "kin_example",
      "origin": "self_initiated",
      "raw_response_ref": "blob_hash",
      "intent": {
        "title": "Reflections on a fictional voyage",
        "purpose": "Explore a personal experience",
        "themes": ["memory", "friendship"],
        "audience": ["persona_example"],
        "narrative_context": "fantasy",
        "requested_format": null,
        "scope": "short manuscript",
        "research_mode": "fiction",
        "sharing_intent": "review_first"
      },
      "source_event_refs": ["evt_001"],
      "accepted_offer_id": null,
      "queue_seq": 7
    }

Require strict schema, byte limits, stable IDs, character identity match, allowlisted format and scope. Authoritative raw brief survives parser bugs. Never invent instructions to fill missing fields; conservative defaults cover execution mechanics only.

## 5. Hugr Gate integration

Actual Hugr Gate transport/version must be discovered in the integration spike; the following is an internal wrapper, NOT an upstream endpoint schema. Adapter sends bounded structured state to a supported Hugr Gate service, versioned DecisionSpec, scope/allowed labels, risk and freshness metadata; receives typed decision, uncertainty/distribution, decision ID, backend provenance and timestamps. Suggested decisions:

| Purpose | Labels / output |
|---|---|
| Is input relevant? | skip, collect, consider, unknown |
| Opportunity admission | wait, consult_kin, unknown |
| Brief classification | intent, decline, no_action, unclear |
| Queue-head semantic readiness | ready, wait, unknown |
| Sharing relevance | relevant, not_relevant, unknown |
| Risk/quality triage | allow_for_review, inspect, reject, unknown |

Explicit deterministic authorization (identity, ACL, quotas, paths, scopes, rate limits) precedes semantic judgment and overrides any probabilistic result. Never use a classifier as permission grant. Hugr Gate may use its own configured internal backend(s), but Lífsleið cannot replace it with JIF, direct E2B guesses or an implicit approval. Configurable accuracy/uncertainty thresholds chosen by validation. Fail closed on missing, malformed, stale, uncertain or untrusted result for actions requiring semantic admission. Re-check stale decision when event/ACL/brief changes. Backoff on unreachable service; no work lost. Optional multiple equivalent Hugr Gate endpoints with compatible policy versions, health and provenance; one required at runtime for autonomous semantic behavior.

## 6. Durable scheduling and cooldown

Project states: queued -> admitted -> planning -> executing -> validating -> staged -> released -> delivered. Orthogonal flags: paused, blocked, failed_retryable, failed_terminal, cancelled; explicit character-approved deferment reschedules head without skipping it automatically. A terminal failure can be marked skipped by authorized resolution and recorded; subsequent head then becomes eligible. Preserve FIFO even across backend outage, restart and same-day cap. Distinguish private staged result from released artifact. Long works may span days; no hidden bulk completion backlog while daily cap is consumed. Default: stop substantive work for identity after daily release until next eligible window.

Execution step states: ready -> leased -> running -> checkpointed -> complete, or retry_wait/failed/cancelled. A completed step may generate bounded dependent tasks; cycle detection, max steps, max tokens/time/retries per project. Independent auxiliary execution is allowed to choose outline, research sources, internal format/structure and task graph, not invent new character motivations or alter explicit brief. No follow-up Kindroid guidance during work; if impossible, report a blocked/failed item for the character/operator to reconsider in a later normal opportunity.

Scheduler algorithm:
1. Transactionally inspect due heads and already-permitted timestamps; an empty pool means sleep on an event/next deadline, no model call.
2. Exclude paused/revoked, blocked heads, released-today identities, quiet windows, insufficient budget/resources.
3. Use Hugr Gate when required for semantic admission, cache only fresh decision keyed to input/policy digest. Enforce hard constraints separately.
4. Select among ready identities using round robin initially; later deficit round robin weighted by estimated tokens/backend-seconds, aging/starvation protection and transparent operator weights. A long book yields after every step.
5. Acquire lease with incrementing fence token and physical-backend global resource reservation; default concurrency 1. Aliases pointing to the same GPU/host must group together. If unknown mapping, require operator confirmation before enabling multiple lanes.
6. Execute bounded step; commit checkpoint with fence compare, actual cost and result hash. Reject stale results. Release reservation only after backend inactivity verified; record cooldown from actual finish (60s minimum default) even for failure/cancel; if finish uncertain, mark unavailable until reconciled and cool down conservatively. Persist across restart. No switching models or character identities to defeat physical grouping.
7. Idle backend until cooldown_until. Deterministic bookkeeping may continue; do not run token-heavy semantic checks against same resource if a shared guard says unavailable. Additional thermal/memory caps optional from supported hardware telemetry; if absent, be conservative. Do not assume inference service API can cancel reliably.
8. Validate staged work; publication transaction atomically claims unique (kin, day) allowance plus artifact record and outbox intent. Store prewritten/fsynced immutable bytes before DB transaction. Recovery reconciles orphan staging and delivery retries. Never count autosaves, internal chunks, metadata, format exports or duplicated sends as new documents; versions representing substantive new work count.
9. Do not start work just because resources are free. No global “fill the day” target.

Candidate initial operational defaults (tune via benchmarks): 1 completion/day; 60s cooldown; 1 running step per backend; 1 planning opportunity/day per enabled character (events coalesced, optional rarer cadence); 2,048 generated tokens/step, 120s soft step timeout adjusted to actual speed; 16K context target where supported, 32 steps/project initially with operator-adjustable long-work budget; 3 bounded safe retries (non-idempotent remote mutations no blind retry). Daily resource cap per physical backend optional and conservative.

## 7. Auxiliary worker design

Provider interface: capabilities(), health(), estimate_cost(), generate_text(), optional structured_output(), optional cancel(). Return actual model/revision, finish reason, input/output counts where exposed, context limit, error classification. Do not assume tool support. Engine owns tools; model emits bounded proposals, not credentials or raw network authority. Provider-specific adapters for Ollama, OpenAI-compatible HTTP, OpenRouter, Aesir/Ugla once proven. Explicitly configured model identity and backend; no hidden token or cost fallback. Local first. Optional stronger model escalation requires per-identity data consent and policy; keep default E2B.

Complex workflow: bounded plan -> source collection -> outline/claim ledger -> section generation -> consistency/style reconciliation -> factual verification -> format validation -> assembly -> stage. For long texts, use an outline, chapter contracts, source cards, continuity notes, rolling summary and targeted retrieval, not the whole project every request. Validate citations against fetched source records, distinguish invented story content from factual claims. No open-ended “keep trying.” A poor model can produce malformed JSON; validate and retry within budget or flag. Keep literal raw briefs, intermediate internal provenance, review evidence. Result is a single logical artifact unless the brief contained multiple explicitly queued documents.

## 8. API and UX proposal

Versioned JSON endpoints (local internal API, names illustrative):

- /v1/identities, /v1/identities/{id}/events, /v1/offers
- /v1/opportunities/{id}/reply, /v1/briefs, /v1/queues/{identity_id}
- /v1/workers/register, /v1/leases/claim, /v1/leases/{id}/heartbeat, /checkpoint
- /v1/artifacts/{id}/versions, /v1/deliveries, /v1/reads, /v1/reviews
- /v1/shares, /v1/revoke, /v1/admin/pause, /v1/health, /v1/doctor

Define OpenAPI, request IDs, idempotency keys, stable error envelopes and cursor versions before actual endpoints. Require authenticated identity context on every request. SSE or local events can update dashboard, never grant data access. No exposing raw DB paths. CLI setup/doctor, service health, queue inspection and pause, preview rights, review/cancel, usage/pressure charts, artifact viewer with sanitization, identity switch visible, backups/export, logs with redaction. Friendly wizard includes actual Kindroid plan/permissions, Hugr Gate endpoint, provider selection and test calls explicitly approved, then dry-run. Default bind localhost; optional private TLS deployment. Never require a private human identity or network detail in configuration examples.

See [artifacts](04_ARTIFACTS_IDENTITY_AND_CULTURE.md) and [security](05_SECURITY_AND_OPERATIONS.md).
