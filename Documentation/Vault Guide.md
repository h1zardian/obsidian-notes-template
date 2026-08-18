# Vault Guide

## Operating model

This is a local-first technical knowledge base. Keep knowledge in standard Markdown, YAML properties, links, templates, and native Bases. Obsidian and community plugins improve the experience; they are not the system of record.

Use descriptive titles and ISO `YYYY-MM-DD` dates. Add links on first meaningful mention and leave useful unresolved links when they expose a real knowledge gap. Keep folders sparse: folders encode intake, review, provenance, or archive state; categories and properties describe subject matter.

## Scope and data boundary

The vault covers public/personal technical learning, generalized work insights, and occasional personal ideas. It is not an employer system of record.

Community plugins inherit desktop file/network permissions. `AGENTS.md` and approval dialogs are behavioral controls, not a sandbox.

## Information architecture

- `Inbox/`: unprocessed captures.
- `AI/Inbox/`: staged agent proposals only.
- `AI/Archive/`: accepted or rejected proposal records.
- `AI/Prompts/`: versioned Agent Console quick prompts.
- `Archive/`: retained raw Inbox material after accepted curation; never a deletion queue.
- `Clippings/`: external source material and its provenance; it is deliberately separate from `Inbox/`.
- `Daily/`: dated daily anchors, not a second inbox.
- `Categories/`: dashboards for durable conceptual security domains.
- `Templates/`: note templates and native Bases.
- `Documentation/`: vault policy, operating guide, and implementation record; it is not a knowledge-note folder.
- Vault root: durable concepts, learning records, generalized work insights, ideas, security investigations, and references.

## Categories and facets

Use these nine categories:

- [[Computational environments]]
- [[Communication systems]]
- [[Software systems]]
- [[Internet systems]]
- [[Information systems]]
- [[Infrastructure services]]
- [[Identity and trust]]
- [[Distributed workload platforms]]
- [[Security evaluation and resilience]]

Categories answer the durable technical area. They are never roles, certifications, projects, vendors, or products. A note may have several categories.

The categories collectively cover host operating environments; networking and protocols; software execution; internet-facing applications; data stores and information handling; infrastructure services; identity, authentication, and authorization; distributed cloud-native workloads; and security research, evaluation, defense, and recovery.

Use `topics` for the exact subject, `technologies` for products/platforms/tools, `standards` for specifications and frameworks, `techniques` for methods, and `type` for the note’s purpose. For example, AZ-500 is a Learning note whose topics can include Azure RBAC and Azure Policy; a Checkov/Trivy pipeline is a Work Insight or Investigation linked to infrastructure-as-code and container-image-security topics; a Hack The Box lab is a Learning note or Investigation linked to techniques such as enumeration and privilege escalation. Browse Categories for durable areas and Knowledge Base’s **By topic** view for precise subjects.

## Properties

Use only the property vocabulary registered in `.obsidian/types.json`.
For allowed values, examples, ownership, and common workflow changes, see
[[Frontmatter Reference]].

- `type`: capture, concept, learning, work-insight, idea, investigation, reference, clipping, or agent-proposal.
- `status`: canonical notes use inbox, draft, active, evergreen, or archived; proposals use proposed, accepted, or rejected.
- `categories`, `topics`, `technologies`, `standards`, `techniques`: reusable links/lists. Technologies include products, languages, platforms, services, libraries, and frameworks. Standards include protocols, RFCs, benchmarks, specifications, and control frameworks.
- `citation-key`, `doi`, `isbn`, `author`, `source`, `published`, `retrieved`: bibliographic provenance metadata for literature, clippings, and formal references.
- `sensitivity`: public, personal, or work.
- `ai`: allow or deny. Missing means deny.
- `confidence`: low, medium, or high.
- `source`: one canonical source or provenance link; `sources`: multiple source or provenance links for a durable atomic note.
- `reviewed`: leave empty while a Learning or Clipping note needs review.

## Security investigations

