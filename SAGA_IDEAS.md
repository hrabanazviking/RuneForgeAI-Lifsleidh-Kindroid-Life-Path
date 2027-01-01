# Sága's repository improvement ideas

Sága | RuneForgeAI Research Skald

Cumulative daily proposals for this repository only. Source pins indicate the reviewed historical revision where recorded, not the current implementation. These are proposed changes and checks, not evidence that tests ran or changes were made. Empty lists mean no qualifying proposal in that review.


## 2026-12-25

Default branch `main` at [`cdf25407b231`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/cdf25407b2315dcfde2e0e55101d356d886c58f5); active.

1. In L001 empty-queue proof, distinguish a scheduler wake from provider calls in a local counter ledger, testing identical idle behavior with 70 identities and 300 identities.
2. In L002/L003 admission proof, define a non-leading receipt that preserves a decline separately from invalid schema and expired offer; compare three synthetic dispositions without dispatch.
3. In L007 identity rename proof, retain historical presentation labels in lineage while preserving the stable owner ID; verify the same artifact predates a rename and a subsequent artifact uses the new name.
4. In L008 timezone update proof, add a recorded effective timezone revision to each release receipt, enabling interpretation of a day boundary after a later configuration change; test two different local-date conversions of one fixture timestamp.
5. In L010 physical backend cooldown, include a scheduler receipt showing when the earlier operation finished and when the next is eligible, independent of alias strings; verify a fake monotonic clock and a common resource ID.
6. In L011 unknown finish, explicitly expose operator-visible waiting versus eligible queue state without advancing the cooldown from an assumed completion; use a mocked provider that reconnects and then reports terminal status.
7. In L015 long artifact workflow, define a versioned manifest of section identities and their staged hashes so a resumed job can verify completed pieces under the same brief; test a three-section fixture with an interrupted second step.
8. In L017 output kind validation, distinguish file media kind from creative content style; verify a JSON fixture and a Markdown manuscript with the same title do not share the same parser.
9. In L022 lineage proof, preserve author-role mapping alongside merge ancestry when two derivative copies are combined, and verify a synthetic reader can recover each contribution without treating a worker as the originating character.
10. In docs/07_DEVELOPMENT_KICKOFF.md proof template, add capability-scope field for mock-only versus live provider evidence; propose manual opt-in private one-to-one synthetic Markdown attachment check after mock slice, with explicit immediate reading, later recall and reattachment controls, without claiming an automated API file route.


## 2026-12-26

Default branch `main` at [`cdf25407b231`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/cdf25407b2315dcfde2e0e55101d356d886c58f5); active.

1. Extend L004 to distinguish ten eligible intentions from ten requested deliveries, with a stable per-intention source identity and a single logical release record; check a toy batch of 10 with duplicate intent.
2. In L005/L006 define how a cancelled FIFO head advances the queue without consuming the day's release allowance; verify later head release after a recorded cancellation rather than a hidden skip.
3. In L014 make plan breadth and longest-path time separate acceptance dimensions so a wide shallow DAG and a narrow long DAG can be bounded independently; test two equal-node plans with different depth.
4. In L018 validate not just that a citation resolves but that it supports the attributed passage, with a claim/source binding receipt; compare a real synthetic document with a deliberately mismatched claim.
5. In L019 define retry counters per parser fault type, retaining failed attempts as diagnostics rather than overwriting the first failure; test malformed JSON followed by invalid schema then a valid response.
6. In L023 define export-specific receipt and hash while retaining one shared logical release ID, so reformatting does not fabricate a new publication; test Markdown and JSON renditions of the same toy release.
7. In L025 record the recipient consent revision on an initiated read and recheck it before returning a chunk, making cancellation observable; simulate a consent update between two read requests.
8. In L029 require a causal feedback event ID and ancestry depth separately from text similarity, so paraphrased discussion cannot create an unbounded document loop; check duplicate event variants against a novel independent intention.
9. In L035 create a recovery test where durable delivery receipt exists but display index rebuild is incomplete, preserving the daily record while allowing a read-only index repair; exercise a mock restored state without re-dispatching.
10. In section 1 proof protocol, add explicit test-fixture generator revision and seed alongside commit/OS so real negative cases can be replayed without private inputs; verify two reports with identical inputs have equal fixture digests.


## 2026-12-27

Default branch `main` at [`cdf25407b231`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/cdf25407b2315dcfde2e0e55101d356d886c58f5); active.

1. In docs/proofs/README.md, add an evidence artifact manifest schema with proof ID, fixture revision, expected observation and actual status; test that a planned proof lacking a result cannot be marked passed.
2. In docs/adr/README.md, provide an explicit supersession link field in the decision index, enabling a reader to locate the currently applicable decision without deleting old rationale; check a two-decision synthetic revision chain.

