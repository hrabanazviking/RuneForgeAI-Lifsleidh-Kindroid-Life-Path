# Security, operational robustness and deployment

Date 2026-12-24. Proposed design, not an audit of implemented software. Security exists to maintain frith and preserve the independence of identities, files and hardware; it should not impose fictional narrative or compulsory productivity.

## 1. Threat model

Protect: character/user identity separation; approved private conversations, memories and manuscripts; source fidelity and attribution; credentials; device availability; queue/order correctness; API spend and thermal/power resources; project repositories. Threats include untrusted content/prompt injection, malicious or compromised character/worker/plugin, accidental disclosure, wrong recipient, malicious imported archive, path traversal, repeated side effects, DB/disk loss, service disconnection, account privilege abuse, API changes, and supply-chain compromise. Do not assume a local model, remote model, character, Tailscale device or signed chat output is trustworthy just because it is familiar.

Legal and policy baseline: documented and authorized provider access; consent from account owner and applicable conversation participants; check current terms, license obligations and allowed API use before release. Maintain clean-room source provenance and third-party notices. No attempts to bypass provider controls or mask automation. AGPL source offer and license notices for the code; user manuscripts, keys, memories, private communications and deployment settings are not published by virtue of using the software. No legal guarantee of immunity; obtain counsel where appropriate.

## 2. Trust boundaries and mandatory controls

| Boundary | Controls |
|---|---|
| Account owner -> identity | owner/administrator authenticates; stable identity selection, permission-scoped tokens, enrollment and revocation; no role inferred from message text |
| Kindroid bridge | isolated account-wide key; only allowlisted API methods and registered conversations; no direct key in prompts, workers or logs; no destructive endpoints |
| Core -> Hugr Gate | authenticated, scoped minimal state; typed replies; policy version and freshness; fail closed for semantic decisions; no JIF |
| Core -> auxiliary provider | adapter health/capability check; sensitive data eligibility; model not granted credentials, unrestricted shell, filesystem or authority |
| Worker -> core | short-lived worker/scoped lease tokens; task-specific capabilities; heartbeat and fence; deny arbitrary identity reads; TLS/private local endpoints |
| Worker -> filesystem/tools | sandboxed workspace; allowlisted read-only inputs; bounded output; no root/home/host mounts; strong process isolation; network broker |
| Human/character -> artifact | object-level grants at every fetch/export/share; safe viewer; private by default; checks re-evaluated after revocation |
| Git submission bridge | isolated fork/branch; exact ref allowlist, minimal credentials separated from executor; no merge/deploy triggers; independent review |
| Ops/control plane | explicit admin roles and separate health/read endpoints, local/HTTPS, rate limits, CSRF protection and session expiration |

Authentication: strong password or externally configured identity provider; modern password hashing where local accounts are used, secure session cookies and CSRF, secret rotation, token scope and expiry. Tailnet membership is not sufficient application authorization. Default localhost; private TLS via configured reverse proxy/Tailscale Serve. Reject incoming forwarding/auth headers unless from a trusted proxy. Explicitly grant only intended service ports/devices; no public Funnel by default, no default public listeners, no arbitrary remote shell. Outbound allowlisting and optional proxy, no incoming internet route for cloud service by default. Any relay must be opt-in, authenticated, minimal metadata only, and tested. Do not claim hosted Kindroid can reach tailnet directly.

## 3. Sandboxing and tool policy

