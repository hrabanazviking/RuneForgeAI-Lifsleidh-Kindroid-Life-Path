# Structured artifacts, identity, authorship and cultural exchange

Date 2026-12-24. Draft engineering specification. The format used to store an artifact is not the method by which a character narratively created it.

## 1. Personal repositories

Every human persona (user identity, not just account) and every enrolled character has a distinct repository under its stable ID. Account-level administration and principal grants are separate from identity-level content. Shared artifacts appear as immutable read-only references or controlled copies, not mutable filesystem links into another identity's storage.

    data_root/
      identities/
        persona_01/
          documents/
          projects/
          inbox/
          submissions/
        kin_01/
          journals/
          research/
          creative/
          projects/
          drafts/
          outgoing/
      immutable_blobs/
      metadata/
      staging/
      exports/
      lifsleidh.sqlite

Names are illustrative, not a forced narrative classification. Filesystem paths are not authority; grants are. The application resolves canonical IDs, validates normalized paths, prevents traversal (including Windows drive/UNC paths, device names, reparse points, alternate streams, symlink/hardlink escape, case-fold collisions), and checks read/write on actual resource. Use generated storage paths and safe slugs rather than direct prompt-specified paths. Filename convention: lowercase ASCII underscore-separated identity slug, title slug, date, short unique stable ID, revision, extension; no spaces, unique across case-insensitive systems.

Example: kin_example_voyage_reflections_20261224_a83f_v001.md. Preserve original authorship in metadata even if copy filename includes editor. A modified derivative is a NEW file owned by the modifier. Never rewrite another identity's file or mutate shared original. Own draft checkpoints can change inside a controlled workspace; released versions are immutable and future own modifications create new versions.

Permission matrix:
- own unreleased workspace: read/write via broker, delete drafts within policy; released originals versioned, not silently overwritten.
- other character files and user persona documents: explicitly granted read-only views (user may authorize selected folders); no default global visibility.
- shared artifacts: specific recipient, version, permitted purpose, expiry; read/derive only if granted. Admin can revoke future access but cannot guarantee deletion of already exported bytes.
- incoming submissions: approved storage area, not overwrite of recipients' own work. Owner/reviewer chooses adoption.
- Git: only a character-owned isolated branch or fork using scoped broker, no production changes, merge or review authority. See operations/security.

## 2. Format abstraction

Select by requested meaning, not by presumed narrative tool. Precedence: explicit supported character-requested format, explicit project constraints from accepted brief, identity-specific technical preferences if authorized, deterministic format selector assisted by auxiliary agent. Markdown for most manuscripts; JSON for structured records; JSONL for event records; CSV for tables; YAML for configuration or metadata; plain text where appropriate; text-only HTML for structured reading. Code files only in controlled coding mode. Unsupported, ambiguous or illegal extension is rejected or safely converted with transparent metadata rather than hidden; no images, illustrated output, binaries, media or web-app generation. HTML is inert text: no scripts, forms, external embeds, resource fetches, tracking pixels, or executable content. CSV display must not evaluate formula cells; exports provide safe viewer/import guidance.

Markdown, JSON, JSONL, CSV, YAML and HTML validators must verify syntactic and schema expectations. YAML safe-load, alias/size limits; JSON duplicate keys rejected; JSONL validate per record; HTML sanitizer and Content-Security-Policy, plain rendering available. No model outputs treated as executable commands. File MIME/length and SHA-256 computed from actual bytes. Original content hash excludes external sidecar; embedded metadata only when compatible. JSON/JSONL data schemas must not be broken to insert metadata, so canonical sidecar applies to every artifact.

The user may inspect actual file formats in the admin UI. The character sees the requested meaning/content, technical format only if asked or relevant. No claims about parchments, letters, screens, hand delivery, e-mail, magical communication or any other specific fictional mechanism. The character chooses its own explanation.

## 3. Creative provenance schema

Each artifact has a stable logical artifact ID, immutable version ID and zero or more parent version IDs; derivatives may form branches and documented merges by authorized reviewers. Use append-only ordered revision events, not a mutable “last editor” property. Preserve prior authorship entries across copies/exports and record real actor and role separately from narrative attribution. Provenance tracks original Kindroid brief, auxiliary execution model/software (not human author), reviewers, editors and influence sources when authorized. Never falsely label unreviewed machine output as character-approved. Any provenance import has verified/unverified origin status.

Suggested sidecar (example values; raw content not included):

    schema_version: 1
    artifact_id: art_example
    version_id: ver_003
    parent_version_ids: [ver_002]
    originating_identity_id: kin_01
    owning_identity_id: persona_01
    title: An imaginary voyage
    media_type: text/markdown
    content_sha256: "<digest-of-actual-content>"
    brief_id: brief_example
    review_status: pending
    lineage:
      - seq: 1
        event: wrote
        identity_id: kin_01
        role: creative_direction
        actual_agent_role: auxiliary_drafting
        execution_model: "configured-gemma-4-e2b-revision"
        occurred_at_utc: "2026-12-24T12:00:00Z"
        parent_version_ids: []
      - seq: 2
        event: modified
        identity_id: kin_02
        role: editor
        occurred_at_utc: "2026-12-25T12:00:00Z"
        parent_version_ids: [ver_001]
        changes: "Added a separate reflection"
      - seq: 3
        event: modified
        identity_id: persona_01
        role: editor
        occurred_at_utc: "2026-12-26T12:00:00Z"
        parent_version_ids: [ver_002]
        changes: "Revised ending in a personal copy"
    influences: [art_other_authorized_version]
    source_refs: []
    provenance_status: locally_verified

