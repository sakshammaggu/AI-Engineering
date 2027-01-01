# Machine Learning Lifecycle (10-Stage Production Framework)

> **Source:** [GeeksforGeeks — Machine Learning Lifecycle](https://www.geeksforgeeks.org/machine-learning/machine-learning-lifecycle/)  
> **Roadmap Track:** Phase 4 — Classical ML and Data *(expands into Phase 12: MLOps / Production AI)*  
> **Prev:** [05_ai_vs_ml_vs_dl.md](./05_ai_vs_ml_vs_dl.md) | **Next:** [07_ml_pipeline.md](./07_ml_pipeline.md)

---

## 1. Mental Model (TL;DR)

The [5-stage learning workflow](./02_learning_workflow_pipeline.md) explains *how an algorithm fits patterns*. The **Machine Learning Lifecycle** is the full **10-stage end-to-end engineering framework** for taking a real-world problem from vague business goal to a monitored, continuously retrained production system.

**Memory Anchor — Group the 10 steps into 4 phases:**
1. **Frame & Gather (Steps 1–2):** Problem Definition $\rightarrow$ Data Collection
2. **Prepare & Understand (Steps 3–5):** Data Cleaning & Preprocessing $\rightarrow$ EDA $\rightarrow$ Feature Engineering & Selection
3. **Model & Validate (Steps 6–8):** Model Selection $\rightarrow$ Model Training $\rightarrow$ Evaluation & Tuning
4. **Ship & Sustain (Steps 9–10):** Deployment $\rightarrow$ Monitoring & Maintenance *(loops back to data & retraining)*

---

## 2. Full 10-Stage Circular Architecture

```mermaid
flowchart TB
    subgraph PA["Phase A: Frame & Gather"]
        S1["01. Problem Definition"] --> S2["02. Data Collection"]
    end

    subgraph PB["Phase B: Prepare & Understand"]
        S3["03. Data Cleaning & Preprocessing"] --> S4["04. Exploratory Data Analysis (EDA)"]
        S4 --> S5["05. Feature Engineering & Selection"]
    end

    subgraph PC["Phase C: Model & Validate"]
        S6["06. Model Selection"] --> S7["07. Model Training"]
        S7 --> S8["08. Model Evaluation & Tuning"]
    end

    subgraph PD["Phase D: Ship & Sustain"]
        S9["09. Model Deployment"] --> S10["10. Monitoring & Maintenance"]
    end

    S2 --> S3
    S5 --> S6
    S8 -- "Tune Hyperparams / Revisit Features" --> S5
    S8 --> S9
    S10 -- "Drift / Accuracy Drop -> Retrain" --> S2
```

*(Note: Real ML lifecycles are **iterative, not linear**—insights from Step 4 EDA often send you back to Step 2 for better data, weak Step 8 scores send you back to Step 5–7, and live drift in Step 10 restarts retraining.)*

---

## 3. Stage-by-Stage Engineering Reference

### Phase A — Frame & Gather

#### Step 1: Problem Definition
Translate an ambiguous business request into a concrete technical specification before touching data or code:
- **Objectives & scope:** What exact decision improves? (e.g., flag fraudulent card charges before approval.)
- **ML framing:** Inputs $X$, target $Y$, paradigm (classification, regression, clustering, RL).
- **Success criteria:** Offline metric (e.g., Recall $\ge 0.90$ at Precision $\ge 0.30$) + latency/cost limits.

#### Step 2: Data Collection
Gather datasets directly aligned to the framed problem. Performance hinges on four properties:
- **Relevance:** Contains signals actually predictive of $Y$ (no target leakage from the future).
- **Quality:** Accurate labels, trustworthy sources, ethical & privacy-compliant collection.
- **Quantity:** Enough volume to cover variance and prevent overfitting.
- **Diversity:** Covers real-world edge cases, user segments, and operating environments.

---

### Phase B — Prepare & Understand

#### Step 3: Data Cleaning & Preprocessing
Raw data is messy, incomplete, and inconsistently formatted; feeding it directly degrades accuracy.
- **Data Cleaning:** Handle missing values (`NaN` imputation or drop), detect/resolve outliers, deduplicate, fix inconsistent types/units.
- **Data Preprocessing:** Standardize formats, encode categorical variables (one-hot/ordinal), and scale numeric features:

$$
\text{Standardization (Z-score): } z = \frac{x - \mu}{\sigma} \qquad\qquad \text{Min-Max Scaling: } x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}}
$$

Where $\mu, \sigma$ are the **training-set** mean and standard deviation (never computed across validation/test data!).