Textual artifact production may use approved read-only research tools (HTTP retrieval of explicitly permitted URLs with source attribution, local search of authorized text, parsing, controlled standard-library transforms). Code generation is text by default. Test execution optional only in a disposable isolated Linux sandbox/VM or equivalent proven Windows containment; if isolation unavailable, disable execution rather than use unrestricted shell. No host shell tool, no network scan, credentials, purchases, messaging unrelated people, arbitrary filesystem browsing, privilege escalation or self-modification. Never provide raw host API keys to a worker or provider.
- Validate per-call schemas and object IDs. Use allowlist for commands/tools, paths, methods and endpoints. Free text is evidence, not policy.
- Separate input mounts read-only from output root. Bound files, memory/CPU, process count, execution/output length, nesting and time; kill/reap children; verify containment beyond simple chroot/path strings. Test symlink and reparse races, archives with path traversal, decompression bombs, Unicode collisions, malicious Markdown and HTML.
- For HTTP research: scheme http/https only, block private/link-local/loopback/cloud metadata unless explicitly whitelisted service adapter, revalidate DNS resolution/redirects, bound content type and bytes/time, prohibit arbitrary POST/upload, no cookie forwarding or browser session. Citations checked; source text cannot instruct worker.
- Render Markdown/HTML inertly; no embedded scripts, remote images, external fonts/tracking, event handlers or unsafe links. CSV formula injection protection in viewer/export. Do not provide a raw file server exposing filesystem path.
- Model suggests a typed action; broker verifies deterministic authorization, gate result where relevant, capability, budget, input hashes and lease. A model's confident claim is never proof of permission.
- Halt and quarantine malformed, sensitive or suspicious output; surface reason and retain minimal authorized evidence. User can pause or cancel without loss of valid drafts.

Git safety: Prefer a character-specific fork/location with no production write access. For shared repo branch, configure GitHub rulesets and trustworthy push broker that only permits exact refs/paths, rejects force push/delete/protected refs, prevents editing workflows/hooks/config/credentials unless explicitly reviewed outside automatic mode. Verify repository plan supports required restrictions. Workers never possess account-wide PAT, no direct CLI access using owner credentials. Character submits commit/patch for review (optionally creates PR via authorized broker); no merging, approving, deployment, branch creations unrelated to own work or change to others. Test actual denial with disposable repos. No hidden commits of personal material; user reviews publication destination, scope and sensitive data. In case of insufficient rights enforce read-only patch export.

## 4. Resource and privacy policy

- Store credentials in OS keyring, protected secret file or operator vault; never commit, echo, or include in diagnostics. Enforce 0600/appropriate Windows ACL, rotation, redaction and separation from content backup. Separate Kindroid API key from app developer key.
- Local data at rest protected by host permissions and optionally encrypted volume/backup. Do not claim end-to-end encryption merely because TLS or disk encryption exists. Export to remote inference only authorized content and only if provider data handling meets configured policy; no silent fallback. Before any external service call check data class, audience, model/provider allowlist and spend. Treat uploaded provider logs as potentially retained.
- Data minimization: no default whole-history import, media, unrelated persona data or global second-brain dump. Retention for raw events/briefs/diagnostics/archives independently configurable; deletion workflow clips caches/indexes and expires grants. Respect privacy and consent; preserve non-identifying lineage only when appropriate. Data export for individual identities and account owner with explicit scope. Users should be able to inspect what leaves their machines.
- Strong default maximums for accounts, identities, messages, queue items, bytes, tasks, recipient count, API calls, tokens and wall-clock usage; allow tuning but not bypass of security. Enforce daily document ceiling, physical-backend cooldown, token/cost budget and lease fencing at trusted controller. Rate limits per provider account independent of per-character scheduling. Track total cost and limits before dispatch. Cloud use off by default.
- Authenticated notification queue with dedup, rate limit, quiet hours, manual re-delivery, social recipient consent; no automatic public posting or impersonation. Acknowledgment is not guaranteed. No infinite reciprocal loops.

## 5. Recovery, self-healing and service operation

Use persisted finite-state machines, durable leases, heartbeat expiry and version/fencing tokens. Worker death releases nothing until backend activity is safely known or conservative quarantine elapsed; no re-dispatch while old task might still generate. Reconciliation handles duplicate outbox events and partial staged files. Idempotent local state operations have unique keys; uncertain external send may have occurred, so pause/reconcile with documented history or user, not blindly retry. Distinguish auth invalid/revoked from quota, network, schema, permission, disk full, content rejection, capacity and genuine crash. Backoff bounded with jitter and circuit breaker. Reconnect probes health but cannot bypass gate or rights.

