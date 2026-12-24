# ADR-005 — Physical backend cooldown and lease

**Status:** Proposed · **Date:** 2026-12-24 · **Roadmap:** LF-051 – LF-062

## Constraints

- Charter F06: default minimum **60 seconds rest after each auxiliary inference step on a physical backend**, including across characters; maximum **one active auxiliary execution per backend** by default.
- Model aliases that point at the same GPU/host are the same physical backend. Switching models or character identities must never defeat physical grouping; if the mapping is unknown, the operator confirms before multiple lanes are enabled.
- Cooldowns persist across restarts. If a step's finish is uncertain (timeout, vanished worker), the backend is quarantined until reconciled, then cooled down conservatively.

## Decision (proposed)

- A **physical backend registry** groups aliases into `physical_backend_group`s with a concurrency cap (default 1) and a persisted `cooldown_until`.
- Workers claim steps through **leases with incrementing fence tokens** and heartbeats. A checkpoint commits only if its fence still matches; stale results are rejected.
- The reservation is released only after backend inactivity is verified; cooldown is recorded from the **actual finish** — including failure and cancellation.
- Deterministic bookkeeping may continue during cooldown; token-heavy semantic checks against the same resource may not.

## Implications

- Throughput is deliberately human-scale: at 70 characters the queues simply age within their fair policy. There is no catch-up burst, hidden quota, or unauthorized cloud failover to “keep up”.

## Conditions for revisiting

- Measured hardware telemetry (thermal/memory) justifies additional caps — never a reduction of the default rest without maintainer decision and proof.

## Test

L010 (aliases A/B alternating characters: no overlap, gap ≥ 60 s from actual finish, across failures and restarts), L011 (unknown finish → quarantine), plus the kickoff's virtual-clock unit test and one real elapsed-time test.
