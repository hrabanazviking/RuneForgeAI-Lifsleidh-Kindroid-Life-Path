# First campaign — instructions for Yrsa and the implementation team

Date 2026-12-24. This kickoff is a public engineering brief, not a credential-bearing deployment order. Maintainer authorizes any real service access, machine assignments and changes to scope separately.

## Read first

1. README and LICENSE.
2. Founding charter; treat its design laws as tests.
3. Research and access limitations. Never claim unverified provider behavior.
4. Architecture, identity/culture, threat model, acceptance and master roadmap.

## First mission: prove one character, one brief, one file

The first milestone is not 70 live characters, a general worker framework, a huge UI or thousands of lines. It is a dependable vertical slice that demonstrates the core concept.

Begin in mock-only mode, with synthetic human personas and a synthetic Kindroid:
- Create an explicit persona and character with separate storage and grant.
- Receive one character intent (or decline) containing a short fictional manuscript brief.
- Validate and persist it, FIFO. Ask the Hugr Gate adapter for a typed admission decision; use test double only in mock/test mode, never production. Simulate UNKNOWN and outage.
- Use a mock or explicitly configured real auxiliary provider through adapter. Decompose creative brief into 3 steps, checkpoint, time-gate 60 seconds on physical backend (virtual clock unit test + one real elapsed test). Do not call Kindroid during execution.
- Validate markdown; stage immutable bytes/hash; atomically claim one-character daily release. Name file with character slug, date and ID, no spaces. Write lineage metadata preserving originating identity and actual auxiliary role.
- Notify originator neutral inbox. Distinguish delivered from read. Simulate receiving and explicitly acknowledging contents; share only with granted persona and record receipt. Attempt another identity's edit, deny; authorized derivative is new copy and lineage.
- Abort/restart midway, retain checkpoints and cooldown; duplicate completion denied; second queued item waits until next day.
- When all queues empty, zero model calls. Demonstrate 70 synthetic characters in mock scheduler and collision tests.
- Record what was done and what is mocked, link commits and commands. Do not declare production ready.

## Team organization

Proposed parallel workstreams (not automatic authority to reassign existing machines):
- **Foundations:** charter tests, Go/SQLite driver decision, portable CLI, config/clock/state and migration contracts.
- **Integrations:** verify official Kindroid, Hugr Gate and E2B provider APIs, build fixtures and adapter test doubles, identify missing capability.
- **Security and QA:** identity/permission model, safe storage, adversarial corpus, resource guard, independent test design.
- **Scheduler/execution:** after interface freeze, FIFO/day caps, durable leases, backend rest, bounded workflow.

One coordinator maintains the dependency DAG, integration branch and proof ledger. Use independent reviews. Split work into small slices; do not let two teams mutate the same contract/migration simultaneously; review ADRs before interface changes. No autonomous merge of implementation branches unless authorized through repository governance. Avoid duplicate effort and unnecessary work.

## Initial architecture decision records to write

ADR-001 core language/SQLite driver and cross-builds; ADR-002 verified Hugr Gate transport, policy version and local/remote deployment; ADR-003 Kindroid Apps vs REST and exact persona mapping; ADR-004 transactional release/outbox and local file atomicity; ADR-005 physical backend cooldown/lease; ADR-006 identity ACL, provenance/export and deletion; ADR-007 auxiliary tool sandbox and Git submission; ADR-008 memory/reading proof and social privacy; ADR-009 provider model qualification and cost; ADR-010 deployment/recovery proof.

Each ADR lists constraints, alternatives, decision, implications, conditions for revisiting and test. “Unknown” is allowed. No undocumented provider use while awaiting a decision.

## Suggested artifact layout at implementation start

    README.md
    ROADMAP.md
    LICENSE
    docs/
      ... existing research and specifications ...
      adr/
      proofs/
      user/
    cmd/
    internal/
    api/
    migrations/
    testdata/synthetic/
    packaging/

Implementation language is a recommendation, not a user-mandated requirement. Prove Linux, Windows and ARM64 before committing to OS-specific dependencies; macOS cannot be claimed until independently tested. Choose maintained dependencies with license and security review; avoid unnecessary frameworks. All published deliverables are Markdown until code work is authorized and tested.

## Proof note template

    Slice: LF-###
    Commit:
    Platform / hardware:
    Provider and model versions:
    Configuration (redacted):
    Test command:
    Expected:
    Observed:
    Evidence:
    Result: PASS | FAIL | UNKNOWN | ABSENT
    Limits / follow-up:

Every campaign report must distinguish what was implemented, tested with mocks, tested live, or still missing. No unsupported claims of consciousness, unlimited performance, access to inaccessible memory fields, provider features, exact long-context runtime or platform stability.

## Near-term decisions requiring maintainer approval

- Use own isolated test Kin(s) and authorized credentials; confirm available Kindroid plan and API/Apps route. No live real-person chat mining without scope.
- Actual Hugr Gate and auxiliary endpoints/resource group mappings, no JIF.
- Confirm initial operator-controlled storage root and identity-level access. Do not assign existing hardware without maintainer.
- Default context/step budget tuning using synthetic E2B tasks; no GPU/host saturation.
- Confirm allowed research sources, budget and tool sandbox. Git patch mode initially, direct pushes disabled until verified.
- Define character opportunity cadence and accepted share settings; daily ceiling is one, not expected output.
- Choose public support/security contact separately; do not include personal details.

## What to send back to Volmarr

First proof report, open blockers, capability/compatibility matrix, independent review findings, actual idle RSS/CPU, real elapsed cooldown result, observed output latency, and links to tests/commits. Include precise recommendations before each new campaign. Do not claim “all done” while live Kindroid, remote Hugr Gate, E2B, Windows or ARM64 proofs are outstanding.

Build the smallest reliable longhouse first, then let the community grow.
