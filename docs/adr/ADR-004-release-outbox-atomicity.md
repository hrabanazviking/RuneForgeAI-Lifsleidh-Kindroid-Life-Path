# ADR-004 — Transactional release/outbox and local file atomicity

**Status:** Proposed · **Date:** 2026-12-24 · **Roadmap:** LF-016, LF-017, LF-047

## Constraints

- Exactly one logical completed artifact may be released per character per local scheduling day by default (charter F03); the release transaction is where that ceiling is enforced, atomically.
- A crash mid-write must never publish an incomplete artifact or lose the original (validation L024).
- Delivery retries must not duplicate: an artifact is delivered once per recipient/version/intent key.

## Decision (proposed)

- **Stage, then publish:** artifact bytes are written to staging, fsynced, hashed (SHA-256 over actual bytes), and only then published by a database transaction that atomically claims the unique `(character_id, local_day)` release allowance, records the artifact, and writes the outbox intent.
- **Durable outbox:** delivery intents are committed with the release and dispatched asynchronously with unique event/dedup keys; retries update attempt history instead of re-sending blindly.
- **Reconciliation on recovery:** orphan staging files and partially dispatched outbox entries are reconciled at startup; uncertain external sends are paused and reconciled against documented history or the operator, never blindly retried.
- Autosaves, internal chunks, metadata, format exports and duplicated sends never count as new documents; versions representing substantive new work do count.

## Implications

- SQLite stays on a local disk with short writer transactions; no transaction is held open during network calls.
- File blobs are written durably before database publication; the database never points at bytes that do not exist.

## Conditions for revisiting

- Fault-injection tests (L024, L035) show a hole: duplicate release, lost brief, or a published partial artifact.

## Test

L009 (two workers claiming the same head/day), L023 (one artifact exported twice in multiple formats = one allowance), L024 (mid-write kill, disk full, orphan blobs), L035 (restart after release retains cap, lineage, state and delivery IDs).
