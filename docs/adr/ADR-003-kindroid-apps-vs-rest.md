# ADR-003 — Kindroid Apps vs REST, and exact persona mapping

**Status:** Open — integration spike required · **Date:** 2026-12-24 · **Roadmap:** LF-003, LF-004, LF-005, LF-087

## Constraints

- Only documented, authorized Kindroid integration surfaces may be used (charter F21). No undocumented endpoints, scraping, UI automation or modified clients.
- The REST credential is fundamentally account-wide even when scoped in-application; it lives in a dedicated broker, never in prompts, workers or logs.
- Account identity is distinct from the selected chat persona. REST `user_name`/`user_gender` are account-wide settings, **not** a safe per-persona routing mechanism. `/update-info` is not a general append-to-memory API and is never used automatically.
- Documented limits bind: account-wide 10 requests/30 seconds; history additionally 600 per 24 hours. Continuous per-character polling is therefore impossible by design — and unwanted anyway (charter F07).

## Alternatives

- **Kindroid Apps (preferred if proven):** a private app offering minimal actions — submit original brief, list/read authorized inbox content, acknowledge reading, inspect own queue, accept/decline an offered task, submit a sharing intent. Open question: whether desktop execution can broker a local authenticated connection (e.g. to a tailnet service) without public exposure. Hosted app calls to a tailnet are **not proven**.
- **Self-hosted REST:** `/send-message` for the single intention reply, `/get-chat-messages` for permissioned history, group-chat endpoints for group turns. REST only sends text, so chunked authorized text delivery is the fallback reading path.
- **Manual import:** the system must still operate with manual text import when a convenience integration is missing.

## Decision

**Unknown.** The spike must establish: transport details, identity/persona mapping, credit metering (Apps uses a separate allowance), permissions, question behavior, token/character ceilings, read/acknowledgment behavior, duplicate side effects and error envelopes — recorded with sanitized captures and dates, using consenting synthetic test identities.

If dispatch cannot be proven to preserve the chat persona, Lífsleið must not send as the wrong persona; work routes via an app action or the human-assisted inbox instead (validation test L016).

## Implications

- Multiple surfaces may coexist: Apps where proven, REST where proven, manual import everywhere.
- Nothing about blog/life-update reading, full memory integration or per-persona chat switching may be labelled “working” without real proof.

## Conditions for revisiting

- Kindroid publishes new documented surfaces or changes limits, terms or credit metering.

## Test

LF-003/LF-004 exit evidence; provider contract matrix in the validation specification; L030 (timeout/429/401 reconciliation, no blind repeat).
