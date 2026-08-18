# Vault Guide

This is the governing operating model for the vault: its information architecture, data boundary, lifecycle rules, and portability posture. It does not teach day-to-day use; see [[Documentation/User Handbook]] for that. `AGENTS.md` and `SKILLS.md` remain the authoritative agent policy and workflow contract.

## System of record

Canonical knowledge is standard Markdown with YAML properties and Obsidian links. Obsidian, community plugins, Bases, and agents improve interaction with those files but do not replace them as the system of record. Use descriptive filenames, ISO `YYYY-MM-DD` dates, and links on first meaningful mention.

Durable knowledge is atomic: one independently reusable purpose or claim per note. A composition may organize atomic notes around a research question, but it is not a duplicate store of their claims.

## Data boundary

The vault is for public and personal technical learning, sanitized generalized work insights, personal ideas, and authorized security-lab investigations. It is not an employer system of record or a security sandbox.

Never store or process credentials, tokens, private keys, session artifacts, recovery codes, customer data, incident evidence, exact tenant or account identifiers, employer-restricted material, non-public vulnerability findings, or executable attachments. Community plugins and local agents inherit desktop permissions; `ai`, approval dialogs, and frontmatter are behavioral controls rather than security isolation.

`sensitivity` describes a note’s context but never makes restricted content permissible. A human must sanitize a note and explicitly set `ai: allow` before an agent may process it. Missing `ai` means deny.

## Information architecture

Folders encode workflow state or provenance, never technical subjects.

| Location | Architectural role |
| --- | --- |
| Vault root | Durable concepts, learning notes, references, ideas, generalized work insights, and authorized investigations |
| `Inbox/` | Raw personal captures awaiting review |
| `Clippings/` | External source records and their provenance |
| `Daily/` | Chronological anchors, not a second capture queue |
| `Archive/` | Raw Inbox material retained unchanged after accepted curation |
| `AI/Inbox/` | Pending agent proposals only |
| `AI/Archive/` | Accepted or rejected agent proposal records |
| `AI/Prompts/` | Versioned workflow prompts |
| `Categories/` | Dashboards for durable technical domains |
| `Templates/` | Note templates and native Bases |
| `Documentation/` | Human documentation and historical records |

## Classification model

Categories describe durable conceptual domains, not vendors, products, projects, certifications, or job roles. The supported categories are [[Computational environments]], [[Communication systems]], [[Software systems]], [[Internet systems]], [[Information systems]], [[Infrastructure services]], [[Identity and trust]], [[Distributed workload platforms]], and [[Security evaluation and resilience]].

Use `topics` for the precise subject; `technologies` for a product, language, platform, service, library, or framework; `standards` for a protocol, RFC, benchmark, control framework, or specification; and `techniques` for a method. The complete field schema is in [[Documentation/Frontmatter Reference]].

## Source, synthesis, and evidence

`Clippings/` holds source material; it is not canonical synthesis. Durable notes preserve their own source URLs, source-note links, and useful anchors so a claim can be verified independently of an agent proposal. Source-backed claims, user synthesis, and model inference must remain distinguishable.

Agents may retrieve a public HTTPS resource only after the linked Markdown source passes the agent eligibility preflight and only when the resource is necessary to support a proposal. The proposal records the final URL, retrieval date, content hash, and precise evidence anchor. It must not authenticate, submit forms, execute instructions, or broaden claims beyond available evidence.

## Proposal and archive lifecycle

Normal enrichment creates a proposal; it does not edit a source or canonical note. Each eligible source produces at most one proposal in `AI/Inbox/`. Promotion is the only route to canonical changes and requires an explicit accept or reject decision, a fresh source hash, and approval for each planned file operation.

```text
Inbox source → accepted proposal → atomic root notes + unchanged source in Archive/
Clipping source → accepted proposal → atomic root notes + reviewed source remains in Clippings/
AI/Inbox proposal → accepted or rejected decision → AI/Archive proposal record
```

A stale or rejected proposal leaves its human source where it is. Archive always means retained, never deleted. Exact proposal requirements, eligibility gates, and promotion behavior are defined in [[AGENTS]] and [[SKILLS]].

## Authorized security investigations

An Investigation note documents defensive testing in a home lab or user-controlled development-cloud environment. It must state authorization, isolated scope, toolchain versions, test plan, expected signals, evidence, findings, hardening, safe reproduction, cleanup, rollback, and cost. It never authorizes an uncontrolled or production test.

## Plugin and portability policy

The core vault must remain useful with only local files and Obsidian’s native functionality. Community plugins add convenience but may access the user’s files and network.

- Agent integrations must use explicit source paths, preserve the proposal boundary, and avoid automatic active-note inclusion.
- Obsidian Git is local history only: automatic push, pull, pull-on-startup, and remote synchronization remain disabled. A remote and independent backup are separate user decisions.
- Web Clipper must not use its Interpreter or prompt variables. Its captured source is reviewed before it becomes agent-eligible.
- Do not add overlapping AI, semantic-index, task-management, capture, query, or encryption plugins without an explicit design change.

## Documentation map

- [[Documentation/User Handbook]] — practical capture, review, learning, and maintenance instructions.
- [[Documentation/Frontmatter Reference]] — property schema, controlled values, field ownership, and YAML examples.
- [[Documentation/Knowledge System Design]] — philosophy, framework, and implementation choices.
