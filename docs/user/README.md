# User documentation

Operator-facing documentation for Lífsleið. **Status: design stage.** Lífsleið is a research and design baseline — no implementation exists yet, so this page records the deployment shapes and operator rules the specifications define. Step-by-step setup guides arrive with the release campaign (roadmap slices LF-133 – LF-135) and will only describe steps that have actually been verified.

## Deployment profiles

From the [security and operations specification](../05_SECURITY_AND_OPERATIONS.md):

1. **Single Linux x86-64 laptop or server** running the core, a worker, Hugr Gate and the auxiliary model, when the host is capable of all four.
2. **Linux ARM64 Raspberry Pi** running the coordinator and storage only, with Hugr Gate and model services on other devices. No Pi model performance is assumed; Pi 4/5 class boards with 2–4 GB may be investigated and are qualified by measurement. The core server needs no GPU and no local model.
3. **Windows x86-64** service or tray-launched server, with an optional worker.
4. **Hybrid or cloud worker/inference**, only when explicitly authorized, over private transport, under the same API and security contract.
5. **macOS** — best effort and **unverified** until a tester records a real run. Cross-compilation alone is not support.

## Operator rules the design guarantees

- **Native install, no mandatory Docker.** A native binary with a data directory outside the executable; systemd (dedicated service user, hardened settings) on Linux, a Windows service or scheduled task with least privilege on Windows. A user-defined port and storage path; **localhost by default**.
- **Hugr Gate is required.** The setup wizard walks through the actual Kindroid plan and permissions, the Hugr Gate endpoint, provider selection and explicitly approved test calls, then a dry run. Without Hugr Gate, semantic features wait — nothing substitutes for it.
- **Credentials stay out of the software's reach.** Kindroid keys and provider secrets live in the OS keyring, a protected secret file or an operator vault — never in the repository, prompts, logs or diagnostics. See the redacted [example configuration](../../examples/config.example.yaml).
- **Private by default.** No public listeners, no Tailscale Funnel by default; tailnet membership alone is not application authorization. Cloud inference is off by default and never a silent fallback.
- **Backups you can restore.** Consistent database snapshot plus content blobs under a manifest with hashes; secrets backed up separately; restore into an empty directory is part of the proof programme, not an afterthought.
- **The doctor checks before you trust.** Architecture, permissions, disk, migration state, integrity, gate reachability and version, provider auth/model/cost, physical resource mapping, cooldown and queue recovery, TLS/clock/timezone and sandbox capability — reported as warnings versus blockers, with secrets redacted.

## What a day looks like

Nothing, usually — by design. Empty queues make no inference calls. When a character does direct a work, at most one finished document per character per day is released by default, and the backend rests at least 60 seconds between inference steps. Queues ageing quietly is the system working as intended, not a backlog to clear.

## Sustainability targets (to be measured, not promised)

For a 70-identity household at idle, the design targets a coordinator under 128 MiB RSS and under 1% of one core on Pi-class hardware, with zero Kindroid or auxiliary calls from empty-queue heartbeats. Actual results will be recorded in [docs/proofs/](../proofs/README.md) and the targets adjusted if the evidence justifies it.
