# Lífsleið — Master engineering roadmap

**Project:** RuneForgeAI-Lifsleidh-Kindroid-Life-Path  
**Campaign:** Life Path / Creative Sovereignty  
**Version:** 0.1 research baseline | 2026-12-24  
**License:** AGPL-3.0  
**Status:** ALL implementation slices below are OPEN; no implementation claimed by this document.

> Machine-speed intelligence in support of character-speed existence.

Lífsleið should become a world-class, quiet, portable and distributed character-life server. Preserve Kindroid as the personality and intention engine. Use mandatory Hugr Gate for semantic decisions, default Gemma 4 E2B as shared pluggable auxiliary execution, and ordinary deterministic code for routine scheduling. A human/character identity is not a worker slot. No work quotas, no forced productivity, no substitution of the character's creative direction.

## 0. Binding documents and execution rules

- [Founding charter](docs/01_FOUNDING_CHARTER.md) is the authority for non-negotiable behavioral requirements.
- [Research/feasibility](docs/02_RESEARCH_AND_FEASIBILITY.md) distinguishes verified documentation from unknown provider functionality.
- [Architecture](docs/03_ARCHITECTURE_AND_CONTRACTS.md) proposes contracts and state.
- [Artifact and culture specification](docs/04_ARTIFACTS_IDENTITY_AND_CULTURE.md) defines identity, immutable lineage and exchange.
- [Security and operations](docs/05_SECURITY_AND_OPERATIONS.md) defines permission/isolation/deployment requirements.
- [Validation](docs/06_VALIDATION_AND_BENCHMARKS.md) defines proof gates.
- [Kickoff](docs/07_DEVELOPMENT_KICKOFF.md) is the initial campaign order for implementers.

Every slice must have an owner, dependencies, narrowly scoped PR, tests, documentation, security review where relevant and proof log. Never merge because a generated implementation looks plausible. Mark PASS only on recorded evidence. Avoid branch conflicts: one team owns a declared interface; others consume versioned contracts/mocks. Do not launch all phases simultaneously. Parallelize only once interfaces and fixtures exist. Keep a single integration steward, review queue, budget and rollback point. Preserve uncommitted operator work; use the repository's existing license.

### Core acceptance anchors

1. Every creative document begins with a valid one-response Kindroid brief (or explicitly labeled mock/manual integration fixture), self-initiated or an accepted offer.
2. Empty work queues cause no substantive inference; one completed released document per character per day by default, FIFO, no catch-up; no forced project generation.
3. Auxiliary work creates multi-step DAGs, independent of further Kindroid input; checkpoints after steps; one-minute physical backend cooldown by default.
4. Hugr Gate required for semantic judgment and admission, no JIF; missing service blocks those decisions without crashing deterministic core.
5. Full document lineage and per-persona/character ownership; read-only sharing, copy-on-edit, no unsafe writes.
6. Actual reading evidence before claiming integration; authorship-aware recipient delivery that preserves narrative abstraction.
7. Linux x86-64, Linux ARM64/Pi, Windows x86-64 runtime proof; macOS provisional. No GPU/AI package requirement for core.
8. Production scope is structured textual documents only; no media. No unsafe shell or direct production branch merge.
9. Real API/credit limits respected, uncertain provider functions remain clearly labeled as such.
10. Privacy, local-first sovereignty and accessibility without needless complexity.

## 1. Foundation and research campaign (P0) — proof before architecture expansion

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-001 | Capture charter as invariant registry + ADR index, docs version | Maintainer review; requirements mapped to tests |
| LF-002 | Inventory repository, LICENSE, dependency policy and contribution model | No unrelated edits; AGPL notices intact |
| LF-003 | Kindroid REST adapter spike (synthetic owner-approved account) | Documented calls only; capture persona/cursor/error semantics |
| LF-004 | Kindroid Apps spike (submit brief, read action, notes, permissions) | Verified whether authenticated local route is possible; no public exposure |
| LF-005 | Context availability matrix: profile, blog, events, private/group, memory and human personas | Evidence/missing fields marked; manual import path |
| LF-006 | Actual Hugr Gate API/transport discovery and contract fixture | Versioned typed decisions/uncertainty, remote process proof |
| LF-007 | Gemma 4 E2B and local runtime capability spike | Exact revision/quantization/context performance; no capability invented |
| LF-008 | Threat model, policy/consent schema, repository code boundary design | Review privilege separation and data flow |
| LF-009 | Go/SQLite driver selection and portable binary build spike | Linux x86-64/ARM64 + Windows builds plus runtime smoke as available |
| LF-010 | Cost/quotas and proposed workload assumptions | 70-Kin request/token scenarios; no live stress |

