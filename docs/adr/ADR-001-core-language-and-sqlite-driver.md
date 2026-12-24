# ADR-001 — Core language and SQLite driver, cross-builds

**Status:** Proposed · **Date:** 2026-12-24 · **Roadmap:** LF-009

## Constraints

- Proof targets: Linux x86-64, Linux ARM64 / Raspberry Pi, Windows x86-64. macOS is best effort until physically tested (charter F19).
- The orchestration server must need no GPU and no local model, and must run as a small native binary with no mandatory Docker and no full toolchain at runtime.
- SQLite is the proposed store: single-writer coordinator, local filesystem database, WAL mode, durable transactions, online backups. A WAL database is never mounted across a network filesystem.

## Alternatives considered

- **Go + SQLite** (recommended by the architecture specification): strong cross-compilation story for linux/amd64, linux/arm64 and windows/amd64; small standalone binaries; native HTTP/JSON.
- Other languages/runtimes were not ruled out by the founder. The implementation language is an engineering recommendation, not a user-mandated requirement.

## Decision

Proposed: **Go** for the core, with a **maintained SQLite driver** chosen by the LF-009 spike. The open sub-decision is the driver itself: a CGO-based driver versus a pure-Go driver, weighing build complexity (especially Windows and ARM64 cross-builds) against performance and maintenance health. Dependencies are chosen with license and security review; unnecessary frameworks are avoided.

## Implications

- Cross-compilation is not runtime proof: actual execution tests on Windows and on a physical Pi are required before any platform is claimed.
- Domain code stays independent of persistence and transport, so a driver change does not rewrite the domain.

## Conditions for revisiting

- The LF-009 build spike shows the chosen driver cannot build or run acceptably on a proof target.
- Measured SQLite performance on Pi-class hardware misses the operational targets in the security/operations specification.

## Test

LF-009 exit evidence: Linux x86-64/ARM64 and Windows builds plus runtime smoke tests as available, recorded as proof notes.
