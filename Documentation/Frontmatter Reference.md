# Frontmatter Reference

Use this reference to understand the YAML properties in this vault. Properties describe
workflow and provenance; they are not a substitute for the safety boundary in
[[Vault Guide]] or `AGENTS.md`.

## Quick changes

| Goal                                                                                        | Change                                                                                                                     | What happens next                                                                                                                                        |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Make a settled Concept, Idea, Learning, Reference, Work Insight, or Investigation permanent | `status: evergreen`                                                                                                        | The note remains canonical at the vault root and is treated as stable, reusable knowledge.                                                               |
| Mark a durable note as currently being developed or applied                                 | `status: active`                                                                                                           | The note remains canonical and is eligible for the applicable AI skills when `ai: allow`.                                                                |
| Keep a durable note as an unfinished working draft                                          | `status: draft`                                                                                                            | It remains canonical but is not yet settled.                                                                                                             |
| Ask the local AI to work with a changed safe note                                           | After human sanitization, set or keep `ai: allow`, then run the matching path-based skill                                  | There is no separate “AI review” status. The skill writes a proposal in `AI/Inbox/`; it does not edit the note directly.                                 |
| Stop the AI from reading a note                                                             | `ai: deny`                                                                                                                 | The note is ineligible for every content-processing workflow. Missing `ai` also means deny.                                                              |
| Send a raw personal capture to weekly curation                                              | Keep it in `Inbox/` with `type: capture`, `status: inbox`, and set `ai: allow` only after safety review                    | Run `Batch curate intake` with exactly `Inbox/`.                                                                                                         |
| Send an external source to weekly distillation                                              | Keep it in `Clippings/` with `type: clipping`, a canonical `source`, blank `reviewed`, and `ai: allow` after safety review | Run `Batch curate intake` with exactly `Clippings/`.                                                                                                     |
| Retire a canonical note without deleting it                                                 | `status: archived`                                                                                                         | The note is retained and recoverable but no longer current knowledge. This is distinct from moving an accepted raw Inbox source to `Archive/` unchanged. |

`evergreen` is this vault’s permanent state: use it for knowledge you consider settled
and broadly reusable. `active` means useful but still under active development,
application, or investigation.

## Core workflow fields