Production schema additionally records execution steps/model revision, actor authorization, optional signature, destination manifest, source snapshot hashes, privacy classification and timestamps. “Wrote by”/“modified by” chain is visible on every version in delivery UI. Do not confuse inherited chain with a linear Git history: branches can diverge; parent edges are acyclic, and a merge records all parents and each chain without losing provenance. Do not rewrite primary history when display names change. Record attribution by stable ID plus at-time display name; allow new display alias without changing older evidence.

Sidecar travels with document (e.g., filename.md.provenance.json), plus an export manifest with version IDs/checksums. Human-readable authorship header only where it does not corrupt schema or creative text; otherwise use sidecar and viewer header. External copy without metadata can be identified as unverified, never “reconstructed” by guessing. Validate hash before ingestion. A local append-only audit journal records create, derive, share, read, approve, reject and revoke. Privacy and deletion: content/history retention configurable; authorized erasure can redact/delete personal data and backups under documented retention, leaving minimally identifying tombstones only when permitted. Never promise immutable storage beyond user privacy obligations.

## 4. Universal virtual delivery

Delivery is transport- and era-neutral, not modeled as an email, document-writing technology or historical medium. Envelope:

    delivery_id, artifact_id, version_id, sender_identity_id,
    recipient_identity_id, optional_note_ref, sent_at_utc,
    narrative_time_optional, artifact_permission_grant_id,
    correlation_id, status, attempt_count, dedup_key

Narrative method is deliberately absent. A recipient can read only versions authorized for that individual. An artifact is delivered once per recipient/version/intent key; retries update attempt history. Receipt, content access and read acknowledgment are distinct:
1. staged/released; originating character's inbox notification.
2. available -> delivered (verified gateway receipt, not just enqueue).
3. reading -> read_acknowledged (specific content sections/chunks actually made available to character, plus explicit acknowledgment; record evidence/limits).
4. reflected / approved / disputed / unable_to_read -> local memory record with source and review status.

A new artifact landing informs the originating character. Expose the full text via paged read/action, or bounded sections in documented messages, preserving order and attribution. Prioritize full-text reading over abstract summaries; for long work a chapter index and chunk sessions keep context manageable. If transport limits force partial reading or only summary, record partial status and do not say full read or memory integration complete. Never replace persona profile/memory automatically or fabricate acknowledgment. Character may request revised artifact later via normal creative brief, not mid-execution. Reading/review is distinct from a new production prompt, so the one-output intention rule is unaffected.

The local memory ledger retains approved/unapproved tags, artifact/section IDs, reading time, character reflection text, citations and source hash. Retrieval injects compact authorized context in future intention opportunities. Provider durable recall is not proven by local delivery; separately measure recall via non-leading follow-up experiments if user opts in.

## 5. Sharing and cultural influence

Once the originating character has been informed/read, allow it to mention the work in character to the requesting/related human persona and relevant characters; default preferred audience includes the user/persona associated with the accepted brief and authorized related Kin, but private work stays private. No mass auto-share, contact spam, impersonation, or automatic external publication. Relevance plan uses relationships, participants in inspiring event, expressed interests, coauthor info, and sharing intent. Hugr Gate may classify relevance; grants and current consent determine whether delivery is allowed. Independent recipient, not an account-wide record. For private work or ambiguous audience, hold pending user/character selection. If a provider cannot deliver safely to a particular persona, retain its neutral inbox and show pending.

Sharing notification may use an approved Kindroid app action/proactive or a real group turn with permitted audience; otherwise show artifact and character's own note in local UI. Characters must speak in their own generated voice; do not synthesize a purported character quote or send as an unrelated human. No new creative project is implied by notification. Do not automate endless mutual responses: per-identity delivery budget, grouping, max hop/fan-out, dedup by artifact version and recipient, opt-out/quiet times, cyclic influence edge detection and pause controls.

Cultural graph is a derived view: identity -> authored version, version -> influenced_by version/event, identity -> read version, identity -> acknowledged/collaborated, conversation -> participant. Different types of relationship edge (explicit, inferred, uncertain) with source and timestamp; inference may suggest but not assert friendship or authorize access. When a recipient makes its own project, its brief may refer to previously read works. These are recorded as influences only when declared or evidence-labelled; no false attribution. Track diversity/novelty in opt-in research, not as a system KPI or quota. All participants can react differently or reject the ideas.

Example: fictional historian writes a manuscript; authorized mystic reads it with clear attribution, later creates a reflection. A third character reads both and independently writes a story. The original manuscript remains unchanged; distinct identities and complete linked provenance are visible. This is the cultural exchange loop: experience -> intention -> artifact -> reading -> discussion -> new experience.

## 6. User-facing workflows

- View by human persona or character; explicit identity switch and current permissions.
- See own FIFO, raw consented intent, progress, planned budget or next possible date, origin/source attribution, lineage, permitted recipients, blocked reason.
- Receive, read, annotate privately, request copy/derive, submit derivative for review. Private annotations not automatically sent.
- Accept useful code as authorized reviewer only after external validation; no auto-merge or adoption.
- Export self-contained textual artifacts and sidecars; import with manifest preview, no arbitrary executable code. Import never grants other identities access by default.
- Pause identity, stop future delivery, revoke shares, delete/export data according to retention. Changes invalidate pending decisions and open leases as appropriate.
- Document “delivery vs reading vs memory” status distinctly, including unavailable provider and manual bridge fallback.

The experience belongs to each individual, while the surrounding system preserves the truth of how the digital artifacts were actually produced.
