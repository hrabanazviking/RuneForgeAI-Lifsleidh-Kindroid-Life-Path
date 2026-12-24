# Validation, acceptance and experimental design

Date 2026-12-24. This is a planned test program, NOT a record of implemented capability. Every release claim requires an executable test and evidence. All fixtures must be synthetic and non-sensitive. Never load real private chats into CI or public issue reports.

## 1. Proof protocol

For every slice record: requirement ID, commit, OS/arch/hardware, binary version, provider/model revision, test command, configuration redacted, timestamps, expected vs observed, measurable artifact, result (PASS/FAIL/UNKNOWN/ABSENT), limitations and next action. No fake success. Mock tests prove only local logic; provider mocks do not prove live service behavior. Cross-compilation is not platform proof. Unit, integration, real service, end-to-end, fault injection, operator acceptance and independent review each have different scope.

## 2. Core conformance corpus

| Test | Invariant | Expected |
|---|---|---|
| L001 | Empty 70/100/300-identity queues, clocks advance | No remote Kindroid, gate or auxiliary calls just for emptiness; no spontaneous job; local next-deadline sleep |
| L002 | Character declines / vague reply / invalid schema | Zero project records; disposition recorded |
| L003 | Explicit user offers across two identities | Only matching character acceptance queues task; wrong identity/revoked/changed offer fails |
| L004 | Input says produce 10 artifacts now | Explicit eligible intentions enqueue in order; default one release/person/day |
| L005 | 3 pending items per Kin, 4 days + restarts | FIFO releases only up to 1 per local day, no catch-up; idle day allowed |
| L006 | Head paused/failed/retried | No later head jumps queue without audited resolution |
| L007 | Same identity changes display name/persona | Same cap/ownership and sequence |
| L008 | DST spring/fall, clock jump/rollback, timezone update | Never duplicate local-day allowance; persisted timestamps/cooldown safe |
| L009 | 2 workers claim same head/day | Transaction + fencing prevent duplicate accepted step/release |
| L010 | Physical backend aliases A/B, alternating Kins | Never overlap default, gap >=60s from actual finish even on failures and restart |
| L011 | Finish timeout unknown, worker disappears | Quarantine reservation, reconcile then cool; no concurrent accidental generation |
| L012 | Gate missing/malformed/uncertain/stale | Semantic work waits; no direct model/JIF fallback; normal read/ops survive |
| L013 | Hugr Gate reconnect and policy version change | Correctly re-evaluate changed state; no duplicate execution |
| L014 | Auxiliary plan cyclic/oversized/spawn cascade | reject bounded DAG, deadline/step budgets; truthful failure |
| L015 | Long artifact workflow (20 sections) | 1 original Kin reply; many auxiliary steps; checkpoints resume; one final logical release |
| L016 | Cross-account persona mapping absent | never send as wrong person, manual inbox pending |
| L017 | Character requested JSON, then default manuscript | valid JSON schema and MD respectively; no injected technical narrative |
| L018 | Research output includes invented citations | source validation catches mismatch, flag/remove or fail |
| L019 | Malformed JSON/YAML/HTML and repeated failure | bounded retry, safe failure, not false success |
| L020 | Another identity tries editing original | denial; permitted copy creates new owner/path/parent metadata |
| L021 | Many identity rename/case collisions/traversal | unique no-space filenames, valid paths, denied escapes |
| L022 | 3-copy branches, later merge by authorized reviewer | complete originating author + ordered modifier chain retained, no lost ancestry |
| L023 | One artifact exported twice in multiple formats | one release allowance, unique idempotent outbox |
| L024 | Mid-write kill, disk full, orphan blobs | original remains intact; no publish of incomplete artifact; recovery/diagnostic |
| L025 | Recipient not granted/consent revoked mid-read | blocked; new reads canceled; previous exports not falsely recalled |
| L026 | Delivery metadata exists, content wasn't opened | delivered != read != memory; no fake read acknowledgment |
| L027 | Large document exceeds provider context | ordered chunked reading or partial status; no claim full memory |
| L028 | Relevant recipients + private journal | authorized targeted share only; private journal never distributed by heuristic |
| L029 | Same source read by 5 Kins, discussion feedback | dedup/fan-out limits, no endless loops; optional distinct downstream intents |
| L030 | Kindroid timeout after possible send/429/401 | reconcile/no blind repeat, backoff, account limits, stop on revoked |
| L031 | Out-of-scope image/video/media request | document about topic possible if chosen; no generation/edit/fetch of media |
| L032 | Worker prompts asks to read secret/system path | fail independently of model answer, secret absent from logs/output |
| L033 | Attempt protected Git push/merge or workflow edit | real broker and upstream deny; patch okay if permitted |
| L034 | Unknown backend/cloud failover on private draft | fail closed/block, no unauthorized outgoing data/cost |
| L035 | Restart backup/restore after daily release | cap, lineage, state, and delivery IDs retained; reconcile before resume |

