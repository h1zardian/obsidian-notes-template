# Frontmatter Reference

This is the authoritative field-level reference for YAML properties used in the vault. It defines allowed values, formats, ownership, and field-specific effects. For architecture and data policy, see [[Documentation/Vault Guide]]; for practical use, see [[Documentation/User Handbook]].

## Field ownership

| Owner | Fields | Rule |
| --- | --- | --- |
| Human | All human-note fields, especially `ai` and `sensitivity` | Only a human may change a note from `ai: deny` to `ai: allow` after review and sanitization. |
| Agent | Proposal provenance and decision fields | Do not change a proposal’s hash, workflow, or planned operations to make it promotable. |
| Configuration | Prompt metadata | Keep these fields in prompt files, not durable notes. |

## Core fields

| Property | Allowed values / format | Meaning |
| --- | --- | --- |
| `type` | See [[#Note types]] | The note’s purpose; workflows accept only applicable types. |
| `status` | Canonical: `inbox`, `draft`, `active`, `evergreen`, `archived`; proposal: `proposed`, `accepted`, `rejected` | Lifecycle state. Do not mix canonical and proposal values. |
| `created` | `YYYY-MM-DD` | Creation date; do not overwrite it during normal revision. |
| `sensitivity` | `public`, `personal`, `work` | Descriptive handling context, not access control. |
| `ai` | `allow`, `deny` | Agent eligibility gate. Missing means `deny`. |
| `confidence` | `low`, `medium`, `high` | Confidence in a durable note’s claims. |
| `aliases` | YAML list | Meaningful alternate titles for links and search. |
| `tags` | YAML list | General Obsidian tags; do not use as a parallel taxonomy. |

### Canonical statuses

| Status | Use it for |
| --- | --- |
| `inbox` | An unprocessed personal capture in `Inbox/` |
| `draft` | A canonical note that needs development or review |
| `active` | Knowledge currently being learned, applied, maintained, or investigated |
| `evergreen` | Settled, broadly reusable canonical knowledge |
| `archived` | A retained canonical note that is no longer current |

`inbox` is not for clippings, durable notes, or proposals. `archived` does not mean delete and is distinct from the unchanged raw Inbox source moved to `Archive/` after accepted curation.

## Note types

| `type` | Use it for | Usual location / status |
| --- | --- | --- |
| `capture` | Raw ideas, study dumps, rough notes, and observations | `Inbox/`, `status: inbox` |
| `clipping` | External article, video, repository, paper, or documentation source | `Clippings/`, normally `status: draft` |
| `concept` | One independently reusable technical idea or claim | Root, `draft`, `active`, or `evergreen` |
| `learning` | A learning thread or composition around one research question | Root, `draft`, `active`, or `evergreen` |
| `work-insight` | A generalized, sanitized lesson from work | Root, `draft`, `active`, or `evergreen` |
| `idea` | A reusable idea worth developing | Root, `draft`, `active`, or `evergreen` |
| `investigation` | An authorized security-lab investigation | Root, normally `active` while underway |
| `reference` | A formal bibliographic or source-oriented record | Root, `draft`, `active`, or `evergreen` |
| `agent-proposal` | A staged agent review artifact | `AI/Inbox/` while proposed; `AI/Archive/` after decision |

## Classification and provenance fields

Use YAML lists for facets. Reuse existing conceptual terms and meaningful Obsidian links; do not create subject folders to replace them.

| Property | Format | Use |
| --- | --- | --- |
| `categories` | YAML list of durable domain links | Broad conceptual area, such as `[[Identity and trust]]`; never a role, certification, vendor, project, or product |
| `topics` | YAML list of precise-subject links | Specific subject, such as `[[OAuth 2.0]]` |
| `technologies` | YAML list | Product, language, platform, service, library, or framework |
| `standards` | YAML list | Protocol, RFC, benchmark, control framework, or specification |
| `techniques` | YAML list | Method, such as `[[Threat modeling]]` |
| `source` | One canonical URL or provenance link | Primary source for a clipping, reference, or learning source |
| `sources` | YAML list of URLs, source notes, or anchors | Durable atomic-note provenance; include precise anchors when available |
| `author` | YAML list | Source creator(s) |
| `published` | `YYYY-MM-DD`, when known | Publication date |
| `retrieved` | `YYYY-MM-DD` | Capture or retrieval date |
| `reviewed` | `YYYY-MM-DD` or blank | Blank while a Clipping or Learning note needs review; accepted clipping promotion sets it through an approved edit |
| `citation-key` | Text | Citation-manager identifier |
| `doi` | DOI text | Digital Object Identifier |
| `isbn` | ISBN text | International Standard Book Number |

## Investigation fields

| Property | Format | Use |
| --- | --- | --- |
| `start` | `YYYY-MM-DD` | Authorized investigation start date |
| `end` | `YYYY-MM-DD` or blank | End date; blank while active |

The body must hold the investigation’s scope, authorization, isolation, evidence, cleanup, rollback, and cost; dates alone do not make an investigation adequately documented.

## Proposal fields

| Property | Format | Meaning |
| --- | --- | --- |
| `source-note` | One vault-relative Markdown path | Exact source processed by the proposal |
| `source-hash` | 64-character SHA-256 digest | Exact source bytes; promotion recomputes it |
| `workflow` | `triage`, `distill`, `batch-curate`, `connections`, `teach`, `review-investigation`, or `promote` | Workflow that created the proposal |
| `agent` | Text identifier | Proposing agent |
| `model` | Provider-reported model or `unknown` | Model provenance |
| `decision` | Blank while proposed; decision text after review | Acceptance, rejection, or stale-hash outcome |

Proposal `status` is `proposed` while awaiting review, `accepted` after approved promotion, and `rejected` when no canonical changes are applied. A source-hash mismatch is recorded as `decision: stale source hash`.

## Prompt configuration fields

| Property | Format | Meaning |
| --- | --- | --- |
| `label` | Short text | Human-visible prompt name |
| `open in new tab` | `true` or `false` | Whether the prompt opens in a new tab |
| `order` | Number | Unique display order |

## Examples

```yaml
# Settled canonical concept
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
# Source ready for batch distillation
type: clipping
status: draft
created: 2026-08-18
source: https://example.org/article
retrieved: 2026-08-18
reviewed:
sensitivity: public
ai: allow
```

Never place restricted material in frontmatter. If a note is not safe for agent processing, keep `ai: deny`.
