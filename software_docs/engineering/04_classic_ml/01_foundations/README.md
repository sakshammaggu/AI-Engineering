# Module 01: Foundations of Machine Learning

> **Distilled From:**
> - [GeeksforGeeks — Introduction to Machine Learning](https://www.geeksforgeeks.org/machine-learning/introduction-machine-learning/)
> - [GeeksforGeeks — AI vs Machine Learning vs Deep Learning](https://www.geeksforgeeks.org/artificial-intelligence/artificial-intelligence-vs-machine-learning-vs-deep-learning/)
> - [GeeksforGeeks — Machine Learning Lifecycle](https://www.geeksforgeeks.org/machine-learning/machine-learning-lifecycle/)
> - [GeeksforGeeks — What is Machine Learning Pipeline](https://www.geeksforgeeks.org/blogs/machine-learning-pipeline/)
>
> **Roadmap Track:** Phase 4 — Classical ML and Data  
> **Revision Time:** ~25–30 minutes across all 7 notes (3–4 minutes using this cheatsheet)

---

## 1. Concept Map

```mermaid
flowchart LR
    P["01: Paradigm & Need"] --> W["02: 5-Stage Learning Pipeline"]
    W --> T["03: Learning Paradigms"]
    T --> C["04: Applications & Challenges"]
    C --> H["05: AI vs ML vs DL"]
    H --> L["06: 10-Stage ML Lifecycle"]
    L --> PL["07: ML Pipelines & MLOps"]

    P --- P1["Data + Labels -> Learned Model (ERM)"]
    W --- W1["Data -> Algo -> Train -> Predict -> Eval"]
    T --- T1["Supervised | Unsupervised | Reinforcement"]
    C --- C1["Framing | Overfitting | Bias | Drift"]
    H --- H1["DL subset ML subset AI"]
    L --- L1["Frame -> Prepare -> Model -> Ship & Monitor"]
    PL --- PL1["Train/Infer | Batch/Real-Time | MLOps"]
```

---

## 2. Notes Index

| File | Core Focus | Key Artifacts Inside |
|---|---|---|
| [01_paradigm_and_need.md](./01_paradigm_and_need.md) | What ML is, Traditional vs ML, 4 drivers, when NOT to use ML | ERM equation, Trad vs ML Mermaid, ML decision flowchart |
| [02_learning_workflow_pipeline.md](./02_learning_workflow_pipeline.md) | 5-stage pipeline, Gradient Descent math, unseen evaluation | Pipeline diagram, hand-worked GD trace, verified `sklearn` pipeline |
| [03_learning_paradigms.md](./03_learning_paradigms.md) | Supervised (Classification/Regression), Unsupervised (Clustering), RL | Taxonomy diagram, BCE/MSE/K-Means/RL math, API code comparison |
| [04_applications_and_challenges.md](./04_applications_and_challenges.md) | Domain framing, Accuracy Paradox, Bias–Variance, Privacy, Explainability, Ops | Domain matrix, U-curve + diagnostic tree, verified overfitting & fraud demos |
| [05_ai_vs_ml_vs_dl.md](./05_ai_vs_ml_vs_dl.md) | Nested hierarchy ($\text{DL} \subset \text{ML} \subset \text{AI}$), manual vs. auto features, data/compute trade-offs | Containment & pipeline diagrams, composition math, verified `make_circles` demo |
| [06_ml_lifecycle.md](./06_ml_lifecycle.md) | Full 10-stage production lifecycle grouped into 4 iterative phases | Circular lifecycle diagram, scaling/EDA/F1/CV math, verified `ColumnTransformer` + `GridSearchCV` pipeline |
| [07_ml_pipeline.md](./07_ml_pipeline.md) | Automated ML pipelines: 6 build steps, 4 pipeline types, ML Pipeline vs. MLOps | Composition math, 4-type diagram, stratified-split correction, verified `Pipeline` + `joblib` demo |

---

## 3. 30-Second Recall Summary

| Anchor | Must-Remember Core Idea |
|---|---|
| **Core Formula (ERM)** | $\hat{\theta} = \arg\min_\theta \frac{1}{N} \sum_{i=1}^N \ell(f_\theta(x_i), y_i)$ — adjust parameters to minimize average mistakes on data |
| **Trad vs. ML** | Trad: `Data + Explicit Rules -> Output` \| ML: `Data + Outcomes -> Model` (learns rules automatically) |
| **5 Pipeline Stages** | `Data` $\rightarrow$ `Algorithm` $\rightarrow$ `Training` $\rightarrow$ `Prediction` $\rightarrow$ `Evaluation` on **unseen** data |
| **3 Paradigms** | **Supervised** ($(x,y)$: Classification/Regression) \| **Unsupervised** ($x$ only: Clustering) \| **RL** (Agent/Environment rewards) |
| **5 Core Challenges** | Data Quality & Bias • Overfitting vs Generalization • Privacy • Explainability • Compute, Deployment & Drift |
| **AI vs ML vs DL** | $\text{DL} \subset \text{ML} \subset \text{AI}$ — AI includes rules/search; ML learns from data ($\phi(x)$); DL learns representations automatically via multi-layer neural nets |
| **10-Stage Lifecycle** | **Frame & Gather** (1–2: Problem, Data) → **Prepare** (3–5: Clean, EDA, Feature Eng.) → **Model** (6–8: Select, Train, Eval/Tune) → **Ship & Sustain** (9–10: Deploy, Monitor/Retrain) |
| **ML Pipeline vs. MLOps** | **Pipeline** = single automated workflow (Train/Infer, Batch/Real-Time); **MLOps** = broader ops managing *many* pipelines (CI/CD, versioning, drift monitoring, retraining) |

---

## 4. Active Recall Self-Check (Complete Module Quiz)

<details>
<summary>Q1. What is the primary function of machine learning compared to traditional programming?</summary>

To identify statistical patterns from data and learn a parameterized model that makes predictions or decisions on new data without humans writing explicit rule logic for every case.

</details>

<details>
<summary>Q2. Which of these is NOT a typical ML problem: Image recognition, Speech processing, Database backup scheduling, Fraud detection?</summary>

**Database backup scheduling** — deterministic cron/policy rules solve it cleanly with 100% reliability; ML is unnecessary there.

</details>

<details>
<summary>Q3. What is the key difference between Supervised and Unsupervised learning?</summary>

**Supervised learning** trains on labeled input–output pairs $(x_i, y_i)$, whereas **unsupervised learning** finds latent patterns or clusters in unlabeled data $\{x_i\}$.

</details>

<details>
<summary>Q4. Categorize: (a) predicting house prices from past sales, (b) grouping customers by purchase behavior without labels.</summary>

- (a) **Supervised Regression** (continuous numeric target from labeled history).
- (b) **Unsupervised Clustering** (grouping similar unlabeled records).

</details>

<details>
<summary>Q5. How does Reinforcement Learning train an agent?</summary>

Through **trial-and-error interaction** with an environment, taking actions $a_t$ and receiving **rewards or penalties** $r_{t+1}$ to learn a policy $\pi(a \mid s)$ maximizing long-term discounted return $G_t$.

</details>

<details>
<summary>Q6. Why is high training accuracy insufficient—or even dangerous—for judging a model?</summary>

1. **Overfitting:** An overly complex model can score 100% on training data by memorizing noise and collapse on unseen test inputs.
2. **Class Imbalance:** Even on test data, 99% accuracy on a 99:1 dataset can mean catching 0% of the minority class (e.g., fraud).

</details>

<details>
<summary>Q7. How do ML systems improve accuracy over time in production?</summary>

Through **iterative feedback loops**: collecting fresh real-world data and outcome labels, detecting drift, and retraining/updating parameters.

</details>

<details>
<summary>Q8. Name the five core challenges every production ML system must manage.</summary>

1. **Data Quality & Bias** (skewed/noisy inputs yield unfair or wrong outputs)
2. **Overfitting & Generalization** (Bias–Variance tradeoff)
3. **Privacy & Security** (sensitive PII exposure)
4. **Explainability** (interpreting black-box decisions)
5. **Deployment, Compute & Maintenance** (compute cost, training-serving skew, data/concept drift)

</details>

<details>
<summary>Q9. How do AI, ML, and DL differ in scope and feature handling?</summary>

$\text{DL} \subset \text{ML} \subset \text{AI}$. **AI** covers any intelligent system (including fixed rules/search); **ML** learns statistical patterns from data and typically uses manually engineered features $\phi(x)$; **DL** stacks multi-layer neural networks to automatically extract hierarchical features from raw inputs (images, audio, text, video).

</details>

<details>
<summary>Q10. Recall the 4 phases (10 steps) of the ML Lifecycle and why it is drawn as a loop.</summary>

1. **Frame & Gather:** Problem Definition, Data Collection  
2. **Prepare & Understand:** Data Cleaning & Preprocessing, EDA, Feature Engineering & Selection  
3. **Model & Validate:** Model Selection, Model Training, Evaluation & Tuning  
4. **Ship & Sustain:** Deployment, Monitoring & Maintenance  

It is a **loop** because evaluation findings refine features/models, and live production drift (data or concept drift) triggers fresh data collection and retraining.

</details>

<details>
<summary>Q11. Distinguish ML Lifecycle, ML Pipeline, and MLOps in one sentence each.</summary>

- **ML Lifecycle:** the 10-stage end-to-end process from business problem definition through live monitoring and retraining.
- **ML Pipeline:** an automated executable workflow chaining preprocessing, features, model training/inference, and evaluation.
- **MLOps:** the broader discipline operating multiple ML pipelines reliably with CI/CD, versioning, monitoring, governance, and retraining.

</details>
