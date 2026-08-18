# Knowledge System Design

This document explains the philosophy, framework, and implementation choices behind the vault. It answers *why the system is shaped this way* and *how its parts support that purpose*. For current operating rules, use [[Documentation/Vault Guide]]; for day-to-day procedures, use [[Documentation/User Handbook]]; for YAML definitions, use [[Documentation/Frontmatter Reference]].

## Purpose

The vault is a local-first technical second brain for developing durable understanding across computing foundations, software systems, infrastructure, cloud, security, and academic research. Its purpose is not to collect information. It is to help a learner turn raw observations and public sources into evidence-aware, reusable knowledge that can be connected, tested, revised, and composed over time.

The design assumes that technical ideas cross boundaries. A concept such as identity, concurrency, cryptographic trust, or observability can apply to many products and disciplines. The system therefore treats links, properties, and provenance as primary organizing tools rather than a hierarchy of technical-subject folders.

## Design philosophy

### Local files are the durable layer

Markdown, YAML, and links are readable without a particular application, account, plugin, or service. Obsidian adds an effective interface—properties, Bases, graph navigation, templates, and search—but the knowledge remains ordinary files. This protects portability and lets the vault evolve without migrating a proprietary database.

### Capture must be easier than avoidance

Good ideas are often lost when recording them requires a classification decision. `Inbox/` therefore accepts unstructured personal captures, while `Clippings/` accepts external source material. Classification, synthesis, and linking are deferred to deliberate review. The result is a low-friction intake system that does not confuse quick capture with finished knowledge.

### Understanding is active and atomic

Saved pages and monolithic summaries do not demonstrate understanding. A durable note has one independently reusable purpose or claim, retains its evidence, and can be linked into multiple contexts. A source with several reusable ideas should become several connected atomic notes. Larger learning notes, research papers, and syntheses are compositions: they arrange those notes around a question rather than duplicating their claims.

### Context is multidimensional

Folders can express only one placement. A technical note needs several independent dimensions: what it is, what broad domain it belongs to, what exact topic it addresses, which technologies or standards it concerns, what technique it uses, and how confident its claims are. YAML properties and links make those dimensions explicit and queryable without fragmenting a cross-domain concept.

### Provenance protects trust

Raw sources, durable claims, user synthesis, and model inference are different things. The system keeps external material in `Clippings/`, preserves raw Inbox captures after accepted curation, and expects durable notes to retain their own source URLs or source-note links with useful anchors. This makes it possible to revisit why a claim exists and to improve it when evidence changes.

### Automation assists; people decide

AI can speed up classification, decomposition, drafting, and connection-finding, but it should not silently become the author of canonical knowledge. The system treats AI output as a staged proposal, checks the exact source hash before promotion, and requires a human decision for each planned file operation. This keeps the knowledge graph reviewable and makes source changes visible instead of silently merging stale suggestions.

## Framework

The vault implements a continuous learning cycle:

```text
Capture → safety review → evidence-aware curation → human promotion → use and connect → revisit
```

Each stage has a distinct responsibility:

| Stage | Primary artifact | Question answered |
| --- | --- | --- |
| Capture | Inbox note or clipping | What should be retained before it is forgotten? |
| Safety review | Human eligibility decision | Is this material appropriate for this vault and for agent access? |
| Curation | Staged proposal | What independent knowledge can this source defensibly support? |
| Promotion | Durable atomic note | Which proposed changes should become canonical? |
| Use and connect | Learning, concept, reference, or composition note | How does this knowledge explain, support, or challenge another idea? |
| Revisit | Review and maintenance | Is the evidence, link structure, and status still useful? |

The cycle can be manual. Agent workflows are optional acceleration, not a prerequisite for learning or a replacement for judgment.

## Information architecture implementation

### Workflow folders and canonical notes

The filesystem represents process, not subject matter.

- `Inbox/` contains raw personal captures.
- `Clippings/` retains external source material and provenance.
- `AI/Inbox/` holds staged proposals awaiting review; `AI/Archive/` keeps their decisions.
- `Archive/` retains unchanged Inbox sources after accepted curation.
- `Daily/` supplies chronological context.
- `Categories/` holds domain dashboards, and `Templates/` contains note shapes and native query views.
- The vault root contains durable knowledge: concepts, learning notes, references, ideas, generalized work insights, and authorized investigations.

This separation prevents a raw source from looking like a settled claim, lets archive records remain traceable, and avoids building parallel subject-folder taxonomies.

### Facets and categories

The technical framework uses nine durable domain categories: [[Computational environments]], [[Communication systems]], [[Software systems]], [[Internet systems]], [[Information systems]], [[Infrastructure services]], [[Identity and trust]], [[Distributed workload platforms]], and [[Security evaluation and resilience]].

Categories answer the broad-domain question. `topics` answers the specific-subject question. `technologies`, `standards`, and `techniques` describe concrete products, specifications, and methods. `type`, `status`, `confidence`, `sensitivity`, and `ai` describe a note’s role, maturity, confidence, handling context, and agent eligibility. The exact schema is maintained in [[Documentation/Frontmatter Reference]].

### Evidence and composition

An atomic durable note preserves provenance near its substantive claims. It should distinguish source-backed statements from user synthesis and model inference. A composition note connects atomic notes to answer a research question or structure an explanation; it does not become a second canonical copy of the same claims. Transclusion makes this practical by allowing a composition to reuse a canonical section without copying it.

## AI implementation

The proposal system implements the philosophy of constrained assistance:

1. A human supplies one explicit, vault-relative source path (or the exact allowed intake folder) and reviews its YAML eligibility.
2. The agent processes only an eligible note, reading the smallest necessary body and evidence.
3. It writes one proposal per source to `AI/Inbox/`, including the exact source hash, evidence ledger, atomic note plan, candidate links, and planned operations.
4. A human accepts or rejects the proposal through `Promote proposal`.
5. On acceptance, promotion recomputes the source hash and applies only approved listed operations. On a mismatch, the proposal is stale and canonical content remains unchanged.

This is deliberately slower than unchecked summarization. The cost buys a clear audit trail, preserves authorial control, and limits the impact of incorrect or overconfident agent output. The exact security constraints and workflow requirements are in `AGENTS.md` and `SKILLS.md`.

## Security and privacy implementation

The system treats the vault as a personal learning environment, not an employer system of record or a security test platform. `ai: allow` is a workflow gate, not security isolation; community plugins and local agents can inherit the user’s desktop permissions.

The implementation therefore excludes credentials, customer data, employer-restricted content, non-public findings, and executable attachments. Authorized security work is confined to a home lab or user-controlled development-cloud environment and must record scope, isolation, evidence, cleanup, rollback, and cost. These constraints protect both the vault’s contents and the integrity of its knowledge claims.

## Portability and evolution

The vault can be used without AI, Git UI, Web Clipper, or any community plugin. Optional tools serve specific roles: capture convenience, local history, query views, or a proposal interface. They must not create a shadow knowledge store or make the core Markdown files dependent on a vendor-specific format.

The framework is intended to evolve through deliberate changes: new categories require review, new automation must preserve the safety and proposal boundaries, and a remote or backup strategy requires its own decision. The core design is stable when it continues to preserve files, provenance, atomicity, multidimensional links, and human control.

## Related documents

- [[Documentation/User Handbook]] — use the system in practice.
- [[Documentation/Vault Guide]] — governing architecture and data policy.
- [[Documentation/Frontmatter Reference]] — exact properties and controlled values.
- [[README]] — repository overview, installation orientation, and attribution.
