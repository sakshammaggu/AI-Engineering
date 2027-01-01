# Classical Machine Learning & Data

> **Roadmap Alignment:** Phase 4 — Classical ML and Data  
> **Parent Index:** [Engineering Notes](../README.md)

---

## Phase 4 Gate

> *"Given 99% accuracy on fraud data, explain why it may be worthless."*  
> (Covered at the conceptual level in [01_foundations/04_applications_and_challenges.md](./01_foundations/04_applications_and_challenges.md) and deepened in evaluation metrics.)

---

## Module Map

| Module | Scope | Status | Entry Point |
|---|---|---|---|
| `01_foundations/` | ML paradigm, traditional vs ML, workflow, learning types, challenges, AI vs ML vs DL, ML lifecycle, ML pipelines & MLOps | Complete | [Foundations Cheatsheet](./01_foundations/README.md) |
| `02_data_and_features/` | Splits, data leakage, preprocessing, feature engineering | Planned | — |
| `03_supervised_learning/` | Linear/logistic regression, trees, random forests, GBDT, k-NN | Planned | — |
| `04_unsupervised_learning/` | K-Means clustering, PCA, anomaly detection | Planned | — |
| `05_evaluation_and_tuning/` | Cross-validation, bias–variance, regularization, imbalance, ROC/PR-AUC | Planned | — |
| `06_ranking_and_recsys/` | Candidate generation, two-tower retrieval, NDCG | Planned | — |
| `07_ml_pipelines_and_ops/` | Batch vs streaming, feature stores, drift monitoring | Planned | — |

---

## Learning Dependency Flow

```mermaid
flowchart LR
    F["01_foundations"] --> D["02_data_and_features"]
    D --> S["03_supervised_learning"]
    D --> U["04_unsupervised_learning"]
    S --> E["05_evaluation_and_tuning"]
    U --> E
    E --> R["06_ranking_and_recsys"]
    E --> P["07_ml_pipelines_and_ops"]
```