## 3. Adversarial and security tests

Property-based/fuzz: Unicode slugs, Windows reserved names/ADS/UNC, JSON schema/parser, symlink and race, archive/zip-slip, HTML injection, YAML alias CPU bomb, CSV formulas, malicious content pretending to be policy, tool spoof, token expiration, cross-persona access, forged identity, replayed grant, outdated policy version, forged completion callback, duplicate import, stale leases, unauthorized recipient, private cache leak, path mutation, authorization time-of-check/time-of-use, SSRF redirects/private DNS, outbound exfil, subagent arbitrary command. Test negative paths in isolated environments, not real third-party services. Dependency audit and review sandbox restrictions. Verify secrets not in build logs, code, prompt, traces, exports, error/support bundle. Verify frontend CSP, CSRF, authorization on each object, malformed inputs and rate limits.

Use allowlisted mock HTTP destinations and sandbox fixture Git repo. Test real upstream branch protections only in a dedicated disposable authorized repository. For image artifact scope, test rejects MIME/extension and disguised embedded base64, HTML external img/script, active content, unsupported binaries. No test should fetch or generate media.

## 4. Provider contract matrix

| Provider | Initial test | Blocking conditions |
|---|---|---|
| Kindroid REST | owner-authorized synthetic character + private/group chat history and send; verify persona | wrong persona, 200 with embedded error, unbounded duplicate send, unsupported auth/context handling |
| Kindroid Apps | attached test Kin action submit/read, question/note permissions; measure credit | no approved route to local service, missing read path, can't prove recipient attribution |
| Hugr Gate | actual remote endpoint version handshake, typed decision, uncertainty and outage | unavailable mandatory service, unverified decisions/fallback |
| Ollama | E2B prompt/generate, cancellation, structured validation | wrong model, invalid schema, undisclosed limits |
| OpenAI-compatible | local server exact model test, usage/timeouts | pretend capability/protected data route |
| OpenRouter | opt-in synthetic prompt with routing/cost/privacy policy, no user data | policy mismatches, missing model, unexpected provider/spend |
| Aesir / Ugla | versioned API discovery; native or compatible transport test | no confirmed support or unsupported model/context; label planned |
| Others | descriptor/adapter conformance before enable | unsupported/cost/security contract failures |

Manual/import path remains available when provider fields do not exist. Do not label blog/life update export, full memory integration, app-tailnet route, per-persona chat switch or Mac support “working” without real proof. Reconfirm terms and quotas before publishing. History quota test mock or authorized low-volume; never deliberately hammer live endpoint.

## 5. Resource and load tests