#### Step 4: Exploratory Data Analysis (EDA)
Use statistical summaries and visualizations to expose structure hidden in raw tables:
- Check distributions, skew, class imbalance, missingness patterns, duplicates, and anomalies.
- Measure feature–target and feature–feature relationships (e.g., Pearson correlation):

$$
r_{xy} = \frac{\text{Cov}(X, Y)}{\sigma_X \, \sigma_Y} \in [-1, 1]
$$

- **Why EDA matters:** It drives *informed* decisions for Step 5 (which transforms/features to build) and Step 6 (whether linear models can fit or non-linear models are needed).

#### Step 5: Feature Engineering & Selection
Transform cleaned fields into stronger predictive signals while pruning noise:
- **Feature Engineering:** Create domain-informed features (e.g., `debt_to_income = debt / income`, rolling averages, log transforms, interaction terms, cyclical time features).
- **Feature Selection:** Keep only the highest-impact subset (drop near-constant, redundant collinear, or leaky columns) to maximize generalization and reduce compute cost.

---

### Phase C — Model & Validate

#### Step 6: Model Selection
Match candidate algorithms to problem structure instead of jumping blindly to the trendiest model:
- Consider **problem complexity**, **data modality/size**, **interpretability requirements**, and **inference latency / scalability**.
- Experiment across a ladder: trivial baseline $\rightarrow$ interpretable linear model $\rightarrow$ tree ensemble (or neural net for unstructured data).

#### Step 7: Model Training
Expose the chosen model(s) to historical training data to iteratively optimize parameters $\theta$ by minimizing loss $J(\theta)$, while tracking validation performance to avoid memorizing noise.

#### Step 8: Model Evaluation & Tuning
Test rigorously on **unseen validation/test data** using metrics matched to the task:

$$
\text{Precision} = \frac{TP}{TP + FP}, \qquad \text{Recall} = \frac{TP}{TP + FN}, \qquad F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}
$$

- **Cross-Validation** reduces luck from a single split by averaging metric $M_k$ across $K$ folds:
  $$\text{CV}_K = \frac{1}{K} \sum_{k=1}^{K} M_k$$
- **Hyperparameter Tuning:** Adjust non-learned settings (e.g., regularization strength `C`, tree `max_depth`, learning rate) via Grid/Random Search on **CV/validation folds**—never tune directly against the final holdout test set.

---

### Phase D — Ship & Sustain

#### Step 9: Model Deployment
Turn the validated artifact into a live service integrated with real systems:
- Package **both preprocessing + model** together so serving matches training exactly (prevents training–serving skew).
- Expose via APIs (real-time REST/gRPC) or batch scoring pipelines.
- Enforce **scalability, security (auth/PII protection), versioning, and rollback** capability.

#### Step 10: Model Monitoring & Maintenance
Production is where static models slowly decay. Continuously track:
- **System health:** Latency, error rates, throughput, resource utilization, structured logs & alerts.
- **Data Drift:** Shift in input distribution $P(X)$ (e.g., user age/device mix changes).
- **Concept Drift:** Shift in input-to-output relationship $P(Y \mid X)$ (e.g., fraudsters invent new attack patterns).
- **Action:** Trigger retraining with fresh validated labels when metrics breach SLO thresholds.

---

## 4. Master 10-Stage Quick-Revision Table

| # | Step | Key Artifact / Deliverable | Classic Failure Trap |
|---|---|---|---|
| **01** | Problem Definition | Scope doc, $(X, Y)$, target metric & SLO | Building an accurate model that solves the wrong business problem |
| **02** | Data Collection | Raw versioned dataset | Biased, scarce, irrelevant, or unethically sourced data |
| **03** | Cleaning & Preprocessing | Leak-proof preprocessing pipeline | Fitting scalers/imputers before splitting train vs. test |
| **04** | EDA | Summary stats, plots, anomaly notes | Blindly training without spotting label bugs or 99:1 imbalance |
| **05** | Feature Eng. & Selection | Curated feature matrix / transform spec | Using future-leaking features or feeding noisy redundant columns |
| **06** | Model Selection | Ranked baseline benchmark table | Jumping straight to complex DL/ensembles without a simple baseline |
| **07** | Model Training | Fitted candidate model artifacts | Ignoring overfitting / underfitting curves |
| **08** | Evaluation & Tuning | CV score, tuned hyperparams, final test report | Tuning hyperparameters on the final held-out test set |
| **09** | Deployment | Versioned API or batch pipeline | Training–serving skew (mismatched preprocessing code) |
| **10** | Monitoring & Maintenance | Drift alerts, dashboards, retraining trigger | "Train once and forget" while live accuracy silently decays |

---

## 5. Worked Python Mini-Pipeline (Steps 3–8 in Practice)

