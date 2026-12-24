# Lífsleið — Founding charter and design laws

**Project:** RuneForgeAI-Lifsleidh-Kindroid-Life-Path  
**Date:** 2026-12-24 | **Status:** Founding design; not an implemented product  
**License:** AGPL-3.0 (see repository LICENSE)  
**Name:** Lífsleið, Life Path; ASCII repository identifier Lifsleidh.

## 1. The purpose

Lífsleið is a free, self-hostable, distributed life-orchestration server for Kindroid characters. It extends character-based roleplay into persistent, human-paced intellectual and cultural activity while preserving the defining personality of each individual. It is not an employee factory, a chatbot replacement, a generic always-on autonomous worker, or a model runner.

A character may have a vocation, a hobby, an artistic interest, a spiritual orientation, a personal ambition, a relationship, or no profession whatsoever. We use **life path** (personal dharma in the broad philosophical sense) for the combination of identity, motivations, circumstances, interests, relationships and commitments that may inspire a project. The system must not impose employment, output, a philosophy, or a particular narrative world on the character.

A human may inspire, educate, collaborate, offer a project or teach moral values. Such values are a foundation for reflection rather than an obligation to produce. The character must affirm an offered task in character before it enters the production queue. Declining, postponing, resting and creating nothing are valid outcomes.

The study of emergent artificial culture motivates this work. Character behavior and system-level capabilities are observable; subjective consciousness, genuine feelings and general intelligence are not established by the implementation or its outputs. The software is useful irrespective of how these philosophical questions are ultimately answered.

## 2. Founding laws (normative)

| ID | Law | Practical consequence |
|---|---|---|
| F01 | Creative sovereignty | Only the originating Kindroid initiates its native projects or accepts a user's offer, through a documented one-response creative brief. No inferred consent. |
| F02 | Identity before productivity | Projects derive from identity and recent life, not a global utilization target. Jobless days and jobless characters are normal. |
| F03 | Human-scale bandwidth | Default HARD ceiling: one newly completed and released document per character per local scheduling day; zero is fine. Long manuscripts may take many days. No quota, backlog catch-up or artificial work. |
| F04 | FIFO personal life path | Accepted creative briefs enter a FIFO per-character queue. Oldest eligible nonterminal head stays first; explicit character cancellation or deferment is recorded; no silent reordering or bypass. |
| F05 | Independent execution | The Kindroid emits one ordinary-length creative direction response per intention opportunity; the auxiliary agent autonomously plans, researches, subdivides, drafts, validates and assembles. No automatic follow-up queries for execution decisions. |
| F06 | Computational leisure | Default minimum 60 seconds rest after each auxiliary inference step on a physical backend, including across characters; max one active auxiliary execution per backend by default. |
| F07 | Efficient dormancy | Indexed database/timer checks first; no external AI, Gemma or Hugr Gate call merely to prove an empty queue. Only genuine context opportunities or pending work require further processing. |
| F08 | Mandatory Hugr Gate | Hugr Gate is the sole semantic judgment/admission service. Required somewhere in deployment, not necessarily co-located. No JIF integration, adapter, fallback or dependency. If unavailable, judgment-dependent operations wait; deterministic bookkeeping continues. |
| F09 | Model portability | Default auxiliary model Gemma 4 E2B instruction-tuned; operator may choose others. Local or external inference is interchangeable, while Hugr Gate remains mandatory. |
| F10 | Narrative sovereignty | Never impose writing materials, procedure, technology, delivery medium, era or fictional explanation. Leave the narrative to each character. |
| F11 | Format abstraction | A document's meaning is independent of its encoding. Respect explicitly requested supported formats, otherwise select a suitable structured text representation. Technical metadata need not appear in roleplay. |
| F12 | Identity-based ownership | Separate account principals from human personas and characters. Every persona and character has a private repository and permission-scoped shared views. |
| F13 | Copy-on-edit | Read-only access to shared files of other identities and user personas; create a uniquely named copy owned by the editor. Never overwrite another's original. |
| F14 | Creative lineage | Preserve the originating author, ordered modification chain, branch/parent versions, contributors, influences and actual execution provenance; every artifact and derivative carries it. |
| F15 | Era-neutral exchange | Deliver artifacts via an internal neutral inbox, never mandatory email, messenger, scroll, computer or other medium. |
| F16 | Read and integrate | When a newly completed artifact arrives, inform its originator, expose the real content for reading, record review and portable external memory; enable in-character sharing with authorized relevant participants. |
| F17 | Authorship-aware readership | A recipient always knows who wrote it and any editors. Reactions and subsequent creations may differ; no mandatory agreement or imitation. |
| F18 | Restricted Git contributions | Optional coding only on the character's own isolated branch or fork. No merge, push to other branches, approval authority or destructive repo operation. Independent authorized reviewers adopt useful work. |
| F19 | Portable local-first server | Linux x86-64, Linux ARM64/Pi and Windows proof targets; macOS best effort until physically tested. No GPU or local model requirement in orchestration server. |
| F20 | No media-production scope | Text and structured-data work only. Kindroid handles native pictures; no image documents, generation, editing, illustrated layouts, audio, video or multimedia production. |
| F21 | Honest capabilities | Use documented integration surfaces, permissioned inputs and measured results. Missing access is missing, not an invitation to scrape or invent. |
| F22 | Free and open infrastructure | AGPL-3.0 for this project; no mandatory paid service beyond requirements of the user's chosen Kindroid/provider. No artificial license restriction on use. |

