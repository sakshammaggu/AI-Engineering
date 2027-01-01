# Software & AI Engineering Notes

Structured, revision-ready engineering documentation aligned with the
[Applied AI & Agentic AI Engineer Roadmap](../roadmap/ai_engineer_roadmap.md).

> **Authoring Standard:** Every note in this directory follows the
> [Engineering Notes Writer Skill](../../.agent/skills/engineering-notes-writer/SKILL.md)
> (first-principles synthesis, equations, Mermaid diagrams, runnable code, and
> active-recall checks).

---

## Domain Map

```mermaid
flowchart LR
    M["math_for_ai (Phase 3)"] --> CML["04_classic_ml (Phase 4)"]
    CML --> DL["deep_learning (Phase 5)"]
    DL --> LLM["llm_systems (Phases 6-7)"]
    LLM --> RAG["retrieval_and_rag (Phase 8)"]
    LLM --> AGT["tools_mcp_and_agents (Phases 9-10)"]
    RAG --> EVAL["evals_and_observability (Phase 11)"]
    AGT --> EVAL
    EVAL --> SYS["ai_system_design (Phase 12)"]
    SYS --> INF["inference_and_gpus (Phase 13)"]
    SYS --> SEC["security_and_governance (Phase 14)"]
    DL --> FT["fine_tuning (Phase 15)"]
```

---

## Active Modules

| Domain Folder | Roadmap Phase | Status | Entry Point |
|---|---|---|---|
| `04_classic_ml/` | Phase 4: Classical ML & Data | Active | [Classical ML Index](./04_classic_ml/README.md) |

*(Additional domain directories are added incrementally as topics are distilled.)*
