# Machine Learning Pipelines (Reusable Workflows & MLOps)

> **Source:** [GeeksforGeeks — What is Machine Learning Pipeline](https://www.geeksforgeeks.org/blogs/machine-learning-pipeline/)  
> **Roadmap Track:** Phase 4 — Classical ML and Data *(bridges to Phase 12: Production AI & MLOps)*  
> **Prev:** [06_ml_lifecycle.md](./06_ml_lifecycle.md) | **Module:** [01_foundations](./README.md)

---

## 1. Mental Model (TL;DR)

An **ML Pipeline** is a **single, automated, repeatable executable workflow** that chains data preprocessing, feature transformations, training, and prediction into one unit—removing manual glue code, preventing data leakage, and guaranteeing the exact same transformations run every time on new data.

**Distinguish the 3 related terms in one line:**
- **ML Lifecycle** ([06_ml_lifecycle.md](./06_ml_lifecycle.md)): the full 10-stage human + engineering process from problem framing to monitoring.
- **ML Pipeline** *(this note)*: an **automated code workflow** inside the lifecycle connecting ordered data/model steps.
- **MLOps**: the broader engineering practice operating **multiple ML pipelines** reliably in production (CI/CD, versioning, testing, monitoring, retraining, governance).

---

## 2. Mathematical Formulation (Composed Operators)

Formally, a pipeline is a **function composition** of stateful transformers $T_1, \dots, T_k$ followed by an estimator $m$:

$$
\hat{y} = \big(m_\theta \circ T_{k,\phi_k} \circ \cdots \circ T_{1,\phi_1}\big)(x)
$$

Where:
- $T_{j,\phi_j}$: preprocessing/feature transformer step $j$ parameterized by statistics $\phi_j$ learned **only from training data** (e.g., $\phi = (\mu_{\text{train}}, \sigma_{\text{train}})$ for `StandardScaler`)
- $m_\theta$: predictive estimator (e.g., `LinearRegression`, `LogisticRegression`, `RandomForest`) with learned parameters $\theta$
- $x \mapsto \hat{y}$: raw input flowing sequentially into a prediction

> **Plain-English translation:** Calling `.fit(X_train, y_train)` computes and freezes all $\phi_j$ and $\theta$ in strict sequence using only training data. Calling `.predict(X_new)` replays those **exact frozen transformations** on unseen data—eliminating both leakage and training–serving skew.

---

## 3. Six Core Steps for Building an ML Pipeline

```mermaid
flowchart LR
    S1["1. Data Collection & Preprocessing"] --> S2["2. Feature Engineering"]
    S2 --> S3["3. Data Splitting (Train / Val / Test)"]
    S3 --> S4["4. Model Selection & Training"]
    S4 --> S5["5. Evaluation & Optimization (CV / Search)"]
    S5 --> S6["6. Deployment (API / Batch Artifact)"]
    S5 -- "Tune Hyperparams" --> S4
```

| Step | What the Pipeline Automates | Key Engineering Detail |
|---|---|---|
| **1. Data Collection & Preprocessing** | Pulls from DBs/APIs/CSVs; cleans missing values/duplicates/errors; scales numerics; encodes categories | Keep stateful preprocessing (`Imputer`, `Scaler`, `Encoder`) inside the pipeline object |
| **2. Feature Engineering** | Selects informative features and constructs derived/transformed features | Encode domain transforms deterministically so train and serving match |
| **3. Data Splitting** | Divides dataset into train, validation, and held-out test splits | **Correction to common misconception:** see callout below |
| **4. Model Selection & Training** | Fits chosen algorithm (classification, regression, clustering, etc.) on training split | Benchmark simple baseline first; keep split seeds fixed for reproducibility |
| **5. Evaluation & Optimization** | Evaluates Accuracy/Precision/Recall/F1/RMSE; tunes hyperparameters via Grid/Random Search + Cross-Validation | Wrap the *entire* pipeline inside CV so preprocessing refits cleanly per fold |
| **6. Model Deployment** | Serializes fitted pipeline artifact and serves via FastAPI, Flask, or batch/cloud jobs | Deploy the **whole pipeline** (not just the bare model weights) |

> **Important Engineering Correction (Data Splitting on Imbalanced Data):**  
> The source blog suggests using *random sampling* for imbalanced datasets. In practice, plain random splitting can skew minority-class proportions or drop rare events from small validation folds. Always use **stratified splitting** (`train_test_split(..., stratify=y)` / `StratifiedKFold`) for imbalanced classification, and **chronological / walk-forward splits** for time-series data.

---

## 4. The Four Types of ML Pipelines

ML pipelines classify along **two orthogonal axes**: *purpose* (training vs. inference) and *latency/cadence* (batch vs. real-time):

```mermaid
flowchart TB
    subgraph AXIS1["By Purpose"]
        TP["Training Pipeline: Data -> Preprocess -> Train -> Evaluate -> Model Artifact"]
        IP["Inference Pipeline: New Data -> Preprocess (Frozen) -> Model -> Prediction"]
    end

    subgraph AXIS2["By Execution Mode / Latency"]
        BP["Batch Pipeline: Scheduled Group Data -> Preprocess -> Model -> Stored Output"]
        RP["Real-Time Pipeline: Live Event Stream -> Preprocess -> Model -> Instant Prediction"]
    end
```

| Pipeline Type | Axis | Input Cadence | Primary Output | Typical Use Case | Latency Profile |
|---|---|---|---|---|---|
| **Training Pipeline** | Purpose | Periodic / triggered by new data | Evaluated, versioned model + preprocessor artifact | Building a new model or retraining after drift | Minutes to hours (offline) |
| **Inference Pipeline** | Purpose | New unseen inputs post-deployment | Predictions (`y_hat` / probabilities) | Any deployed scoring service | Depends on Batch vs. Real-Time |
| **Batch Pipeline** | Mode | Scheduled chunks (hourly / nightly) | Bulk prediction table / report | Weekly churn lists, nightly demand forecasts, reporting | High throughput, seconds–hours |
| **Real-Time Pipeline** | Mode | Single events / continuous stream | Immediate decision or score | Card fraud detection, live recommendations, ad bidding | Low latency (milliseconds) |

---

## 5. Verified Python Implementation (`sklearn.pipeline.Pipeline`)

### Minimal Pipeline: Automatic Preprocessing + Training + Prediction

```python
import io
import joblib
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler

# 1. Training data (true pattern: y = 2x)
X_train = [[1], [2], [3], [4], [5]]
y_train = [2, 4, 6, 8, 10]

# 2. Compose preprocessing + estimator into ONE reusable pipeline
pipeline = Pipeline([
    ("scaler", StandardScaler()),
    ("model", LinearRegression()),
])

# 3. Fit fits scaler mean/std ONLY on X_train, then fits LinearRegression
pipeline.fit(X_train, y_train)
fitted_mean = pipeline.named_steps["scaler"].mean_[0]
fitted_std = pipeline.named_steps["scaler"].scale_[0]

# 4. Serialize & reload the ENTIRE pipeline artifact (Step 6 deployment pattern)
buffer = io.BytesIO()
joblib.dump(pipeline, buffer)
buffer.seek(0)
serving_pipeline = joblib.load(buffer)

# 5. Inference automatically reuses the frozen training scaler before predicting
pred = serving_pipeline.predict([[6]])[0]
print(f"Train scaler mean={fitted_mean:.2f}, std={fitted_std:.2f} | Pred(6)={pred:.1f}")
```

Verified output:
```text
Train scaler mean=3.00, std=1.41 | Pred(6)=12.0
```

**Why this matters:** Even though the unseen input is `[[6]]`, `serving_pipeline` transforms it using the **frozen** training mean (`3.00`) and std (`1.41`), never refitting on incoming data—making it safe for single-row real-time serving!

---

## 6. ML Pipeline vs. MLOps

| Aspect | ML Pipeline | MLOps |
|---|---|---|
| **Definition** | Automated workflow for building or executing an ML model | Broader engineering discipline managing ML systems end-to-end |
| **Focus** | Data prep, feature steps, training, evaluation, inference flow | CI/CD automation, deployment, monitoring, versioning, testing, retraining, governance |
| **Purpose** | Standardizes and automates *how* an individual ML workflow runs | Ensures ML systems stay reliable, auditable, and healthy in production |
| **Scope** | Single workflow (e.g., training DAG or real-time scoring pipeline) | Entire organizational ML development + operations lifecycle |
| **Relationship** | A **building block** inside MLOps | Orchestrates **multiple** ML pipelines (training, batch, real-time, eval) |

### Common Pitfalls
- **Trap:** Saving only the trained model (`model.pkl`) and re-implementing scaling/encoding separately inside the FastAPI server. **Fix:** Serialize and serve the full `Pipeline` (or shared feature store transform).
- **Trap:** Running `scaler.fit_transform(X)` before cross-validation or `train_test_split`. **Fix:** Put `StandardScaler` inside `Pipeline` so CV refits the scaler cleanly per fold.
- **Trap:** Using a real-time pipeline for a nightly report. **Fix:** Default to **batch pipelines** whenever predictions do not require millisecond responses—they are simpler, cheaper, and easier to backfill.

---

## 7. Active Recall Check

<details>
<summary>1. What exact problem does wrapping StandardScaler + LinearRegression inside sklearn Pipeline solve?</summary>

It guarantees **(1) zero leakage** (training statistics are computed only during `.fit(X_train)` and refit cleanly per CV fold), **(2) zero training–serving skew** (inference automatically reuses the exact frozen preprocessing parameters), and **(3) repeatability** (one artifact runs end-to-end with new data).

</details>

<details>
<summary>2. Compare Batch vs. Real-Time pipelines and give one real-world example of each.</summary>

- **Batch Pipeline:** processes grouped records on a schedule (e.g., nightly reports or weekly churn scores); prioritizes throughput over latency.
- **Real-Time Pipeline:** scores events continuously as they arrive with millisecond latency (e.g., credit-card fraud detection).

</details>

<details>
<summary>3. Why is stratified splitting preferred over plain random splitting on imbalanced datasets?</summary>

Plain random splitting can accidentally skew minority-class ratios or leave too few rare examples in a validation/test fold. **Stratified sampling** preserves the exact class distribution across every split (and **chronological splits** should be used for time-series data).

</details>

<details>
<summary>4. How does an ML Pipeline differ from MLOps?</summary>

An **ML Pipeline** is the specific executable workflow (preprocessing → training → evaluation or inference). **MLOps** is the broader operational umbrella governing *many* pipelines with versioning, CI/CD testing, deployment, drift monitoring, retraining triggers, and governance.

</details>
