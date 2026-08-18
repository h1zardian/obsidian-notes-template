# Technical Second Brain: Architecture, Operations & Master Handbook

A personal, local-first [Obsidian](https://obsidian.md/) knowledge base and cognitive architecture designed for lifelong mastery in computing foundations, and academic tech research.

This is an overview of the vault’s design and setup. [[Documentation/Vault Guide]] is the authoritative human operating manual; `AGENTS.md` and `SKILLS.md` define the agent contract.

---

## 1. Quickstart: The First Five Minutes

If you are opening this vault for the first time, follow these five steps:

1. **Open and Bookmark [[Home]]**: [[Home]] is your mission control. It embeds live dynamic Bases for your capture inbox, active learning, active security investigations, recent notes, and AI review queue.
2. **Capture Instantly to `Inbox/`**: Use the **Create new unique note** command (assign a convenient hotkey like `Ctrl/Cmd + N`). It creates a timestamped note in `Inbox/` using [[Templates/Capture Template]]. Do not pause your thinking to pick tags or folders.
3. **Keep capture frictionless**: Put your own rough notes in `Inbox/`; put external articles, videos, repositories, and documentation in `Clippings/` with [[Templates/Clipping Template]]. Do not choose a type, headings, or facets while capturing.
4. **Navigate by Categories & Dynamic Bases**: Browse the 9 category dashboards in `Categories/` to explore broad technical domains, or use the **Knowledge Base** dynamic view on [[Home]] to filter by precise `topics` and `technologies`. Never create subject folders.
5. **Review Safety Before AI Processing**: New captures default to `ai: deny`. Inspect and sanitize notes before changing them to `ai: allow`, then batch-curate `Inbox/` and `Clippings/` separately.

---

## 2. The Core Idea: Why This Vault Was Created

Traditional personal knowledge management (PKM) systems suffer from two systemic failure modes:

1. **The Folder Silo Trap**: Organizing notes by hierarchical subject folders (e.g., `Computer Science/Security/Cloud/AWS/IAM.md`) creates artificial boundaries. When a core concept spans multiple disciplines (e.g., *Cryptographic Nonces* applying across TLS, OAuth 2.0, and Blockchain consensus), folder hierarchies force arbitrary duplication or fragmentation.
2. **The Passive Ingestion Trap**: Storing bookmarks, raw PDFs, or uninspected AI summaries without active human synthesis leads to the "collector's fallacy"—where hoarding information is mistaken for understanding.

### The Architectural Solution

This vault is built on the **"File over App"** philosophy championed by Steph Ango (Kepano, CEO of Obsidian) and advanced Zettelkasten methodologies:

```mermaid
flowchart TB
    subgraph Intake["Intake and Provenance (Sparse Folders)"]
        Inbox["Inbox/ (Quick Captures)"]
        Clippings["Clippings/ (Web, PDF, Sources)"]
        Daily["Daily/ (Chronological Logs)"]
    end

    subgraph AIStaging["AI Staging and Governance"]
        AIInbox["AI/Inbox/ (Staged Proposals)"]
        AIArchive["AI/Archive/ (Audit Records)"]
    end

    subgraph CanonicalCore["Canonical Knowledge Graph (Vault Root)"]
        Concepts["Concepts (Atomic Principles & Claims)"]
        Learnings["Learning Notes (Active Study)"]
        Investigations["Security Investigations (Authorized Lab Work)"]
        Insights["Work Insights (Generalized Lessons)"]
        Syntheses["Syntheses (Literature Reviews)"]
        Refs["References (Static Specs & Data)"]
    end

    subgraph Views["Dynamic Query Dashboards"]
        Home["Home (Central Mission Control)"]
        Categories["Categories/ (9 Conceptual Domains)"]
        Bases["Templates/Bases (Native Query Views)"]
    end

    Inbox -->|"Batch curation"| AIInbox
    Clippings -->|"Batch distillation"| AIInbox
    AIInbox -->|"Promote with SHA-256 Check"| Concepts
    AIInbox -->|"Promote Proposal"| Learnings
    AIInbox -->|"Promote Proposal"| Syntheses
    AIInbox -.->|"Archive Record"| AIArchive
    Learnings -->|"Active Synthesis"| Concepts
    Investigations -->|"Security Evidence"| Concepts
    Concepts -.->|"Query Ingestion"| Bases
    Learnings -.->|"Query Ingestion"| Bases
    Investigations -.->|"Query Ingestion"| Bases
    Bases -.->|"Embedded into"| Home
    Categories -.->|"Organize by Domain"| Concepts
```

* **Flat Canonical Namespace**: All durable knowledge notes live at the **vault root**. Folders encode only workflow state (intake, staging, archiving), never technical subjects.
* **Separation of Provenance and Synthesis**: Raw external sources (`Clippings/`) are kept strictly separated from atomic claims (`Concepts`) and literature syntheses.
* **Human-in-the-Loop AI Governance**: AI never edits canonical knowledge directly. It generates cryptographically verifiable staged proposals under `AI/Inbox/` that require explicit human review and SHA-256 hash matching before promotion.
* **Zero Vendor Lock-In**: Plain Markdown, standard YAML frontmatter, native Obsidian Bases, and standard wikilinks ensure your second brain remains fully readable in any text editor for decades.

---

## 3. Security Boundary & Data Safety Policy

> [!CAUTION]
> ### 🛑 Strict Data Boundary (Zero-Trust)
> This vault is **not** an employer system of record or a security sandbox. Obsidian community plugins and local agents inherit your machine's file and network permissions.
> 
> **Never place, request, retain, or process the following in this vault:**
> - Credentials, tokens, API keys, private keys, session tokens, or authentication secrets.
> - Customer data, incident evidence, exact tenant/account IDs, or non-public vulnerability findings.
> - Employer-confidential or restricted data.
> - Executable attachments or untrusted binaries.

* **Fail-Safe Capture Defaults**: New captures default to `ai: deny` and `sensitivity: personal`.
* **Sanitization Rule**: Work notes must be stripped of proprietary names, tenant identifiers, and internal details before changing to `ai: allow`.

---

## 4. Information Architecture & Faceted Classification

Do not force a note into a single category. Instead, classify every note through **four independent metadata lenses**:

| Metadata Facet | Question It Answers | Example Values |
| --- | --- | --- |
| `type` | *What kind of knowledge artifact is this?* | `capture`, `concept`, `learning`, `work-insight`, `idea`, `investigation`, `reference`, `clipping`, `agent-proposal` |
| `categories` | *Which durable technical domain does this touch?* | `[[Computational environments]]`, `[[Identity and trust]]`, `[[Distributed workload platforms]]` |
| `topics` | *What exact subject or discipline is studied?* | `OAuth 2.0 PKCE`, `Formal Verification`, `eBPF Observability`, `Byzantine Fault Tolerance` |
| `technologies` / `standards` / `techniques` | *Which concrete product, platform, RFC, or method?* | `Kubernetes`, `Rust`, `Trivy` (technologies); `RFC 6749`, `NIST SP 800-53` (standards); `Fuzzing`, `Threat Modeling` (techniques) |

### The Nine Durable Conceptual Categories

Categories represent fundamental, timeless fields of computing and engineering—never vendors, roles, or certifications:

1. **[[Computational environments]]**: Host operating systems, runtimes, memory models, hardware abstractions, virtualization, and execution kernels.
2. **[[Communication systems]]**: Networking, protocols, routing, transport layer security, messaging fabrics, and data in transit.
3. **[[Software systems]]**: Architecture patterns, language paradigms, software design, compilation, and code structure.
4. **[[Internet systems]]**: Web architectures, browsers, DNS, edge infrastructure, API gateways, and public services.
5. **[[Information systems]]**: Data stores, databases, cryptographic primitives, data modeling, storage engines, and lifecycle governance.
6. **[[Infrastructure services]]**: Cloud providers, compute fabrics, storage backends, infrastructure-as-code, and core platform foundations.
7. **[[Identity and trust]]**: Authentication, authorization (RBAC/ABAC), cryptographic identity, PKI, federated identity, and trust boundaries.
8. **[[Distributed workload platforms]]**: Container orchestrators (Kubernetes), microservices, service meshes, serverless, and distributed consensus.
9. **[[Security evaluation and resilience]]**: Offensive security, threat modeling, vulnerability assessment, defensive posture, audit, observability, and incident recovery.

> [!NOTE]
> **Anti-Silo Rule**: `AZ-500` is a `learning` note, not a category. A Checkov/Trivy CI/CD implementation is a `work-insight` or `investigation`, not a category. A Hack The Box lab is a `learning` note or `investigation`, not a category. Connect each to the appropriate conceptual categories via wikilinks and YAML properties.

---

## 5. Operational Workflows: Step-by-Step Userflow

### Workflow 1: Immediate Capture (Zero-Friction Intake)
1. **Trigger**: When you have an idea, observation, question, or rough note, trigger **Create new unique note**. Put external articles, videos, repositories, and documentation in `Clippings/` instead.
2. **Location**: This creates `Inbox/YYYY-MM-DD HHmm.md` using [[Templates/Capture Template]].
3. **Behavior**: Write immediately without classifying. Defaults remain safe (`status: inbox`, `ai: deny`, `sensitivity: personal`).
4. **Daily Notes**: Use `Daily/` as a chronological anchor and reflection log—not as a dumping ground. Link daily entries to your captures or durable notes.

### Workflow 2: Weekly Safety Gate, Batch Curation, and Review
Open [[Home]] and inspect the Inbox and Sources views:
1. **Safety gate only**: Remove restricted content or leave the note at `ai: deny`. Do not classify, summarize, or assign facets.
2. **AI eligibility**: Set `ai: allow` explicitly only after the source is safe for the local agent to read.
3. **Batch curate**: Run `Batch curate intake` with exactly `Inbox/`, then again with exactly `Clippings/`. The agent YAML-preflights each immediate file and creates one proposal per eligible source.
4. **Review proposals**: The agent determines types, titles, metadata, links, content structure, and destination. A broad source may produce several distinct linked atomic notes.
5. **Promote selectively**: Refine only where your judgment adds value, then accept or reject through `Promote proposal`. Atomic notes are the default: every independently reusable idea receives its own note. An accepted Inbox curation moves the unchanged raw source to `Archive/`; an accepted clipping remains in `Clippings/` with a reviewed date. Accepted and rejected proposal records both move to `AI/Archive/`; nothing is deleted automatically.

### Workflow 3: Deep Academic Learning & Mastery
1. **Capture the learning trail**: Put your questions and rough notes in Inbox; put public papers, RFCs, videos, and documentation in Clippings.
2. **Safety gate and batch-curate**: Let the agent propose the relevant Learning, Concept, Reference, and Investigation notes and their metadata.
3. **Promote the useful structure**: Choose the proposals that form a meaningful learning thread; a durable Learning note can emerge after curation rather than needing to be created first.
4. **Active teaching loop**: Run the `Teach topic` skill on an eligible Learning note. The agent uses **Probe $\rightarrow$ Plan $\rightarrow$ Teach** and application questions.
5. **Validate safely**: Record hands-on work only in authorized Investigation notes and promote source-backed atomic concepts when ready.

### Workflow 4: Security Lab Investigations
Use [[Templates/Investigation Template]] for authorized home-lab or user-controlled development-cloud testing of security tooling, control configurations, vulnerability exposure, exploitability, detection, and hardening:
* **Structure**: Record the `Security objective`, `Test question`, `Authorized environment and scope`, `Toolchain and versions`, `Test plan and expected signals`, `Evidence and observations`, `Findings and hardening actions`, `Safe reproduction`, and `Cleanup, rollback, and cost`.
* **Methodological Review**: Run the `Review investigation` skill to review authorization, environmental isolation, evidence capture, detection opportunities, mitigation, blast-radius containment, rollback, and stop conditions before the human runs a test.

### Workflow 5: Composition Around One Research Question
When writing research papers, survey articles, or thesis chapters:
1. Let curation propose a Synthesis note only when one research question needs several atomic notes.
2. Assemble the argument by linking or transcluding promoted atomic concepts.
3. Put every independently reusable new claim in a separate atomic note and link it from the composition. Use headings that serve the argument.

### Workflow 6: Maintenance & Knowledge Graph Pruning
* **Monthly Audit**: Use Obsidian's **Random Note** plugin on 5 durable notes to prune stale links, resolve valuable unresolved links, and verify accuracy.
* **Local Git Checkpoints**: Obsidian Git performs an automatic local commit every 24 hours (1,440 minutes) with remote push strictly disabled (`disablePush: true`). Create manual local commits whenever completing a study milestone.

---

## 6. AI Augmentation & The Staged Proposal Protocol

All agent workflows operate under a strict, auditable staging protocol defined in [[AGENTS]] and [[SKILLS]]:

```mermaid
sequenceDiagram
    autonumber
    actor User as Human Operator
    participant Home as Home Dashboard
    participant Agent as Antigravity Agent
    participant Staging as AI/Inbox/ (Staging)
    participant Core as Vault Root (Canonical)

    User->>Home: Runs batch on Inbox/ or Clippings/
    Agent->>Agent: YAML-only preflight each immediate source
    Agent->>Agent: Reads eligible bodies and hashes each source
    Agent->>Staging: Writes one proposal per source
    User->>Home: Reviews proposal in AI Review Base
    User->>Agent: Invokes Promote Proposal (accept/reject)
    Agent->>Agent: Recomputes Source SHA-256 (Mismatch = Abort)
    Agent->>Core: Applies approved atomic file operations
    Agent->>Staging: Moves proposal to AI/Archive/
```

### The Seven Gated Skills

| Skill | Purpose | Input Criteria | Output |
| --- | --- | --- | --- |
| **Triage capture** | Classifies and enriches raw inbox notes | `Inbox/*.md`, `status: inbox`, `ai: allow` | Proposes type, filename, facets, links, and promotion |
| **Distill source** | Extracts source-backed claims & synthesis | `Clippings/*.md`, `ai: allow`, canonical URL | Proposes atomic concept notes and literature links |
| **Batch curate intake** | Curates one reviewed intake folder at a time | exactly `Inbox/` or `Clippings/` | One independent proposal per eligible source; decomposes reusable ideas into linked atomic notes |
| **Find connections** | Discovers high-signal semantic links | Root note, `status: draft\|active\|evergreen`, `ai: allow` | Proposes outbound links with 1-sentence reasons |
| **Teach topic** | Socratic learning & prerequisite mapping | `type: learning`, `status: draft\|active`, `ai: allow` | Prerequisite diagram, guided instruction, recall prompts |
| **Review investigation** | Reviews security-lab safety and hardening value | `type: investigation`, `status: draft\|active`, `ai: allow` | Scoped test plan, evidence criteria, mitigation, blast radius, and stop conditions |
| **Promote proposal** | Atomically applies staged proposal to canonical notes | `AI/Inbox/*.md`, explicit human decision | Verifies SHA-256 hash and executes planned file operations |

---

## 7. Supported Plugins & Environment Setup

| Plugin / Tool | Version | Configuration & Purpose |
| --- | :---: | --- |
| **Obsidian Native** | 1.8+ | Native Properties, Bases (`.base`), Templates, Daily Notes, Backlinks, Bookmarks, and File Recovery. |
| **Agent Console** | 2.3.0 | ACP-based integration connecting Antigravity (`agy-acp`). Active note auto-inclusion disabled; explicit path prompts only. |
| **Obsidian Git** | 2.39.0 | Local versioning. Auto-commit: `1440 min` (24h). `disablePush: true`, `autoPull: false`. |
| **Iconic** | Optional | Cosmetic icons only; it has no workflow, agent, or data role. |
| **Obsidian Web Clipper** | Official | Browser extension using **Technical Source** template. Interpreter and prompt variables disabled for privacy. |

### Installing and Configuring Plugins

1. **Agent Console (2.3.0)**: Install via **Settings → Community plugins**. Configure the local ACP binary path (for example, `<path-to-local-acp-binary>`). Keep active-note auto-inclusion disabled. For a single-note workflow, use the console's file pin or `@` autocomplete instead of typing a timestamped path; it must resolve to one unambiguous vault-relative Markdown file.
2. **Obsidian Git (2.39.0)**: Install via Community plugins. Set auto-commit interval to `1440` minutes. Ensure automatic push and pull remain disabled.
3. **Web Clipper "Technical Source" Template**:
   - **Behavior**: Create a new note in `Clippings/`
   - **Note name**: `{{title}}`
   - **Interpreter / Prompt Variables**: Disabled
   - **Properties**:
     ```yaml
     type: clipping
     status: draft
     created: "{{date}}"
     author: ["{{author}}"]
     source: "{{url}}"
     doi:
     citation-key:
     published: "{{published}}"
     retrieved: "{{date}}"
     reviewed:
     categories: []
     topics: []
     technologies: []
     standards: []
     sensitivity: public
     ai: deny
     ```
   - **Body**: Paste `{{content}}` directly below the minimal [[Templates/Clipping Template]] frontmatter. Do not add an editorial outline at clipping time.

---

## 8. How to Fully Utilize the Maximum Capability of This Vault

To unlock the full cognitive power of this second brain:

1. **Keep Concepts Atomic**: Each `concept` note should state **one main claim** in its title (e.g., `Optimistic Concurrency Control eliminates locking overhead in low-contention workloads.md`).
2. **Cultivate Useful Unresolved Links**: When writing a note, link to concepts you haven't yet mastered (e.g., `[[Raft Leader Election]]`). These act as a prioritized visual roadmap in your graph view.
3. **Leverage Native Bases on [[Home]]**: Use the embedded Bases on [[Home]] to track:
   - `Learning to revisit`
   - `Active security investigations`
   - `Recent durable notes`
   - `AI Review queue`
4. **Use Transclusions for Composition**: Never duplicate explanations. Use transclusions (`![[Note Name#Section]]`) to assemble atomic concepts into lecture notes, research syntheses, and technical design documents.
5. **Treat Daily Notes as Timelines, Not Inboxes**: Use daily notes for quick timestamped logs, meeting context, and reflections. Always link out to canonical root notes for persistent ideas.

---

## 9. Credits, Inspirations & Documentation

* **Foundational Architecture**: Adapted from [Kepano's Obsidian Vault Template](https://github.com/kepano/kepano-obsidian) and [[How I use Obsidian2]].
* **AI Integration Methodology**: Inspired by Eero Alvar's AI + Obsidian architectural patterns.
* **Official Documentation**:
  - [Obsidian Properties Documentation](https://help.obsidian.md/properties)
  - [Obsidian Bases (Tables & Queries)](https://help.obsidian.md/bases)
  - [Obsidian Web Clipper Manual](https://help.obsidian.md/web-clipper)
  - [Obsidian Community Plugin Security Policy](https://help.obsidian.md/plugins)
  - [Agent Console GitHub Repository](https://github.com/donivatamazondotcom/obsidian-agent-console)
  - [Obsidian Git GitHub Repository](https://github.com/Vinzent03/obsidian-git)