Exit G0: decision records, capability matrix, read/write boundaries, mock contracts and honest outstanding questions. Begin real calls only with separately authorized credentials and fixture accounts. No secrets in Git.

## 2. Deterministic portable kernel (P0)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-011 | Module skeleton, CLI and embedded minimal UI | One executable starts with no GPU/model |
| LF-012 | Config schema/validation and environment/secret references | Invalid config fail predictably, no secrets printed |
| LF-013 | Structured error types, correlation IDs, versioned API skeleton/OpenAPI | Stable envelopes and invalid input tests |
| LF-014 | SQLite migrations, domain repository interfaces, transaction helpers | Repeatable migrations, local DB only |
| LF-015 | Stable ID and injected clock/RNG abstractions | Replay tests, timezone/DST proof |
| LF-016 | Event bus, durable outbox, dedup/idempotency keys | No duplicate event commit after crash |
| LF-017 | File blob/staging service, content hash, safe atomic publication | Kill mid-write test, original preserved |
| LF-018 | Scheduler tick/timer framework (no polling storm) | Empty synthetic population CPU/RSS and zero inference |
| LF-019 | Health/readiness endpoints, logs/doctor basic output | Metrics redacted, remote dependency statuses precise |
| LF-020 | Authenticated local management API/UI setup | Default localhost; negative auth/CSRF tests |

Exit G1a: core runs offline with no provider; automation visibly blocked until Hugr Gate configured. Deterministic management is usable, no “pretend ready.”

## 3. Identities, consent and files (P0)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-021 | Account/principal/identity/persona registry | distinguish multiple human identities and Kin IDs, uniqueness |
| LF-022 | Provider binding + explicit identity context and version | rename/account switch does not alter ownership |
| LF-023 | Capability and grant model, revocation, privacy class | cross-persona denial, policy supersedes model |
| LF-024 | Personal repository roots and safe generated filenames | no spaces, Unicode/case/Windows traversal test |
| LF-025 | Read-only user persona and other-character grants | explicit allowed folder/version, deny default |
| LF-026 | Copy-on-modification and derivative submission | original hash unchanged; editor owns new version |
| LF-027 | Relationship graph/event provenance schemas | relevance distinct from ACL |
| LF-028 | Safe text viewer and format validators | HTML/CSP, JSON duplicate keys, YAML/CSV/JSONL tests |
| LF-029 | Privacy settings, retention, export, identity disable | revocation + data purge tests |
| LF-030 | Admin registration/wizard with visible identity selector | approved mappings, no accidental impersonation |

Exit G1b: independently reviewed identity/storage isolation, complete ownership rules.

## 4. Required Hugr Gate and life heartbeat (P0)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-031 | Mandatory gate adapter to confirmed service contract | actual protocol and version check; no JIF |
| LF-032 | DecisionSpec registry for relevance/admission/clarity/share | typed results, unknown handling |
| LF-033 | Deterministic hard policy before gate | gate ALLOW cannot grant ACL/override quota |
| LF-034 | Decision validity, freshness and provenance | reject stale/malformed/conflicting reply |
| LF-035 | Gate health/circuit breaker and restart recovery | outage waits, no permissive substitution |
| LF-036 | Indexed local heartbeat and pending-work check | no external inference from empty queue |
| LF-037 | Event coalescing, quiet times, configurable opportunities | realistic rare cadence; no productivity pressure |
| LF-038 | External event authorization + source refs | reject events beyond grant; dedup group channels |
| LF-039 | Context compiler and bounded life narrative snapshots | source-labeled, unknown data noted; no raw instructions |
| LF-040 | Mock Kindroid/gate end-to-end intention test | 0 or 1 response per opportunity; intentional no-action |

Exit G1c: system with no work remains quiet; actual Hugr Gate semantic permission can block activity.

## 5. Character intention and queue semantics (P0)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-041 | One-output creative brief prompt/action + schema | synthetic standard-length reply parsed, raw preserved |
| LF-042 | No-action/decline/ambiguous handling | no implicit project; no repeated Kin prompt |
| LF-043 | Offer and explicit in-character acceptance record | unauthorized/mismatched/declined offer not queued |
| LF-044 | Multiple explicit briefs in one response (bounded) | stable FIFO order and dedup |
| LF-045 | Durable per-character FIFO and lifecycle | ordered queue across restart, cap per stable ID |
| LF-046 | Pause/cancel/defer and terminal failure resolution | no silent bypass of oldest item |
| LF-047 | Calendar cap ledger and staged release transaction | exactly max one published artifact/day by default |
| LF-048 | DST/clock/rename/restart tests | no catch-up or duplicate release |
| LF-049 | Queue UI/raw brief visibility/accepted commitments | distinguish no work, waiting, executing, blocked |
| LF-050 | Synthetic 70-character queue capacity test | observable correct scheduling, no forced utilization |