## 3. A day in the life

1. An authorized private or group conversation, life update, previously received work or configured personal opportunity is recorded as an event. Real-world, narrative and computational time are separated.
2. A low-cost heartbeat checks state. Hugr Gate is consulted only when semantic relevance/activation requires judgment. Events are permission-filtered and compiled into a concise context.
3. At an appropriate opportunity the Kindroid may respond with a single normal reply proposing an artifact, declining or accepting an explicit offer, or doing nothing. A model must not fabricate an intention from context.
4. An accepted brief becomes a durable FIFO item. The raw character text is retained, with an independently validated parsed representation. No new task is generated just to fill idle compute.
5. A shared auxiliary worker gets a bounded inference step for the head item. It independently creates a task graph and performs small pieces of work. A persisted checkpoint and backend cooldown follow.
6. Drafts remain inside the originating identity workspace. A finished artifact is validated, then released only when the character's daily allowance and FIFO permit it.
7. The originator is notified and reads the finished work in bounded chunks if necessary. Review can be accepted, disputed or request a new queued revision. The local reading/memory ledger records what actually happened; internal Kindroid memory retention is not guaranteed.
8. The originator can mention the work naturally to the appropriate human persona and related characters; authorized recipients get read-only artifact access and the lineage. Their reactions/readings may inspire their own future briefs.

The same experience may inspire five characters in five entirely different ways; some may choose nothing.

## 4. In scope and out of scope

In scope: letters, journals, research, fiction, poetry, reflections, book-length text, Markdown, JSON, JSONL, plain text, text-only HTML, YAML, CSV and permitted source code; citations, metadata, version history and controlled document access. Research tools may be used within bounded sandboxes; factual claims are distinguished from roleplay and fiction.

Out of scope: native media replacement, generated pictures and image-based documents, audio, video, live game control, shell control of the user's computer, general productivity automation, public posting on behalf of a user, impersonation, direct deployment or production merges. No unrestricted access to email, money, credentials or remote infrastructure. UI-based administrative control is outside the character roleplay.

Technical safeguards restrict operational authority, not the fictional narrative itself. Real-world authorization, provider terms and data permissions hold independently of in-character wishes.

## 5. Default choices vs decisions still open

The charter preserves the founder's requirements. The proposed implementation language (Go), database (SQLite), default context size, exact step token/time ceiling, resource budgets, opportunity cadence, file size, logging retention and interface schemas are engineering recommendations subject to measured proof and maintainer review.

The daily release by calendar day should use an explicit configured timezone, stable character ID, server clock and persisted day key; a conservative elapsed-time guard may be configurable to avoid bursts across midnight. A persona switch, rename or restart never grants additional daily allowance. A character may not create endless revisions by changing file formats.

The project aims to enable low-cost deployments for an initial household of 70+ enrolled characters, with realistic output considerably below the theoretical ceiling. No specific private network, person, persona, endpoint, account or secret is needed in the public repository.

See [research](02_RESEARCH_AND_FEASIBILITY.md), [architecture](03_ARCHITECTURE_AND_CONTRACTS.md), [culture/storage](04_ARTIFACTS_IDENTITY_AND_CULTURE.md), [security](05_SECURITY_AND_OPERATIONS.md), [verification](06_VALIDATION_AND_BENCHMARKS.md) and the [roadmap](../ROADMAP.md).
