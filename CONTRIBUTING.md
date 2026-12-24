# Contributing to Lífsleið

Lífsleið is free and open-source software under AGPL-3.0. Contributions are welcome under the rules below, which come from the [founding charter](docs/01_FOUNDING_CHARTER.md), the [master roadmap](ROADMAP.md) and the [development kickoff](docs/07_DEVELOPMENT_KICKOFF.md).

## Start here

1. Read the README and the LICENSE.
2. Read the founding charter; its design laws (F01–F22) are tests, not decoration.
3. Read the research dossier and respect its access limitations — never claim unverified provider behaviour.
4. Then the architecture, identity/culture, security and validation specifications, and the roadmap.

All published deliverables are Markdown until code work is authorized and tested.

## How work is organized

- Work happens in **slices** from the roadmap (LF-001 – LF-154), in dependency order. Every slice has an owner, dependencies, a narrowly scoped change, tests, documentation, a security review where relevant, and a **proof note** in [docs/proofs/](docs/proofs/README.md).
- Never merge because a generated implementation looks plausible. Mark PASS only on recorded evidence. A stub is not a provider implementation.
- One team owns a declared interface at a time; others consume versioned contracts and mocks. Do not let two changes mutate the same contract or migration simultaneously. Review [ADRs](docs/adr/README.md) before interface changes.
- Parallel workstreams (foundations; integrations; security and QA; scheduler/execution) are coordinated by a single integration steward who maintains the dependency order, the integration branch and the proof ledger.
- The first mission is the mock-only vertical slice: **one character, one brief, one file**, with synthetic personas and a synthetic Kindroid. Test doubles for Hugr Gate and providers exist in mock/test mode only — never in production.

## Hard rules

- **No secrets in Git.** No credentials, real endpoints, account IDs, private conversations or personal data in code, fixtures, proof notes or issues. All fixtures are synthetic.
- **Documented surfaces only.** No undocumented provider endpoints, scraping, UI automation or modified clients to bridge gaps. Missing access is missing; say so.
- **No scope creep past the charter.** Text and structured data only; no media production, no public posting on behalf of a user, no direct production merges by characters or automation, no unrestricted shell.
- **Native first.** No mandatory Docker; no hardcoded service addresses in code — addresses belong in configuration.
- **Honest status.** Distinguish implemented / tested with mocks / tested live / still missing in every report. Unknown is an acceptable answer; invention is not.

## Licensing of contributions

By contributing you agree your contributions are licensed under AGPL-3.0, the project's license. Keep third-party notices and source provenance clean; dependencies require license and security review.
