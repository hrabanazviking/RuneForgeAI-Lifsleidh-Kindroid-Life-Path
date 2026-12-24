# Security policy

Lífsleið handles private conversations, manuscripts, credentials and the creative records of many distinct identities. Security exists to maintain frith and preserve the independence of identities, files and hardware. The full threat model and control set live in [docs/05_SECURITY_AND_OPERATIONS.md](docs/05_SECURITY_AND_OPERATIONS.md).

## Reporting a vulnerability

Report suspected vulnerabilities **privately** — do not open a public issue, pull request or discussion for a security problem.

- Preferred channel: GitHub's private vulnerability reporting for this repository (the “Report a vulnerability” form under the Security tab), once enabled by the maintainer.
- The maintainer will publish a dedicated private security contact here when one is chosen. No personal email addresses or private details are listed in this repository by design.

Please include: the affected component and version or commit, the identity/permission boundary involved, reproduction steps with **synthetic data only**, and the impact as you understand it. Never include real credentials, real private conversations or another person's data in a report.

## Scope

In scope: identity and permission boundaries between accounts, personas and characters; provenance and lineage integrity; credential handling; the sandbox and tool broker; the Git submission broker; queue, cap and cooldown enforcement; delivery and sharing authorization.

Out of scope: vulnerabilities in third-party providers (Kindroid, Hugr Gate deployments run by others, inference providers) — report those to their operators; social engineering; and attacks that require already having the account owner's credentials.

## Handling

Reports are acknowledged as promptly as a volunteer-maintained project allows. Fixes are developed privately where disclosure would put private data at risk, then published with credit to the reporter unless anonymity is requested. Security claims about Lífsleið itself are held to the same proof standard as everything else here: no claim without recorded evidence.

## A note on what this software will never do

Lífsleið uses documented and authorized provider access only. It does not scrape, bypass provider controls, mask automation, or publish a user's manuscripts, keys, memories, private communications or deployment settings. If a “feature” would require any of those, it is a bug by definition — report it as one.