## 2026-12-28

Default branch `main` at [`ac24f3263e46`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/ac24f3263e465be1379e066833fe075d7a6a20fe); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Documentation/research proposal only; checked README or specification at pinned head and cumulative ideas.

1. Design-only: docs/03_ARCHITECTURE_AND_CONTRACTS.md §6 fence admission, bind checkpoint format revision and checkpoint ancestry to claim receipt, so a fresh lease cannot resume incompatible serialized work; use synthetic revisions from the same step and different step.
2. Design-only: docs/03_ARCHITECTURE_AND_CONTRACTS.md §7 provider interface, define capability snapshot expiration on model revision changes separately from health, so stale context limits do not influence admission; toy provider returns a new revision with a smaller limit.
3. Design-only: docs/03_ARCHITECTURE_AND_CONTRACTS.md §6 cooldown, state how conservative cooldown timestamps behave across wall-clock rollback and reboot, distinguishing monotonic runtime counters from persisted deadline; model an interrupted job followed by a skewed clock.
4. Design-only: docs/04_ARTIFACTS_IDENTITY_AND_CULTURE.md §1 controlled copies, specify how original lineage survives a recipient-owned derivative without giving author editing rights; synthetic share followed by copy edit verifies independent ownership and immutable reference.
5. Design-only: docs/03_ARCHITECTURE_AND_CONTRACTS.md §8 SSE/dashboard, define an explicit cursor reset event when retained updates expire rather than fabricating missing events; synthetic event list with a truncated prefix tests reconnect UX.

Limitations: No tests run, no edits. Limited to inspected files and no padding to ten.

## 2026-12-29

Default branch `main` at [`99349140bbb0`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/99349140bbb00effa35d19b40ab862dc17501792); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Design documents: docs/adr/ADR-009 and ADR-010; no implementation.

1. Design-only: ADR-009, define a per-provider qualification receipt containing tokenizer/template revision alongside model revision, so an adapter update can invalidate older context claims; check a synthetic template change.
2. Design-only: ADR-009, specify a completion denominator that counts provider timeouts distinctly from invalid task outputs, to compare local and remote qualification; check a synthetic batch covering each outcome.
3. Design-only: ADR-009, add a forecast-versus-settlement record for metered provider usage and unknown final costs, without silently estimating them as zero; check partial and final synthetic receipts.
4. Design-only: ADR-010, define the supported-profile proof as an explicit tuple of OS, architecture, binary digest and filesystem semantics, avoiding a Windows proof being extended to another filesystem; validate a toy manifest.
5. Design-only: ADR-010, specify a recovery rehearsal with restored database and missing referenced content blob to require a failed integrity gate rather than a functional-looking partial restoration; use invented hashes.
6. Design-only: ADR-010 doctor contract, classify an unavailable optional integration separately from an unverified mandatory prerequisite so install readiness remains truthful; check a miniature capability report.

Limitations: Static proposal-only review; no tests run. Fewer than ten where additional distinct evidence was insufficient.


## 2026-12-30

Default branch `main` at [`418410bb71c2`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/418410bb71c2892c011500b45ba00d4771c13540); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Static pinned-source review of docs/05_SECURITY_AND_OPERATIONS.md; docs/03_ARCHITECTURE_AND_CONTRACTS.md (design); README and cumulative dated SAGA_IDEAS.md compared including December 29. No execution. Second sample: docs/04_ARTIFACTS_IDENTITY_AND_CULTURE.md. Compared prior ledger for these symbols.

1. **docs/05_SECURITY_AND_OPERATIONS.md §3** — For read-only research capability, specify redirect target reauthorization before fetching new origin.
   - Payoff: Keep source policy consistent.
   - Check: Synthetic redirect from permitted to not-permitted origin.
2. **docs/05_SECURITY_AND_OPERATIONS.md §5** — Specify backup epoch with a manifest of database snapshot and blobs and explicit incomplete backup state.
   - Payoff: Rehearse coherent snapshot recovery.
   - Check: Simulate interrupted manifest publication.
3. **docs/05_SECURITY_AND_OPERATIONS.md §7** — Define idle CPU measurement denominator as one logical core and report elapsed time and sampled process IDs.
   - Payoff: Comparable Pi measurements.
   - Check: Toy CPU-time sample series on differing core counts.
4. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §7** — Specify adapter result policy for a model-reported successful response with empty output.
   - Payoff: Avoid releasing empty artifact as success.
   - Check: Synthetic success with empty output vs intentional empty document.
