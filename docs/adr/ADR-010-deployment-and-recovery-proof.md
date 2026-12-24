# ADR-010 — Deployment and recovery proof

**Status:** Open — platform proof required · **Date:** 2026-12-24 · **Roadmap:** LF-119 – LF-132

## Constraints

- Native installation is the default road: a Go binary, an embedded or small static UI, a data directory outside the executable, and a redacted example configuration. **No mandatory Docker**; an optional container build may exist but is never the only path.
- Deployment profiles: (1) single Linux x86-64 host running everything it can; (2) Linux ARM64 Pi as coordinator/storage with Hugr Gate and inference on other devices; (3) Windows x86-64 service or tray-launched server; (4) explicitly authorized hybrid/cloud workers under the same contract; (5) macOS — unverified until a real run is recorded.
- Default bind is localhost. Private access via configured reverse proxy or Tailscale Serve with application authentication still mandatory; no public Funnel by default, no default public listeners.
- Backups must be provably restorable: SQLite online backup plus content blobs under a consistent manifest with hashes and schema version, secrets kept separate, restore tested into an empty directory. A live database file is never copied alone, and a WAL database is never shared over a network filesystem.

## Decision

**Open.** Deployment shapes above are the design; none is “supported” until its proof exists. The doctor command reports architecture, permissions, disk, migration state, integrity, gate reachability/version, provider auth/model/cost, physical resource mapping, cooldown/queue recovery, TLS/clock/timezone and sandbox capability — warnings versus blockers, with endpoint secrets redacted.

## Release hygiene (required at the release gates)

Reproducible builds with SHA-256 checksums/signatures, SBOM, dependency and license review, vulnerability scanning, a CI matrix, offline fixtures, a security policy, release notes, and backup/upgrade instructions. Installation/update material is signed or hash-verified; upgrades back up before schema changes and roll back only when compatible.

## Conditions for revisiting

- A platform proof fails (Windows filesystem semantics, Pi performance, service hardening) and the profile needs redesign.

## Test

Platform and recovery matrix in the validation specification: fresh install without Python/Node/Docker/GPU; hard-kill and power-loss recovery with no duplicate release, no lost queue and no cooldown bypass; disk-full behaviour; 7-day mixed 70-identity soak (LF-130).
