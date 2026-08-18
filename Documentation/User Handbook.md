# User Handbook

This is the practical guide for using the vault. It explains the actions to take during capture, review, learning, and maintenance. For the vault’s governing architecture and safety rules, read [[Documentation/Vault Guide]]. For exact YAML fields, read [[Documentation/Frontmatter Reference]].

## Start here

1. Open and bookmark [[Home]]. It is the working dashboard for capture queues, proposals, active learning, investigations, and recent knowledge.
2. Capture an idea, question, observation, or rough study note in `Inbox/` with [[Templates/Capture Template]]. Do not organize it while you are thinking.
3. Save a public article, paper, video, repository, or documentation source in `Clippings/` with [[Templates/Clipping Template]].
4. Use the category links on [[Home]] to browse a broad technical domain. Use the Knowledge Base view for a specific subject, product, standard, or technique.
5. Before an agent reads a note, inspect and sanitize it. New captures remain `ai: deny` until that review is complete.

## Choose the right place

| You have… | Put it in… | Use it for… |
| --- | --- | --- |
| Your unstructured thought or question | `Inbox/` | Fast personal capture |
| A public external source | `Clippings/` | Preserving source material and provenance |
| A date-specific log or reflection | `Daily/` | Chronological context; link out to durable notes |
| A reusable idea, claim, learning thread, reference, insight, or authorized investigation | Vault root | Durable knowledge after review or deliberate authoring |
| An agent’s pending recommendation | `AI/Inbox/` | Human review only |

Do not create technical-subject folders. The vault uses properties and links to express subject matter; folders show workflow state or provenance.

## Daily capture practice

Capture first and classify later.

- Use **Create new unique note** to create a timestamped Inbox capture.
- Write enough context to make the thought useful when you revisit it, but do not add categories, tags, or a polished summary at capture time.
- Put external sources in `Clippings/`, not `Inbox/`. Preserve their canonical URL and any readily available author, publication date, and retrieval date.
- Use a daily note to record context and decisions; link it to the relevant capture or durable note rather than duplicating content.

## Review and curate

Review `Inbox/` and `Clippings/` separately. The purpose of the first pass is safety, not organization.

1. Remove restricted material or leave the note denied. Never put credentials, customer data, confidential employer information, non-public findings, or executable attachments in the vault.
2. When the note is safe for local agent processing, set `ai: allow`.
3. Run `Batch curate intake` with exactly `Inbox/`, then run it again with exactly `Clippings/`.
4. Read each proposal in `AI/Inbox/`. It should name its source, preserve evidence, and list every proposed file operation.
5. Run `Promote proposal` and make an explicit `accept` or `reject` decision. Promotion rechecks the source hash before applying approved operations.

An accepted Inbox source is retained unchanged in `Archive/`. An accepted clipping remains in `Clippings/` as its provenance record. Accepted and rejected proposals move to `AI/Archive/`; no workflow deletes notes automatically.

## Develop knowledge deliberately

### Learn a topic

Capture questions and source material, then let curation propose the appropriate durable notes. On an eligible Learning note, use `Teach topic` for a probe–plan–teach loop and application questions. The goal is an accurate mental model, not a collection of summaries.

### Build a composition

Use a Learning or Synthesis note to organize one research question, paper, or chapter. Link or transclude (`![[Note Name#Section]]`) the atomic notes that supply its claims. Put every independently reusable new claim in its own durable note.

### Record a security investigation

Use [[Templates/Investigation Template]] only for an authorized home lab or user-controlled development-cloud environment. Before testing, run `Review investigation`. Record scope, authorization, isolation, tool versions, expected signals, observations, cleanup, rollback, and cost. Do not use the vault to test production or an environment you do not control.

## Navigate the graph

- Browse [[Computational environments]], [[Communication systems]], [[Software systems]], [[Internet systems]], [[Information systems]], [[Infrastructure services]], [[Identity and trust]], [[Distributed workload platforms]], and [[Security evaluation and resilience]] for broad domains.
- Use `topics` for the specific question, `technologies` for concrete products and platforms, `standards` for specifications and frameworks, and `techniques` for methods. [[Documentation/Frontmatter Reference]] defines each field.
- Add a link on first meaningful mention. Leave an unresolved link only when it represents a useful, real knowledge gap.
- Prefer a small number of meaningful links over a dense set of keyword links.

## Maintain the vault

Periodically inspect a small sample of durable notes with Random Note. Repair stale links, clarify evidence, and promote or archive notes when their status changes. Make a local Git checkpoint at meaningful study milestones; Git history is helpful recovery context, not encryption or a backup strategy.

## Optional tools

The vault works with standard Markdown and Obsidian’s built-in Properties, Bases, Templates, Daily Notes, Search, Backlinks, Bookmarks, Random Note, and File Recovery.

Optional tools extend the experience but are not the system of record:

- Agent Console supports the proposal workflows. Use explicit file pins or resolvable `@` mentions rather than implicit active-note context.
- Obsidian Git provides local history. Keep automatic synchronization disabled unless you separately decide on an appropriate private remote and backup plan.
- The official Obsidian Web Clipper can create `Clippings/` notes. Keep its Interpreter and prompt variables disabled; review a clipping before allowing agent processing.
- Iconic is cosmetic only.

## Where to go next

- [[Documentation/Vault Guide]] — architecture, data boundary, lifecycle, and plugin policy.
- [[Documentation/Frontmatter Reference]] — allowed property names, values, examples, and ownership.
- [[Documentation/Knowledge System Design]] — the system’s philosophy, framework, and implementation choices.
- [[AGENTS]] — mandatory agent policy.
- [[SKILLS]] — workflow input, output, and promotion contract.
