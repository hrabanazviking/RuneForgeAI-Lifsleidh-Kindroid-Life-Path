# Proof notes

This directory holds Lífsleið's proof ledger: one note per tested slice, written with the [proof note template](PROOF_NOTE_TEMPLATE.md).

Rules of the ledger (from the [validation specification](../06_VALIDATION_AND_BENCHMARKS.md) and the [roadmap](../../ROADMAP.md)):

- Every release claim requires an executable test and evidence. Mark **PASS** only on recorded evidence.
- Result words are exact: `PASS | FAIL | UNKNOWN | ABSENT`. A stub is not a provider implementation; a mock proves local logic only.
- Unit, integration, real-service, end-to-end, fault-injection, operator-acceptance and independent-review evidence have different scopes — a note states which kind it is.
- All fixtures are synthetic and non-sensitive. Real private chats never enter CI, proof notes or public issue reports.
- Untested providers and platforms are marked explicitly in the readiness matrix. There is no benchmark or “complete” claim without a recorded artifact and test result.

Current state: **no proof notes exist yet.** All implementation slices (LF-001 – LF-154) are OPEN and no implementation is claimed. The first notes land with the first campaign in the [development kickoff](../07_DEVELOPMENT_KICKOFF.md): prove one character, one brief, one file.