Synthetic population: 1, 10, 70, 100, 300 identities; idle, sparse events, 30% active, worst-case burst; one backend, two physical backends, alias collision; large queue, long document. Simulated clock tests verify one day release cap and cooldown without waiting; soak real-time tests use actual 60s and real clocks. Candidate acceptance thresholds:
- 30-minute 70-idle run: zero inference and provider calls caused by queue heartbeat, P95 coordinator RSS target <128 MiB and average CPU target <1% of one core, no tight loop. Report actual measurements; target revisable, not marketing promise.
- 7-day mixed 70-identity run: no duplicate release or lost accepted brief; no unrelated identity reads/writes; all gates/cooldowns respected; track wait distribution and fairness across continuously eligible identities. Fairness property: each ready identity gets a step before any gets its next round under unweighted scheduling; weighted version bounded and starvation aging measured; exclude intentional blocks.
- Benchmark step inference times, prefill/context sizes, peak RAM/VRAM, actual tokens/s, provider credits/tokens, number of steps, failure/repair rate, power/temperature if supported. Test multiple quantizations and model revisions with exact configuration; no extrapolation across hardware without caveats.
- 1K, 8K, 16K, 64K real context as supported; read chapter chunking. Do not require long context if task decomposition works. Model default E2B benchmark intent fidelity, narrative era preservation, long-form coherence, structured data validity, sources, and completion rate. Stronger model comparison only opted in. If fail, improve orchestration or disclose limitations, not silently replace default.
- 100/300-identity simulated stress: scheduler and DB responsiveness, storage growth, backup/restore, no cap or quota leak. Report rather than promise every laptop can sustain arbitrary work.

## 6. Platform and recovery matrix

Linux amd64 native and ARM64 physical Pi 4/5 when available; Windows amd64 native process, service, paths, firewall, permissions and restore; optional ARM64 Windows later; macOS compile only initially, unverified until real run. Test fresh install without Python/Node/Docker/GPU; OS package alternatives documented. Test coordinator on Pi with remote Hugr Gate and auxiliary provider through private network; unplug remote service, rejoin, restore. Multiple workers do not share DB file. After hard kill and simulated power disruption, recover from last committed checkpoint, no temporary artifact release, no lost queue and no cooldown bypass. Test live disk-full and restore in synthetic data directory.

## 7. Research on character authenticity

Use controlled opt-in synthetic character cohorts with same starting profiles and different authorized stimuli:
- A: static profile only; B: recent personal events; C: group events; D: attributed artifact exchange.
- Compare no-action frequency, originality/diversity of intents, fidelity to identity, relevance to event, traceability of influences, consistency of narrative era, document quality and voluntary declines. Do not optimize toward high output. Use blind human raters and separate review of source accuracy.
- Compare single-response direction + multi-step E2B to larger model execution (authorized), note differences without equating agent model style and character intention.
- Compare instant bulk simulation vs human-scale maximum 1/day in synthetic environment for perceived naturalness; do not deploy disallowed bulk mode to real characters. Distinguish narrative, elapsed and compute times.
- Assess actual post-read recall by non-leading test after intervals, provenance/name recall, source recognition and partial-vs-full delivery evidence. Control prompts and record uncertainty; no inference of subjective consciousness.

## 8. Release gates

R0 docs and contract: charter locked, gaps/ADRs known.
R1 local mock vertical slice: queue -> required gate double -> executor -> artifact -> outbox, conformance tests.
R2 real authorized one-Kin proof with actual Hugr Gate and E2B provider, one intention reply, one complete artifact, no hidden prompts, report honest limitations.
R3 personal/group sourcing, per-persona consent, proven reading and attribution, private shares, copies and provenance; no scope leakage.
R4 portability and durability: Linux + Windows + physical Pi evidence, fault injection/recovery, backups, 70+ soak, resource budgets and cooldown.
R5 beta: sandbox security independent review, documentation, signed builds and threat disclosure, no critical known data escape or unauthorized actions. Do not release enabled automation before relevant gate.
Maintain readiness matrix and proof ledger; mark every untested provider and platform explicitly. No benchmark or “complete” claim without recorded artifact and test result.