| Property      | Values / format                                                                                               | Meaning and workflow effect                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `type`        | See [[#Note types]]                                                                                           | States the note’s role. A workflow accepts only the types it is designed for.                                                    |
| `status`      | Canonical: `inbox`, `draft`, `active`, `evergreen`, `archived`; proposals: `proposed`, `accepted`, `rejected` | States the note’s lifecycle. Do not use proposal statuses on human notes or canonical statuses on proposals.                     |
| `created`     | `YYYY-MM-DD`                                                                                                  | Date the note or proposal was created. Do not overwrite it when revising content.                                                |
| `sensitivity` | `public`, `personal`, `work`                                                                                  | Describes handling context; it is not an access-control mechanism. Never use it to justify storing restricted material.          |
| `ai`          | `allow`, `deny`                                                                                               | The AI eligibility gate. Only a human may change `deny` to `allow`, after inspecting and sanitizing the note. Missing is `deny`. |
| `confidence`  | `low`, `medium`, `high`                                                                                       | Confidence in a durable note’s claims. Use `low` when evidence is incomplete or disputed; update it as evidence improves.        |
| `aliases`     | YAML list of alternate titles                                                                                 | Alternate names Obsidian uses for links and search. Use only meaningful alternate titles.                                        |
| `tags`        | YAML list                                                                                                     | General Obsidian tags. This vault primarily uses typed facets below; do not use tags as a parallel taxonomy.                     |

### Canonical status meanings

| Status | Use for | Do not use for |
| --- | --- | --- |
| `inbox` | An unprocessed human capture in `Inbox/` | Clippings, durable notes, or proposals. |
| `draft` | A canonical note that exists but needs development or review | Raw captures. |
| `active` | Knowledge currently learned, applied, maintained, or investigated | A note that is only permanent because it is finished. |
| `evergreen` | Settled, reusable, permanent canonical knowledge | A source record or a note merely because it is old. |
| `archived` | A retained canonical note no longer current | Automatic processing of raw material; raw Inbox sources keep their original bytes when moved to `Archive/`. |

## Note types

| `type` value | Use it for | Usual location / status |
| --- | --- | --- |
| `capture` | Your raw ideas, study dumps, rough notes, and observations | `Inbox/`, `status: inbox`. |
| `clipping` | An external article, video, repository, paper, or documentation source | `Clippings/`, normally `status: draft`. |
| `concept` | One independently reusable technical idea or claim | Vault root, normally `draft`, `active`, or `evergreen`. |
| `learning` | A learning thread or a composition around one research question | Vault root, normally `draft`, `active`, or `evergreen`; a composition organizes atomic notes rather than becoming a monolithic claim store. |
| `work-insight` | A generalized, sanitized lesson from work | Vault root, normally `draft`, `active`, or `evergreen`; never include employer-restricted detail. |
| `idea` | A distinct reusable idea worth developing | Vault root, normally `draft`, `active`, or `evergreen`. |
| `investigation` | An authorized home-lab or user-controlled development-cloud security investigation | Vault root, normally `active` while underway; record scope, evidence, cleanup, and rollback. |
| `reference` | A formal bibliographic or source-oriented record | Vault root, normally `draft`, `active`, or `evergreen`. |
| `agent-proposal` | A staged AI review artifact | `AI/Inbox/` while `proposed`; `AI/Archive/` after `accepted` or `rejected`. Humans do not create canonical knowledge by changing this type. |

## Classification and provenance fields

Use lists for these fields. Prefer existing conceptual terms and meaningful Obsidian links.
Do not create subject folders to replace them.

| Property | Values / format | Meaning |
| --- | --- | --- |
| `categories` | YAML list of durable conceptual domains | Broad technical area, such as `[[Identity and trust]]`. Never a role, certification, vendor, project, or product. |
| `topics` | YAML list of precise subjects | Specific subject, such as `[[Azure RBAC]]` or `[[OAuth 2.0]]`. |
| `technologies` | YAML list of products, languages, platforms, services, libraries, or frameworks | Concrete technology, such as `[[Obsidian]]`, `[[Azure]]`, or `[[Terraform]]`. |
| `standards` | YAML list of protocols, RFCs, benchmarks, control frameworks, or specifications | Formal standard or framework, such as `[[NIST CSF]]` or `[[RFC 8446]]`. |
| `techniques` | YAML list of methods | Method used or discussed, such as `[[Threat modeling]]`. |
| `source` | One canonical URL or provenance link | The primary source for a Clipping, Reference, or Learning source. Preserve it exactly. |
| `sources` | YAML list of source URLs, source-note links, or anchored provenance | Provenance for a durable atomic note. Include the source and useful page, section, paragraph, or timestamp anchor when available. A public page fetched from an eligible note must also be recorded in the proposal evidence ledger with its retrieval date and content hash. |
| `author` | YAML list of names or note links | Creator(s) of a clipping or formal reference. |
| `published` | `YYYY-MM-DD`, when known | Publication date of an external source. |
| `retrieved` | `YYYY-MM-DD` | Date you captured or retrieved an external source. |
| `reviewed` | `YYYY-MM-DD` or blank | Leave blank while a Clipping or Learning note needs review. Set it to the review date when complete; an accepted clipping promotion requires this as a separately approved edit. |
| `citation-key` | Text identifier | Citation-manager key for a formal reference or synthesis. |
| `doi` | DOI text | Digital Object Identifier for a publication. |
| `isbn` | ISBN text | International Standard Book Number for a book. |

## Investigation dates

| Property | Format | Meaning |
| --- | --- | --- |
| `start` | `YYYY-MM-DD` | Date an authorized investigation begins. |
| `end` | `YYYY-MM-DD` or blank | Date it ended. Leave blank while the investigation is active. |

## Agent proposal fields — agent owned

Do not manually change a proposal’s source hash, workflow, or planned operations to make
it pass review. Refine proposal prose when useful, then use `Promote proposal` with an
explicit accept or reject decision.

| Property | Values / format | Meaning and workflow effect |
| --- | --- | --- |
| `source-note` | One vault-relative Markdown path | The exact source processed by the proposal. It must remain inside the vault. |
| `source-hash` | 64-character SHA-256 hex digest | Exact source bytes used during drafting. Promotion recomputes it; a mismatch rejects the proposal as stale. |
| `workflow` | Workflow ID, such as `triage-capture`, `distill-source`, `batch-curate`, `find-connections`, `teach-topic`, or `review-investigation` | Records the actual workflow that produced the proposal. |
| `agent` | Agent identifier | Identifies the proposing local agent. |
| `model` | Provider-reported model name or `unknown` | Records the model used to draft the proposal. |
| `decision` | Blank while proposed; decision text after review | Records acceptance, rejection, or `stale source hash` for the audit trail. |

Proposal `status` has only three values:

- `proposed`: awaiting human review in `AI/Inbox/`.
- `accepted`: promotion applied only the explicitly approved operations, then archives the proposal in `AI/Archive/`.
- `rejected`: promotion made no canonical/source change, records why, then archives the proposal in `AI/Archive/`.

## Template and prompt configuration fields — configuration owned

These fields appear in template and prompt files, not normal knowledge notes.

| Property | Values / format | Meaning |
| --- | --- | --- |
| `label` | Short text | Human-visible name for an Agent Console prompt. |
| `open in new tab` | `true` or `false` | Whether Agent Console opens that prompt in a new tab. |
| `order` | Number | Display order for Agent Console prompts. Keep values unique. |

## Safe examples

```yaml
# A settled canonical concept
type: concept
status: evergreen
created: 2026-08-18
categories: ["[[Identity and trust]]"]
topics: ["[[OAuth 2.0]]"]
standards: ["[[RFC 6749]]"]
sources: ["https://datatracker.ietf.org/doc/html/rfc6749#section-1"]
confidence: high
sensitivity: public
ai: allow
```

```yaml
# A source ready for batch distillation
type: clipping
status: draft
created: 2026-08-18
source: https://example.org/article
retrieved: 2026-08-18
reviewed:
sensitivity: public
ai: allow
```

Never place credentials, customer data, exact account identifiers, private findings,
or employer-confidential material in any field or note body. When in doubt, leave
`ai: deny` and keep the material outside this vault.