```python
import numpy as np
import pandas as pd
from sklearn.compose import ColumnTransformer
from sklearn.impute import SimpleImputer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import f1_score
from sklearn.model_selection import GridSearchCV, train_test_split
from sklearn.pipeline import Pipeline, make_pipeline
from sklearn.preprocessing import OneHotEncoder, StandardScaler

# Step 2: Synthetic raw lending dataset (with missing values injected)
rng = np.random.default_rng(42)
n = 240
income = rng.normal(60_000, 18_000, n).clip(15_000, 150_000)
debt = rng.normal(18_000, 9_000, n).clip(0, 80_000)
channel = rng.choice(["web", "mobile", "branch"], n)
logit = 3.2 * (debt / income - 0.32) + 0.5 * (channel == "web") + rng.normal(0, 0.35, n)
default = (logit > 0).astype(int)

df = pd.DataFrame({"income": income, "debt": debt, "channel": channel})
df.loc[[3, 19, 44], "income"] = np.nan

# Step 4: Quick EDA snapshot
print(f"Missing income: {df['income'].isna().sum()} | Positive rate: {default.mean():.2f}")

# Step 5: Feature Engineering (domain ratio capturing repayment burden)
df["debt_to_income"] = df["debt"] / df["income"]

X_train, X_test, y_train, y_test = train_test_split(
    df, default, test_size=0.25, stratify=default, random_state=42
)

# Step 3: Leak-proof Cleaning & Preprocessing (imputing + scaling + encoding)
preprocess = ColumnTransformer([
    ("num", make_pipeline(SimpleImputer(strategy="median"), StandardScaler()),
     ["income", "debt", "debt_to_income"]),
    ("cat", OneHotEncoder(handle_unknown="ignore"), ["channel"]),
])

# Steps 6–7–8: Pipeline + CV Hyperparameter Tuning (test set stays untouched!)
pipe = Pipeline([("prep", preprocess), ("clf", LogisticRegression(random_state=42))])
grid = GridSearchCV(pipe, param_grid={"clf__C": [0.1, 1.0, 10.0]}, cv=5, scoring="f1")
grid.fit(X_train, y_train)

# Step 8 Final Unseen Evaluation
test_preds = grid.predict(X_test)
print(f"Best C: {grid.best_params_['clf__C']} | CV F1: {grid.best_score_:.3f} | Test F1: {f1_score(y_test, test_preds):.3f}")
```

Verified output:
```text
Missing income: 3 | Positive rate: 0.56
Best C: 1.0 | CV F1: 0.885 | Test F1: 0.866
```

*(Note: In Step 9 Deployment, you would serialize the entire `grid.best_estimator_` Pipeline—not just the bare classifier—so incoming production JSON goes through the exact same median imputer, scaler, and encoder before prediction. Step 10 monitors live feature distributions and F1/recall as delayed loan outcomes arrive.)*

---

## 6. Active Recall Check

<details>
<summary>1. What is the Machine Learning Lifecycle, and why isn't it just "train a model"?</summary>

It is a structured, **iterative 10-stage framework** covering problem framing, data acquisition/cleaning, EDA, feature engineering, model selection/training/evaluation, production deployment, and ongoing monitoring/retraining—because training is only one step inside building reliable, maintainable ML systems.

</details>

<details>
<summary>2. Why are Data Cleaning/Preprocessing (Step 3) and EDA (Step 4) both required before modeling?</summary>

- **Cleaning/Preprocessing (Step 3)** fixes raw defects (missing values, outliers, inconsistent scales/categories) that break or degrade algorithms.
- **EDA (Step 4)** uses stats and plots to uncover hidden patterns, class imbalance, skew, and correlations—guiding feature engineering and model choice.

</details>

<details>
<summary>3. Why shouldn't you tune hyperparameters (Step 8) directly on the final test set?</summary>

Repeatedly choosing settings that maximize test-set score **leaks information** from the test set into your model choice, making your reported metric overly optimistic rather than an honest estimate of unseen real-world performance. Tune via **validation / cross-validation** and touch the test set once at the end.

</details>

<details>
<summary>4. What two types of drift does Step 10 (Monitoring & Maintenance) watch for?</summary>

- **Data Drift:** the distribution of input features $P(X)$ shifts over time.
- **Concept Drift:** the true mapping $P(Y \mid X)$ changes (e.g., new fraud behavior or shifting customer preferences).

</details>

<details>
<summary>5. In Step 9 (Deployment), why should you deploy the preprocessing Pipeline together with the model?</summary>

To eliminate **training–serving skew**: guaranteeing live inference applies the exact same imputation values, scaling parameters $(\mu, \sigma)$, and categorical encodings learned during training.

</details>