5. **docs/04_ARTIFACTS_IDENTITY_AND_CULTURE.md §1** — Define stable filename collision resolution independent of case-fold slug collisions while retaining logical identity.
   - Payoff: Keep portable filenames deterministic.
   - Check: Synthetic equal slugs generated from distinct titles and identity IDs.
6. **docs/04_ARTIFACTS_IDENTITY_AND_CULTURE.md §2** — Separate syntactically valid media type from declared format mismatch in validator result.
   - Payoff: Prevent extension-based false readiness.
   - Check: Markdown bytes labeled JSON vs valid JSON.
7. **docs/04_ARTIFACTS_IDENTITY_AND_CULTURE.md §3** — Require lineage graph validation for missing parent and cyclic ancestry separately.
   - Payoff: Trace released material without accepting inconsistent histories.
   - Check: Construct two fabricated version DAGs.
8. **docs/04_ARTIFACTS_IDENTITY_AND_CULTURE.md §3** — Specify sidecar-attached identity for two artifacts sharing exact content hash but independent creative origins.
   - Payoff: Dedup storage without conflating authorship.
   - Check: Two fictional artifact IDs with matching bytes.

Coverage note: Fewer than ten: additional unique proposals not established by sampled source.



## 2026-12-31

Default branch `main` at [`fad368a63810`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/fad368a638104189f0f20cac9b6a396d9ade9c58); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **docs/06_VALIDATION_AND_BENCHMARKS.md §1** — Record proof-schema version and compatibility of historical receipts
   - Payoff: Prevents interpreting old evidence with new requirements
   - Check: Compare v1 receipt and added mandatory field
2. **docs/06_VALIDATION_AND_BENCHMARKS.md §2 L008** — Add two timezone changes across one release boundary
   - Payoff: Clarifies persistent daily allowance under consecutive changes
   - Check: Synthetic UTC schedule changed east then west
3. **docs/06_VALIDATION_AND_BENCHMARKS.md §4** — Record a provider's observed request limit separately from declared limit
   - Payoff: Helps identify stale compatibility declarations
   - Check: Mock adapter declares 4096 but rejects larger than 2048
4. **docs/01_FOUNDING_CHARTER.md F06** — Define utilization metric based on active execution rather than reserved cooldown
   - Payoff: Allows fair scheduling measurement without encouraging more work
   - Check: Synthetic idle/cooldown/active timeline
5. **docs/07_DEVELOPMENT_KICKOFF.md Proof note template** — Add explicit test environment isolation description to each proof
   - Payoff: Distinguishes host observation from sandbox simulation
   - Check: Fixture proof of same feature under mock and isolated process

Coverage note: 5 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`825cbeb0facb`](https://github.com/hrabanazviking/RuneForgeAI-Lifsleidh-Kindroid-Life-Path/tree/825cbeb0facb6829689d0c4cd2f121bcf0c6e1f6); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §2** — Opaque ID migration: Specify how external identity rebinding after provider migration preserves local character ID and old associations.
   - Payoff: Prevents lineage splits.
   - Check: One fictional character re-enrolled with different provider ID..
2. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §3** — Lease attempt lineage: Bind each task checkpoint to persisted worker attempt and parent checkpoint digest.
   - Payoff: Makes retries attributable.
   - Check: Expired attempt and new worker both produce synthetic result; only permitted current receipt settles..
3. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §3** — Separate event retention and reading proof: Retain compact proof of actual read after eligible event content expires, without reconstructing lost bytes.
   - Payoff: Preserves accurate attribution.
   - Check: Toy retention policy removes source bytes, receipt marks unavailable..
4. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §3** — Backend grouping change: Document migration when two declared backend groups prove to share physical capacity.
   - Payoff: Prevents double budgeting.
   - Check: Mock two idle workers and one shared capacity slot..
5. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §3** — Offer expiry semantics: Distinguish late acceptance from active offers; require renewed opportunity rather than resurrecting stale consent.
   - Payoff: Retains meaningful character choice.
   - Check: Fictional accepted reply after offer deadline..
6. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §3** — Task graph dependency fanout bounds: Define independent edge, node and depth bounds for compiled DAG.
   - Payoff: Limits planner-created work amplification.
   - Check: Synthetic dense DAG within node limit but above edge budget..
7. **docs/03_ARCHITECTURE_AND_CONTRACTS.md §3** — Release collision accounting: Represent an alternate export failure independently of the logical artifact release count.
   - Payoff: Keeps daily quota and partial export status distinct.
   - Check: Markdown succeeds, secondary plain-text render fails..

Coverage note: 7 qualifying public proposals; bounded sample, no code changes or tests executed.
