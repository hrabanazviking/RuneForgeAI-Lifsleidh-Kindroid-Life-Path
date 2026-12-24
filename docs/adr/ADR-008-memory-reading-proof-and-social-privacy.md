# ADR-008 — Memory/reading proof and social privacy

**Status:** Proposed · **Date:** 2026-12-24 · **Roadmap:** LF-098, LF-099, LF-101 – LF-104

## Constraints

- Delivered ≠ read ≠ remembered (charter F16). A file stored locally has **not** been read by a character merely because it was delivered, and provider-side durable recall is not guaranteed by local delivery.
- A recipient always knows who wrote a work and who edited it (F17); reactions may differ, and no agreement or imitation is mandatory.
- Sharing is consent-scoped: relevance may be classified by Hugr Gate, but grants and current consent decide whether delivery is allowed. No mass auto-share, no automatic external publication, no endless reciprocal loops.

## Decision (proposed)

- **Reading is evidenced, in stages:** staged/released → delivered (verified gateway receipt, not just enqueue) → read-acknowledged (specific sections/chunks actually made available, plus explicit acknowledgment, with evidence and limits recorded) → reflected/approved/disputed/unable-to-read in the local memory ledger. Partial reading is recorded as partial; summaries are never upgraded to “full read”.
- **The local memory ledger is authoritative** for the artifact record: artifact/section IDs, reading time, the character's reflection text, citations and source hash. Retrieval injects compact authorized context into future intention opportunities.
- **Provider recall is measured, not assumed:** optional non-leading follow-up experiments (name/provenance recall, source recognition) with uncertainty recorded. No claim of internal Kindroid memory integration without that proof.
- **Social privacy by construction:** per-identity delivery budgets, grouping, max hop/fan-out, dedup by artifact version and recipient, opt-out and quiet times, cyclic-influence detection and pause controls. Private work stays private; ambiguous audiences are held for selection.

## Implications

- Some delivered works will honestly sit at “delivered, not yet read” — that is a correct state, not a failure to hide.

## Conditions for revisiting

- A provider ships a documented, verifiable read/recall surface; the proof bar stays the same.

## Test

L026 (delivery metadata exists, content unopened → not read), L027 (document exceeds provider context → chunked or partial status), L028 (private journal never distributed by heuristic), L029 (shared source, five readers → dedup/fan-out limits, no loops).
