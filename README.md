# Technical Second Brain

A local-first [Obsidian](https://obsidian.md/) vault template for building durable technical knowledge across computing foundations and academic research.

It is designed for people who want more than a bookmark collection: capture material quickly, preserve its provenance, turn it into small evidence-backed notes, and connect those notes into a knowledge graph that remains readable as plain Markdown.

> [!NOTE]
> This repository is a template. Do not put credentials, customer data, incident evidence, employer-confidential material, or untrusted executables in a copy of this vault.

## Why this template

The vault takes its starting point from [Kepano’s Obsidian Vault Template](https://github.com/kepano/kepano-obsidian), particularly its file-first, low-friction approach to personal knowledge management. It adapts that philosophy for technical note-taking and documentation work:

- A flat namespace for durable notes, with folders reserved for workflow state and provenance rather than technical subjects.
- YAML properties and Obsidian links for multi-dimensional classification across concepts, products, standards, and techniques.
- Separate capture and source queues so raw material never masquerades as canonical knowledge.
- Native Obsidian Bases and templates for review, navigation, and capture.
- A human-reviewed, proposal-based AI workflow that preserves source material and requires hash verification before edits are promoted.
- An explicit safety boundary for personal learning and authorized lab work.

## What is included

- `Home.md`: a dashboard for capture, review, active learning, investigations, and recent notes.
- Root-level durable notes: atomic concepts, learning notes, references, ideas, generalized work insights, and authorized investigations.
- `Inbox/` and `Clippings/`: separate queues for rough captures and external sources.
- `AI/`: staged agent proposals and their decision archive.
- `Categories/`: nine durable technical-domain dashboards.
- `Templates/`: note templates and native Base views.
- `Documentation/`: the operating rules, frontmatter reference, and user handbook.

## Getting started

1. Clone or download this repository, then open its folder as an Obsidian vault.
2. Open and bookmark [[Home]].
3. Configure Obsidian’s Templates and Daily Notes features if desired, then use `Templates/` as the source directory.
4. Capture your own rough thoughts in `Inbox/`; save public articles, papers, videos, repositories, and documentation in `Clippings/`.
5. Keep new material at `ai: deny` until it has been reviewed and sanitized.
6. Read the [User Handbook](Documentation/User%20Handbook.md) before configuring optional community plugins or AI-assisted workflows.

The vault works as ordinary Markdown without optional plugins. Its richer views use native Obsidian properties, Bases, templates, backlinks, and search.

## Core workflow

```text
Capture or clip → safety review → staged proposal → human decision → durable atomic notes
                                      ↓
                                retained audit record
```

The operating model intentionally separates raw inputs from reusable knowledge. AI-assisted curation may propose changes, but it does not directly rewrite canonical notes: review and promotion remain human-controlled.

For the complete workflow, metadata vocabulary, safety boundary, plugin configuration, and maintenance guidance, see:

- [User Handbook](Documentation/User%20Handbook.md)
- [Vault Guide](Documentation/Vault%20Guide.md)
- [Frontmatter Reference](Documentation/Frontmatter%20Reference.md)
- [Knowledge System Design](Documentation/Knowledge%20System%20Design.md)
- [Agent policy](AGENTS.md) and [workflow contract](SKILLS.md)

## Design principles

- **Files over app state.** Markdown and YAML are the system of record.
- **Atomic, evidence-aware notes.** One independently reusable purpose or claim per durable note; preserve the supporting source and its anchor.
- **Facets over subject folders.** Categories describe broad domains; `topics`, `technologies`, `standards`, and `techniques` supply precision.
- **Provenance separate from synthesis.** Clippings remain source records; promoted notes hold bounded, reusable knowledge.
- **Human judgment at the safety gate.** Review content before any agent is allowed to read it, and approve proposed edits explicitly.

## Optional integrations

This template can be used with Obsidian’s built-in functionality alone. The documented optional integrations are:

- [Obsidian Git](https://github.com/Vinzent03/obsidian-git) for local checkpoints, with automatic push and pull disabled.
- [Agent Console](https://github.com/donivatamazondotcom/obsidian-agent-console) for explicit, proposal-based agent workflows.
- The official [Obsidian Web Clipper](https://help.obsidian.md/web-clipper) for source capture, with its Interpreter and prompt variables disabled.

See the handbook for configuration and privacy requirements. Community plugins inherit your desktop permissions; install and configure them deliberately.

## Inspiration and attribution

This template is adapted from [Kepano’s Obsidian Vault Template](https://github.com/kepano/kepano-obsidian). Its technical documentation, evidence-oriented curation, and safeguarded AI proposal workflow are template-specific extensions. Please retain the original license and attribution when redistributing derivative work.

## Contributing and use

Make this vault your own: revise its templates, categories, and workflows to fit your practice. Review the policy and documentation before changing the AI workflow or adding plugins, especially where content privacy and agent access are involved.

Licensed under the [MIT License](LICENSE).
