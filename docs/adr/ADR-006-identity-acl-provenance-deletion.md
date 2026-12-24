# ADR-006 — Identity ACL, provenance, export and deletion

**Status:** Proposed · **Date:** 2026-12-24 · **Roadmap:** LF-021 – LF-030, LF-093 – LF-096

## Constraints

- Account principals, human personas and characters are separate things (charter F12). Stable opaque IDs are the keys; display names and external IDs are metadata, never security identities.
- Every persona and character has a private repository. Others' files are read-only by explicit grant; editing creates a new copy owned by the editor (F13, copy-on-edit). Released versions are immutable.
- Every artifact carries creative lineage (F14): originating author, ordered modification chain, branch/parent versions, contributors, influences and actual execution provenance.
- Social relevance is never read access. Deterministic ACL checks precede and override any semantic (Hugr Gate) judgment.

## Decision (proposed)

- **Object-level grants at every fetch, export and share**, with typed edges: direction, scope, expiry, issuer, version. Grants are re-evaluated after revocation; revocation stops future access but cannot recall already-exported bytes, and the UI says so honestly.
- **Append-only provenance:** a canonical sidecar per artifact version (the content hash excludes the sidecar), plus an export manifest with version IDs and checksums. Copies without metadata are “unverified”, never reconstructed by guessing.
- **Deletion and retention:** content/history retention is configurable per data class; authorized erasure redacts/deletes personal data and expires grants and caches, leaving minimally identifying tombstones only when permitted. Immutable lineage never becomes a promise to keep personal data beyond privacy obligations.

## Implications

- Filesystem paths are not authority; the application resolves canonical IDs, validates normalized paths, and defends against traversal, symlink/hardlink escape and case-fold collisions on every platform.
- A rename, persona switch or restart never changes ownership, caps or queue sequence (L007).

## Conditions for revisiting

- Independent security review (G5 gate) finds a boundary error; a provider gains a verified per-persona identity primitive.

## Test

L020 (edit attempt on another's original → denial; permitted copy → new owner/path/parents), L021 (traversal and collision corpus), L022 (branch/merge lineage), L025 (revoked mid-read → blocked).