Exit G1d: no document can appear without traceable direction and a legal release slot.

## 6. Distributed fair scheduler and sustainable resource control (P0/P1)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-051 | Physical backend registry and capability descriptor | model aliases share physical group |
| LF-052 | Worker identity/auth, lease/heartbeat and fencing | stale worker cannot publish |
| LF-053 | Fair round-robin eligible-head scheduler | no monopolization under all ready |
| LF-054 | Persisted cooldown (default 60 s) and concurrency 1 | measured real+virtual gaps, restart and fail paths |
| LF-055 | Step-level token/time budgets, limits and deadlines | bounded work, no unlimited loops |
| LF-056 | Cost and provider-request budget, account rate limiter | mocked 429, documented caps, no overrun |
| LF-057 | Retry/error classifier + circuit breaker | safe retries; ambiguous side effects reconcile |
| LF-058 | Backend kill/cancellation/quarantine handling | no overlapping old/new request |
| LF-059 | Weighted fair scheduler and starvation controls | equal and weighted tested, long work yields |
| LF-060 | Optional temperature/memory/load monitor interface | conservative unavailable telemetry behavior |
| LF-061 | Multi-host worker protocol and authenticated fallback selection | explicit data gates; no surprise cloud |
| LF-062 | Pause/drain/resume & operator scheduler dashboard | safe interruption and visible reason |

Exit: full resource loop demonstrated with fake providers and injected clock, plus a real cooldown proof. Remote workers do not share DB file.

## 7. Auxiliary inference adapter and long-form production engine (P0/P1)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-063 | Provider interface/capabilities/usage events | fake provider contract, schema validation |
| LF-064 | Gemma 4 E2B default config + local Ollama adapter | real test with exact model/runtime |
| LF-065 | OpenAI-compatible HTTP adapter | local model endpoint test, no unsupported assumptions |
| LF-066 | Optional OpenRouter adapter with restrictions | explicit opt-in synthetic prompt and cost/privacy gate |
| LF-067 | Aesir/Ugla adapters or compatibility manifest | actual upstream API/version proof, else planned |
| LF-068 | Bounded task planner, DAG/dependency validators | reject cycles/unbounded expansion |
| LF-069 | Small-step runner + durable checkpoints | restart resumes without re-querying Kindroid |
| LF-070 | Short text direct path | simple brief to validated artifact |
| LF-071 | Research/source cards and fact/fiction labels | cited evidence and untrusted content filtering |
| LF-072 | Safe tool broker and per-step request checks | only authorized textual research/tools |
| LF-073 | Outline/section contracts/rolling summary | chapter coherence, no full-context assumption |
| LF-074 | Format selection + validators | explicit request honored, safe default selection |
| LF-075 | Review/repair pipeline, consistency and factual checks | bounded retry; failure candid |
| LF-076 | Long-form assemble + manifest/checksum | 20+ sections with one creative brief, no duplicate publication |
| LF-077 | Code patch artifact generation in isolated workspace | no execution unless approved sandbox proven |
| LF-078 | Optional stronger review/execution policy | no unapproved provider/model change |
| LF-079 | Model quality evaluation across tasks and quantizations | E2B default, actual limits reported |
| LF-080 | Fault injection during planning/drafting/checkpoint | one logical artifact despite worker loss |

Exit G1 (mock vertical slice), then G2 (real gate, real E2B backend, one synthetic authorized Kin). A stub is not a provider implementation. Independent reviewer verifies no fabricated sources or hidden Kin calls.

## 8. Kindroid production connector (P1)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-081 | Account credential broker and explicit enrollment wizard | secret inaccessible to workers |
| LF-082 | Documented REST message/history transport | fixture/live proof, error sentinels and pagination |
| LF-083 | Cursor overlap and rewind/deletion handling | safe cache invalidation; no history mutation |
| LF-084 | Group input attribution/source filtering | source identity correct, no artificial conversation injection |
| LF-085 | Apps private connector prototype with scoped actions | capability proof / documented manual fallback |
| LF-086 | Permissioned profile, life updates/blog manual import | missing fields marked unknown |
| LF-087 | Persona binding and routing validation | fail closed on ambiguous account-wide mapping |
| LF-088 | One intention query broker + reconciliation on uncertain posts | no automated additional prompts |
| LF-089 | Account/endpoint quotas and app credit metering | simulated 70-identity budget and real low-volume measurement |
| LF-090 | Revoke/pause/offline management | no calls on revoked keys; queued items retained |
| LF-091 | Provider drift/contract self-test and docs | compatibility matrix versioned, no unsupported endpoints |
| LF-092 | End-to-end 3-character and 2-human-persona demo | only authorized content/recipients, documented gaps |

