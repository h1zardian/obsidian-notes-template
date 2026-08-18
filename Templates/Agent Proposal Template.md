---
type: agent-proposal
status: proposed
created: {{date}}
source-note:
source-hash:
workflow:
agent:
model:
decision:
---

## Summary

<!-- State the selected route and outcome in a few sentences. Do not summarize several atomic notes into one replacement note. -->

## Source eligibility and hash

<!-- State the YAML gate result, exact source path, and SHA-256 used for this proposal. -->

## Atomic note plan

<!-- One row or bullet per atomic note: filename, one reusable purpose, source provenance, and why it is separate. -->

## Proposed note files

<!-- One `### File: <root filename>` block per planned create. Include frontmatter and body; do not add an H1 title. -->

## Evidence and provenance

<!-- Build an evidence ledger for each proposed file: every substantive claim, its canonical URL and precise anchor, its Source-backed or Model inference label, uncertainty, and `sources` values. For fetched public sources also record final URL, UTC retrieval date, and SHA-256 of retrieved content. -->

## Candidate links

<!-- For every link, give the target, a one-sentence relationship reason, and confidence. Omit keyword-only links. -->

## Planned file operations

<!-- Use one bullet for each operation, exactly:
- action: create | edit | move
  path: <vault-relative path>
  details: <exact content, metadata, or destination>
List every atomic-note create individually. For accepted Inbox curation, list the separate unchanged-source move to Archive/. -->

## Questions

<!-- State “None” when no human decision is needed; do not invent a question merely to fill the section. -->

## Completion check

<!-- Confirm: actual workflow ID; one atomic purpose per file; evidence-supported definition/mechanism/limits within each note's scope; provenance and claim labels beside substantive claims; fetched-source records where used; no duplicate H1; each file/action mapped exactly once; create paths do not already exist. -->

<!--
AI use only. This is the required review artifact for every editorial workflow. Keep
the sections above in this order; propose atomic files rather than a monolithic summary,
and place every operation here rather than changing canonical notes. A reviewer can
refine the proposal or promote it only after the source hash is rechecked.

Before writing, self-audit: record the actual invoked workflow; give every created note
its own provenance and explicit source-backed/inference distinction; avoid a duplicate
H1 title; and list every create, edit, and move with the operation schema in AGENTS.md.
On acceptance,
archive a curated Inbox source unchanged; retain a processed clipping in Clippings and
edit its reviewed date separately. Rejected proposals, accepted proposals, and stale
proposals move to AI/Archive/ through Promote; sources are never automatically deleted.
-->
