# Architecture decision records

Decision records for Lífsleið, as commissioned by the [development kickoff](../07_DEVELOPMENT_KICKOFF.md). Each ADR lists constraints, alternatives, decision, implications, conditions for revisiting, and test. **“Unknown” is allowed** — an ADR that honestly records an open question is worth more than an invented answer. No undocumented provider use while awaiting a decision.

| ADR | Subject | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-core-language-and-sqlite-driver.md) | Core language and SQLite driver, cross-builds | Proposed |
| [ADR-002](ADR-002-hugr-gate-transport.md) | Hugr Gate transport, policy version, local/remote deployment | Open — discovery spike required |
| [ADR-003](ADR-003-kindroid-apps-vs-rest.md) | Kindroid Apps vs REST, exact persona mapping | Open — integration spike required |
| [ADR-004](ADR-004-release-outbox-atomicity.md) | Transactional release/outbox and local file atomicity | Proposed |
| [ADR-005](ADR-005-backend-cooldown-and-lease.md) | Physical backend cooldown and lease | Proposed |
| [ADR-006](ADR-006-identity-acl-provenance-deletion.md) | Identity ACL, provenance, export and deletion | Proposed |
| [ADR-007](ADR-007-tool-sandbox-and-git-submission.md) | Auxiliary tool sandbox and Git submission | Proposed |
| [ADR-008](ADR-008-memory-reading-proof-and-social-privacy.md) | Memory/reading proof and social privacy | Proposed |
| [ADR-009](ADR-009-provider-model-qualification-and-cost.md) | Provider model qualification and cost | Open — measurement required |
| [ADR-010](ADR-010-deployment-and-recovery-proof.md) | Deployment and recovery proof | Open — platform proof required |

Status words: **Proposed** = the specifications recommend this and it awaits implementation proof; **Open** = the decision cannot be made honestly yet because the evidence does not exist. An ADR moves to **Accepted** only with recorded proof (see [docs/proofs/](../proofs/README.md)).
