# ADR-007 — Auxiliary tool sandbox and Git submission

**Status:** Proposed · **Date:** 2026-12-24 · **Roadmap:** LF-072, LF-109 – LF-118

## Constraints

- The auxiliary model is never granted credentials, unrestricted shell, host filesystem or authority. A model's confident claim is never proof of permission; a broker verifies deterministic authorization, gate result, capability, budget, input hashes and lease for every action.
- Text and structured data only (charter F20). Code is text by default; test execution happens only in a disposable, proven-isolated sandbox — if isolation is unavailable, execution is disabled rather than run on the host.
- Characters' Git work is restricted (F18): own isolated branch or fork only; no merge, push to other branches, approval authority or destructive repository operation.

## Decision (proposed)

- **Sandboxed workspace:** read-only input mounts separate from the output root; allowlisted tools, paths, methods and endpoints; bounded files, memory/CPU, process count, time and output; children killed and reaped. HTTP research is brokered: http/https only, private/link-local/loopback/metadata targets blocked unless an explicitly allowlisted service adapter, DNS and redirects revalidated, no cookie forwarding, no arbitrary POST/upload.
- **Git via a trustworthy push broker:** exact ref/path allowlist, minimal credentials held by the broker (never by workers, never an account-wide PAT), force push/delete/protected refs rejected, workflow/hook/config edits refused in automatic mode. Preferred shape: character-specific fork, patch/PR submission, independent authorized review and adoption. Where rights are insufficient, read-only patch export.
- Repository rulesets are verified in each real repository before Git features are enabled; a branch name or a prompt is not a security boundary.

## Implications

- Some useful work will be refused by design; the refusal is recorded and surfaced, not routed around.

## Conditions for revisiting

- A stronger proven isolation primitive on a target platform; upstream ruleset capabilities change.

## Test

L032 (worker prompt asks for a secret/system path → fails independently of the model's answer), L033 (protected push/merge/workflow edit → real broker and upstream deny; permitted patch still works), plus the adversarial corpus in the validation specification.