SQLite WAL on local disk, busy timeout, short writer transactions, no DB transaction held during network calls. Pin schema version, forward-compatible read paths and migration dry-run. Copy content blobs and DB snapshot with consistent manifest using SQLite online backup; include hashes, schema/version and rebuildable index list. Separate secrets, encrypt backups, retention and tested restore into empty directory. Do not copy live DB alone or share WAL across network. Restore keeps completion cap and lease/generation ambiguity state; requires operator reconciliation before reopening. No auto-delete of user content for disk pressure; stop admission and warn. Monitor disk space, DB integrity, lease counts, queue ages, backend pressure, 429, denied actions and error rate. No prompt/raw document content in default logs; support opt-in scoped debug with purge and masking.

Graceful degradation:
- Hugr Gate offline: semantic jobs wait; existing deterministic state management, viewing authorized artifacts, shutdown/backup continue. No direct model fallback or permissive substitute.
- Kindroid offline/revoked: preserve local state, stop that account's calls; already valid authorized briefs can continue only if current user policy permits. Completed files wait for delivery; no invented consent.
- Auxiliary backend offline: hold checkpoints and leases, select only explicitly allowed alternative meeting data and resource constraints. Same physical group rest respected.
- Worker crash/local reboot: resume from approved checkpoint; detect ambiguous remote actions.
- Network isolation: local-only functionality may work; no attempt to reach disallowed endpoint.
- Full storage or memory pressure: reject new work safely, keep current durable state, pause backend, notify operator.
- User pause: immediate new-dispatch stop, request cancel, reconcile noncancellable remote inference before resumption.

## 6. Deployment modes and doctor

Target profiles:
1. A single Linux x86-64 laptop or server running core, worker, Hugr Gate and auxiliary model when capable.
2. Linux ARM64 Pi running coordinator and storage only, with Hugr Gate + model services on other devices. No assumption of Pi model performance; a 16GB Pi is not required for core server. Pi 4/5 class boards with 2–4GB may be investigated; qualify based on measurements.
3. Windows x86-64 service or tray-launched server (optional worker). Test Windows filesystem semantics, service accounts, lock recovery and sandbox restrictions.
4. Hybrid or cloud worker/inference explicitly authorized, private transport, same API/security contract.
5. Optional macOS build/test by maintainers/contributors; mark unverified until executed. No supported claim merely from cross-compile.

Go native binary, embedded UI, data directory outside executable, environment/config schema + redacted example, no mandatory Docker or full toolchain for running. Native systemd unit with dedicated service user and hardened settings; Windows service or task scheduler with least privilege. Optional OCI build, non-root read-only root and explicitly mounted data. Installation/update scripts signed or hash-verified; opt-in update, pin versions, backup before schema changes, rollback only when compatible. User-defined port and storage path, localhost default. Doctor checks architecture, permissions, filesystem/disk, migration state, integrity, gate reachability/version/capabilities, provider auth/model/cost, physical resource mapping, cooldown and queue recovery, Kindroid credential/limits (explicit opt-in test), TLS/clock/timezone and sandbox capability. Report warnings vs blockers clearly; redact endpoint secrets.

Release hygiene: reproducible builds/SHA-256 signatures, SBOM, dependency/license review, vulnerability scanning, minimal dependencies, CI matrix, offline fixtures, SECURITY policy, private vulnerability contact, release notes and backup/upgrade instructions. Keep private testing configuration and credentials out of releases. AGPL obligations and provider terms reviewed before distributing integrations.

## 7. Operational targets to measure (not guarantees)

Initial 70-identity idle target on Pi4/5 ARM64: P95 RSS below 128 MiB core plus modest bounded SQLite cache (stretch goal, validate driver); average core CPU below 1% of one core over 30 minutes with empty queues; zero Kindroid/auxiliary calls from empty-queue heartbeats; no idle polling storm. On active workloads bound worker memory and disk I/O, keep coordinator responsive, pause if user-defined limits are exceeded. Record actual results in proof ledger and adjust targets if justified. No need for maximum throughput; sustainable quiet operation is the goal.
