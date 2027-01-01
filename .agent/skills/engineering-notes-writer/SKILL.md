---
name: engineering-notes-writer
description: >-
  Use this skill whenever distilling articles, documentation, tutorials, papers,
  or technical concepts into crisp, revision-ready Markdown engineering notes
  inside software_docs/engineering/. Enforces structured folder organization,
  first-principles synthesis without verbatim copy-pasting, mathematical rigor,
  Mermaid diagrams/charts, concrete examples, runnable code, and active-recall checks.
---

# Engineering Notes Writer

Transform raw technical sources into high-signal, self-contained revision notes
under `software_docs/engineering/`. Notes must optimize for **rapid recall and
deep understanding** weeks or months later—never verbatim copy-paste.

## Core Principles

1. **No Copy-Paste**: Read and understand the source completely, then rewrite
   every concept from first principles in tight, structured prose.
2. **Scope Discipline + Complete Depth**: Cover only the topics warranted by
   the source/request (do not pad with unrelated chapters), while making each
   included topic self-contained with the **exact intuition, math, diagrams,
   examples, and code** needed to keep it in mind.
3. **Multi-Modal Clarity**: Abstract concepts stick when anchored by four views:
   - *Intuition*: plain-English mental model ("why it exists").
   - *Formalism*: clean equations with every symbol defined.
   - *Visuals*: Mermaid diagrams, architecture flows, charts, and tables.
   - *Grounding*: worked concrete examples and minimal runnable code.
4. **Engineering Judgment**: Highlight trade-offs, failure modes, and *"when to
   use vs. when NOT to use"* rules rather than treating concepts as isolated trivia.

---

## Authoring Workflow

### Step 1: Deconstruct the Source Completely
- Read the entire source: headings, body prose, **embedded diagrams/infographics**,
  tables, code blocks, and any accompanying quiz or exercises.
- Extract a structured inventory of:
  - Core definitions & mental shifts
  - Workflows / pipelines / lifecycles
  - Taxonomies / paradigms / variants
  - Real-world problem framings & failure modes
- Strip out marketing fluff, repetitive intros, and promotional noise.

### Step 2: Place Properly in `software_docs/engineering/`
- Consult [Folder Taxonomy](./references/folder_taxonomy.md) to pick the right
  domain folder (aligned with `software_docs/roadmap/ai_engineer_roadmap.md`)
  and module path.
- Decide file granularity:
  - **Focused single topic** (< ~250 lines): write one `NN_topic_name.md` inside
    the module folder.
  - **Multi-pillar / foundational topic**: create a numbered subfolder
    `NN_<topic>/` containing a `README.md` (1-page cheatsheet + index) and
    2–5 focused `.md` files (one distinct cognitive unit per file).
- Always keep parent `README.md` indexes (`software_docs/engineering/README.md`
  and module `README.md`) synchronized with relative links to new files.

### Step 3: Draft Using the Canonical Note Structure
- Follow [Note Template](./resources/note_template.md) for every note:
  - **Metadata Header & TL;DR Mental Model**
  - **First-Principles Breakdown + Equations** (`$...$` / `$$...$$` with symbol
    definitions and a 1-line plain-English translation)
  - **Mermaid Diagrams & Charts** (quote node labels containing `()`, `[]`, or
    `{}`; use only supported types: `flowchart`, `sequenceDiagram`,
    `stateDiagram-v2`, `classDiagram`, `erDiagram`, `xychart-beta`; avoid HTML tags)
  - **Comparison / Decision Tables** (contrast alternatives, paradigms, or
    symptom-to-mitigation mappings)
  - **Worked Example + Minimal Runnable Code** (align code comments directly to
    the theoretical steps)
  - **Pitfalls & Engineering Rules of Thumb**
  - **Active Recall Check** (collapsible `<details>` self-test questions)

### Step 4: Verify Before Finishing
Run this quality gate across all created or modified files:
1. **Math Integrity**: Every `$...$` / `$$...$$` block renders cleanly; literal
   currency `$` in prose is escaped (`\$`) and every equation variable is defined.
2. **Mermaid Validity**: No unquoted parentheses/brackets in node labels, no
   unsupported diagram keywords, and clear directional readability.
3. **Code Execution**: Run any Python snippet (or verify syntax/output) if an
   environment is available; clearly label conceptual pseudocode if non-runnable.
4. **Link Check**: Confirm all relative links between `README.md` indexes and
   note files resolve to exact filenames on disk.
5. **Revision Readability Test**: Scan headings, tables, and diagrams—can a reader
   reconstruct the full mental model in under 3 minutes? If not, tighten prose
   and sharpen visuals.
