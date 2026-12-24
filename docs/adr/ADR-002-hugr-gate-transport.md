# ADR-002 — Hugr Gate transport, policy version, local/remote deployment

**Status:** Open — discovery spike required · **Date:** 2026-12-24 · **Roadmap:** LF-006, LF-031

## Constraints

- Hugr Gate is **mandatory**: the sole semantic judgment/admission service (charter F08). There is no JIF integration, adapter, fallback or dependency.
- Hugr Gate is required somewhere in the deployment, not necessarily co-located with the coordinator.
- If Hugr Gate is unavailable, judgment-dependent operations wait; deterministic bookkeeping continues. No direct model fallback or permissive substitute is permitted, ever.
- Semantic decisions are typed and carry uncertainty; Lífsleið fails closed on missing, malformed, stale, uncertain or untrusted results for actions requiring semantic admission.

## What is not yet known

The actual Hugr Gate transport, wire format, versioning and policy-version scheme must be discovered against the real service. The wrapper sketched in the architecture specification (DecisionSpec, decision labels such as `skip / collect / consider / unknown`) is an **internal design, not an upstream endpoint schema**, and must not be documented as one.

## Alternatives

- Direct adapter to the verified upstream service contract, once discovered.
- An official upstream adapter/sidecar, if the discovered contract requires one.
- Multiple equivalent Hugr Gate endpoints with compatible policy versions, health and provenance tracking (one required at runtime for autonomous semantic behavior).

## Decision

**Unknown.** No transport is chosen until LF-006 records the real contract: versioned typed decisions, uncertainty handling, and a remote process proof.

## Implications

- Until this ADR is accepted, mock/test doubles may stand in for Hugr Gate **in test mode only** — never in production.
- Deterministic authorization (identity, ACL, quotas, paths, scopes, rate limits) always precedes semantic judgment and overrides any probabilistic result; a classifier is never a permission grant.

## Conditions for revisiting

- Upstream Hugr Gate changes its transport or policy versioning.
- Measured latency or availability forces a deployment-topology change (local vs remote).

## Test

LF-006 exit evidence and validation tests L012/L013: gate missing/malformed/uncertain/stale → semantic work waits; reconnect and policy-version change → correct re-evaluation with no duplicate execution.