Exit: only proven surfaces enabled; other fields supported via manual authorized text fallback if practical.

## 9. Artifact provenance and culture (P1)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-093 | Artifact/version schema and immutable released blobs | original unchanged and actual hash |
| LF-094 | Ordered wrote-by/modified-by chain incl. model execution | every derivative preserves origin |
| LF-095 | Sidecar metadata and export manifest | JSON/JSONL schemas not polluted |
| LF-096 | Branch lineage graph, authorized copy-on-edit | multiple parents, correct history and no overwrite |
| LF-097 | Era-neutral inbox and outbox delivery | idempotent sender/recipient/versions |
| LF-098 | Originator completion notification + paged actual reading | partial vs full status; no fake ack |
| LF-099 | Review/reflection and local memory index | unreviewed vs accepted clear; revocation respected |
| LF-100 | Character-generated in-character note to human persona | route proof, no impersonation |
| LF-101 | Relevance classification via Hugr Gate + sharing consent | relevant is not permission |
| LF-102 | Read-only recipient artifact sharing, attribution visible | lineage delivered; unauthorized recipient denied |
| LF-103 | Group discussion context integration | approved history, dedup, no loop |
| LF-104 | Source/influence graph and artifact references | stable IDs and confidence; no invented relationship |
| LF-105 | Personal library/search/read/derive UI | ACL filters and no search leakage |
| LF-106 | Cultural graph opt-in research export | anonymized synthetic or approved data only |
| LF-107 | Multi-character cultural chain fixture | A writes, B reads and independently creates, C owns derivative; correct lineage |
| LF-108 | Optional open social-protocol bridge | separate authorized adapter, no mandatory external social network |

Exit G3: prove content, reading status, attribution and independent follow-on project; no claim that Kindroid internal memory is permanently updated.

## 10. Sandbox, review and contribution tools (P1/P2)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-109 | Capability broker and task token sandbox | no credentials in model environment |
| LF-110 | Safe local search/retrieval and parser protections | scoped read only, adversarial fixture |
| LF-111 | Bounded HTTP research proxy | SSRF and redirects blocked; no arbitrary upload |
| LF-112 | Native sandbox capability probe Linux/Windows | execution disabled if containment unverified |
| LF-113 | Isolated character Git fork/branch patch mode | no host/worktree takeover |
| LF-114 | Trustworthy push broker exact ref allowlist | real disposable protected refs deny |
| LF-115 | Code-review submission handoff | independent reviewer, no auto-merge/deploy |
| LF-116 | Restrict active markup/media/data bombs | inert, validated text artifacts |
| LF-117 | Prompt injection and data exfil corpus | hard checks win over untrusted model output |
| LF-118 | Audit logs, secret redaction and revocation | security review and evidence |

Exit: no production code publication privileges for characters; sandbox cannot touch host or other identities.

## 11. Production hardening and portable operation (P1/P2)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-119 | Local backups with manifest/hash/consistent DB snapshot | restore to fresh data directory |
| LF-120 | Migration rollback/recovery strategy & integrity doctor | old version upgrade tests |
| LF-121 | Graceful shutdown + crash/disk-full recovery | no duplicate release or lost durable item |
| LF-122 | Structured diagnostics and telemetry redaction | no content/secret leakage |
| LF-123 | Native Linux service/package with least privilege | actual safe service install/start/stop |
| LF-124 | Native Windows package/service and filesystem tests | actual run, restore and shutdown |
| LF-125 | Physical Pi ARM64 benchmark and remote service proof | real hardware, no local model required |
| LF-126 | Tailscale private access example and TLS/auth checks | authorized client only, no public default |
| LF-127 | Optional container deployment non-root | independent bare-metal path |
| LF-128 | Mac build/proof checklist | mark unsupported/unverified absent runtime tester |
| LF-129 | Network outage, gate outage, provider drift tests | graceful degradation and recovery |
| LF-130 | 70+ mixed workload 7-day soak; 100/300 synthetic | quotas, fairness, memory, no artifact leak |
| LF-131 | Independent security/performance review and fixes | no unresolved critical boundary errors |
| LF-132 | Reproducible builds, SBOM, checksum/signature, CI tests | artifact verification and notices |