An `investigation` is an authorized security lab activity, not a generic scientific exercise. Use it in a home lab or user-controlled development-cloud environment to evaluate tooling, control configuration, vulnerability exposure, safe exploitability, detection, and hardening. Record authorization, isolated scope, toolchain/version, test plan, expected signals, evidence, findings, mitigations, safe reproduction, cleanup, rollback, and cost. Never use it to test production or a system without explicit authorization.

## Review and promotion

1. Capture your own rough thinking in `Inbox/`; clip external material into `Clippings/`. Both default to `ai: deny`.
2. During weekly review, perform only the safety gate: remove restricted material or leave the note denied. Do not classify, title, tag, summarize, or organize it.
3. Set `ai: allow` only after the note contains no restricted material.
4. From [[Home]], run `Batch curate intake` once with `Inbox/` and once with `Clippings/`. It preflights every immediate Markdown file and creates one proposal per eligible source.
5. After preflight, the agent may read an explicit public HTTPS link in an eligible capture or clipping when it is needed as evidence. It never authenticates, submits data, executes page instructions, crawls broadly, or fills gaps from model memory; it records fetched URL, date, content hash, and anchor in the proposal.
6. Atomic notes are the default: a proposal must decompose every independently reusable idea into a distinct, linked atomic note. A note is complete by evidence—not word count—within its bounded scope: source-supported claim, mechanism/rationale, and material limits or implications. It must preserve the source and list every planned operation.
7. Review, refine only where your judgment adds value, then promote with explicit accept/reject decisions. Promotion rechecks the source hash and requests a per-file approval.
8. Review the Git diff. Obsidian Git creates one local commit every 24 hours; use a manual commit whenever you need an earlier checkpoint.

To improve a previously distilled source or its promoted notes, run `Distill source`
with that one eligible clipping path. It may propose evidence-backed edits; Batch curate
intake deliberately skips already-reviewed clippings.

Only `Promote proposal` may change canonical content from an agent proposal. A changed source invalidates its proposal; rerun the original workflow instead of merging stale text.

## Archiving lifecycle

Archive means retained and recoverable, never deleted.

- **Accepted Inbox curation:** Promote the approved durable atomic notes, then move the original dump unchanged to `Archive/`. This keeps raw material traceable without leaving it in the capture queue or duplicating it at the vault root.
- **Accepted Clippings distillation:** Keep the source note in `Clippings/`, preserve its canonical URL, and set `reviewed` to the distillation date through a separately approved edit. Promoted notes link to that clipping or directly cite its URL and anchor.
- **Rejected, incomplete, ambiguous, stale, or no-change proposal:** Leave its human source where it is for later work. Do not archive it merely because a proposal was rejected.
- **Every proposal decision:** Promote moves accepted or rejected proposal records from `AI/Inbox/` to `AI/Archive/`, recording the decision. `AI/Inbox/` holds only items awaiting review.
- **Never delete automatically:** Neither a human-source note nor an AI proposal is automatically deleted by a workflow.

The normal lifecycle is:

```text
Inbox dump → durable atomic notes → Archive/raw dump
Clipping → durable atomic notes → Clippings/reviewed source
AI/Inbox proposal → accepted or rejected → AI/Archive proposal record
```

## Plugins and portability

The supported workflow plugins are Agent Console 2.3.0 and Obsidian Git 2.39.0. Iconic is installed as an optional cosmetic plugin and does not affect the workflow. Core functionality relies on Properties, Bases, Templates, Daily Notes, Search, Backlinks, Random Note, File Recovery, and Bookmarks.

Agent Console runs the configured `antigravity-acp` with permissions gated. It does not automatically include the active note, and it does not auto-export conversations. For a single-note skill, pin the file in the console or use its `@` autocomplete; the pin/mention is accepted only when the console resolves it to one unambiguous vault-relative Markdown path. Obsidian Git creates one local commit every 24 hours. Automatic push, pull, pull-on-startup, and remote synchronization are disabled; a private remote requires a separate deliberate decision. Git history is not encryption; File Recovery is not backup.

Use the official Web Clipper only with the domain-neutral Technical Source template. Keep Interpreter and all prompt variables disabled because Interpreter sends page HTML to its selected model. Clip sources without summary headings, complete only provenance that is readily available, and batch-distill them later.

For plugin installation and recovery details, see [[README]].
