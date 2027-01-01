# Engineering Documentation Folder Taxonomy

All technical revision notes live under `software_docs/engineering/`, organized
by engineering domain so topics scale cleanly alongside `software_docs/roadmap/ai_engineer_roadmap.md`.

---

## Top-Level Directory Map

```text
software_docs/engineering/
├── README.md                        # Master index of all engineering domains
├── programming_and_cs/              # Phases 1-2: Python, concurrency, DBs, networking, backend
├── math_for_ai/                     # Phase 3: Linear algebra, calculus, probability, stats, optimization
├── 04_classic_ml/                   # Phase 4: Classical ML, data pipelines, feature engineering, evals
├── deep_learning/                   # Phase 5: Neural nets, PyTorch, CNN/RNN, transformers, scaling
├── llm_systems/                     # Phases 6-7: LLM APIs, sampling, prompting, context engineering
├── retrieval_and_rag/               # Phase 8: Parsing, chunking, BM25, vector DBs, hybrid RAG
├── tools_mcp_and_agents/            # Phases 9-10: Tool design, MCP, A2A, skills, orchestration
├── evals_and_observability/         # Phase 11: Error analysis, golden sets, graders, tracing
├── ai_system_design/                # Phase 12: Gateways, caching, routing, multi-tenancy, capacity
├── inference_and_gpus/              # Phase 13: VRAM, prefill/decode, vLLM, quantization, parallelism
├── security_and_governance/         # Phase 14: Prompt injection, sandboxes, OWASP, privacy/compliance
└── fine_tuning/                     # Phase 15: SFT, LoRA/QLoRA, DPO/RLHF, embedding tuning
```

> **Rule:** Only create a domain directory when authoring its first notes—do not
> clutter the repo with empty placeholder trees beyond directories already
> initialized.

---

## Inside a Domain Folder (Example: `04_classic_ml/`)

Order modules sequentially by conceptual dependency using two-digit prefixes:

```text
04_classic_ml/
├── README.md                        # Domain overview, module map, and roadmap Gate
├── 01_foundations/                  # Intro to ML, paradigm, lifecycle, learning types, challenges
│   ├── README.md                    # 1-page module cheatsheet, concept map, self-check quiz
│   ├── 01_paradigm_and_need.md
│   ├── 02_learning_workflow_pipeline.md
│   ├── 03_learning_paradigms.md
│   └── 04_applications_and_challenges.md
├── 02_data_and_features/            # Splits, leakage, preprocessing, feature engineering
├── 03_supervised_learning/          # Linear/logistic models, trees, RF, GBDT, k-NN, SVM
├── 04_unsupervised_learning/        # Clustering, dimensionality reduction, anomaly detection
├── 05_evaluation_and_tuning/        # Bias-variance, regularization, CV, imbalance, ROC/PR-AUC
├── 06_ranking_and_recsys/           # Candidate generation, two-tower, NDCG
└── 07_ml_pipelines_and_ops/         # Batch vs streaming, feature stores, drift, serving skew
```

---

## Naming & Linking Conventions

1. **Lowercase `snake_case`**: All directories and Markdown files use lowercase
   `snake_case` (except `README.md`).
2. **Numeric Prefixes (`01_`, `02_`, ...)**: Use prefixes where reading order
   matters (foundations, sequential pipelines). Omit prefixes for reference lookups.
3. **`README.md` in Every Directory**: Every domain and module directory has a
   `README.md` serving as its table of contents and quick-revision summary.
4. **Relative Links**: Always link between sibling and parent docs with relative
   paths (e.g., `./01_paradigm_and_need.md`, `../README.md`) so navigation works
   both locally and on GitHub.