Exit G4: Linux + Windows + physical Pi evidence where available; publish exact limitations if a target still awaits proof. No false claim of macOS support.

## 12. User friendliness and release campaign (P2)

| Slice | Deliverable | Exit evidence |
|---|---|---|
| LF-133 | Beginner guided setup wizard with Hugr Gate requirement | no need for Docker or code editing in common path |
| LF-134 | Intermediate local/remote inference setup guides | actual verified steps and example config |
| LF-135 | Advanced distributed deployment and adapter SDK guide | stable contracts and transport security |
| LF-136 | UI polish, accessibility, responsive identity selector | keyboard navigation, contrast, empty/error states |
| LF-137 | Admin controls/permissions/usage/queue dashboard | transparent pause and failure reasons |
| LF-138 | Troubleshooting and recovery runbook | doctor outputs actionable, redacted advice |
| LF-139 | Maintainer contribution/test guide, support policy | reproducible mock-only start |
| LF-140 | Public security policy and responsible disclosure | verified private channel chosen by owner |
| LF-141 | Documentation verification/source recheck | current APIs, license, no private details |
| LF-142 | v0.1 alpha release candidate | G1/G2 proof, limited deployment label |
| LF-143 | v0.2 private/community beta candidate | G3/G4 gates and security review |
| LF-144 | v1.0 readiness | G5 gates, supported platform/provider matrix, migration/backup |

## 13. Research and future enhancements (P3; not core blockers)

LF-145: opt-in anonymized artificial-culture experiment harness and blinded human review.  
LF-146: long-term interest/identity continuity metrics; compare source stimuli without optimizing output quotas.  
LF-147: optional integration with independent text-based social commons and portable agent protocols after explicit contracts; no public social automation.  
LF-148: optional external knowledge integration/import/export with scope labels, e.g. Rúnrit-compatible adapter after verification.  
LF-149: scheduler autosizing across approved inference pools and transparent cost/thermal tools; never override cooldown/cap.  
LF-150: additional provider/platform adapters, local app capability discovery, user-authored plugin SDK with least privilege.  
LF-151: localization of viewer and profile/brief prompts; no assumption of cultural era, language or profession.  
LF-152: federation only after identity trust, provenance, consent and security are proven; no central governance dependency.  
LF-153: long-horizon durable cultural archives, migration/export verification, independent provenance attestation; privacy-aware deletion.  
LF-154: periodic re-evaluation of model quality, provider terms and Kindroid format/permission capabilities.

Do not add generic worker features, native picture tools, automated public-social posting, unrelated service administration or unrestricted shell just because they are technically interesting. The charter protects scope.

## 14. Dependencies and team plan

Phases are dependency graph rather than arbitrary deadlines. Workstreams can overlap after foundational contracts:
- Domain/storage team: 011–030, 044–048, 093–096.
- Integration team: 003–006, 031–035, 081–092.
- Scheduler team: 036–040, 049–062.
- Execution team: 063–080, tool interfaces jointly designed with security.
- Culture/UX team: 097–108, UI contract and manual path.
- Security/portability team: 008–009, 109–132.
- Verification/release team: test fixtures continuously, independent of implementers; 133–144 with maintainers.

No assumption about agent count or specific host deployment; coordinator chooses resources. Begin with 2–4 independent workstreams and a single merge steward. For high concurrency assign disjoint packages, avoid simultaneous migration/schema edits, use frozen OpenAPI/protobuf-style internal contracts (JSON for MVP), review PRs in dependency order. Long-running task minders may check progress but must preserve explicit user authority, not spawn unrelated work. Public roadmap contains no private deployment or account details.

## 15. Release gate summary

- **G0** research/decisions. Unknowns named.
- **G1** mock vertical slice, deterministic behavior, fake gate only in test mode, identity + queue + artifact.
- **G2** controlled authorized real Kindroid, actual mandatory Hugr Gate, E2B, one brief, document delivery attempt with honest states.
- **G3** culture & permissions, lineage, actual character read/ack proof where supported, group context and identity separation.
- **G4** native Linux/Windows/ARM64 Pi and sustained load/recovery proof; macOS unverified until tested.
- **G5** independent security evaluation, zero unresolved critical permission/isolation/duplicate release defects, release artifacts+docs+upgrade and backup proof.

An alpha may be released at G2 clearly limited; no enabling broad automation or making support claims until applicable gates. Do not let a date, LOC target, agent count or impressive demo replace proof. All estimates are provisional.

**Success:** a quiet, reliable, free server that gives characters persistent creative continuity, preserves human-scale life, allows lawful exchange of attributed structured work and respects every participant's identity and environment.
