# How Machines Learn from Data (The ML Pipeline)

> **Source:** [GeeksforGeeks — Introduction to Machine Learning](https://www.geeksforgeeks.org/machine-learning/introduction-machine-learning/)  
> **Roadmap Track:** Phase 4 — Classical ML and Data  
> **Prev:** [01_paradigm_and_need.md](./01_paradigm_and_need.md) | **Next:** [03_learning_paradigms.md](./03_learning_paradigms.md)

---

## 1. Mental Model (TL;DR)

Machines learn from data through a **5-stage closed loop**: **Data -> Algorithm -> Training -> Prediction -> Evaluation**. Training only fits patterns on seen examples; the actual test of intelligence is **generalization**—how accurately the trained model predicts on **unseen data**—and continuous improvement comes from feeding new data back into the loop.

**If you only remember 3 things:**
1. **Data quality is the ceiling:** noisy, biased, or irrelevant data produces broken models (*Garbage In, Garbage Out*).
2. **Training is numerical optimization:** an algorithm repeatedly adjusts weights $\theta$ via gradients to shrink prediction error.
3. **Never judge a model on training data:** always split data before preprocessing/training and score on a held-out test set.

---

## 2. End-to-End Architecture & The 5 Stages

The GeeksforGeeks overview captures ML as `Input Raw Data -> Model Training (Interpretation -> Algorithm -> Processing) -> Output`. In engineering practice, this separates cleanly into an **offline training pipeline** and an **online inference path**, connected by **unseen evaluation & feedback**:

```mermaid
flowchart LR
    subgraph S1["1. Data & Splitting"]
        RAW["Raw Data (Text, Images, Tables)"] --> PREP["Clean, Interpret & Feature Prep"]
        PREP --> TR["Train Set (Fit Parameters)"]
        PREP --> TE["Unseen Test Set (Holdout)"]
    end

    subgraph S2["2-3. Algorithm & Model Training"]
        TR --> ALG["Select Algorithm (Classif. / Regr. / Clust.)"]
        ALG --> OPT["Iterative Training (Optimize Loss)"]
        OPT --> MOD["Trained Model f_hat"]
    end

    subgraph S3["4-5. Prediction & Evaluation"]
        TE --> INF["4. Predict on Unseen Data"]
        MOD --> INF
        INF --> EV["5. Evaluate Generalization Metrics"]
        EV -- "New Data / Drift Feedback Loop" --> RAW
    end
```

### Stage-by-Stage Breakdown

| Stage | Core Action | Key Engineering Question | Failure if Done Poorly |
|---|---|---|---|
| **1. Data** | Collect & prepare text, images, or tabular features | Is the data clean, relevant, diverse, and representative of production? | Garbage-in, garbage-out; biased predictions |
| **2. Algorithm** | Choose hypothesis family based on task (classification, regression, clustering) | Does the model inductive bias fit the data shape & size? | Underfitting (too simple) or overfitting (too complex) |
| **3. Training** | Estimate parameters $\hat{\theta}$ from training examples | Does the optimizer converge smoothly without leaking validation/test info? | Poor fit or overly optimistic memorized weights |
| **4. Prediction** | Apply trained model $\hat{f}(x_{\text{new}})$ to unseen inputs | Are inference inputs preprocessed identically to training inputs? | Training-serving skew (silent accuracy collapse) |
| **5. Evaluation** | Measure performance on held-out unseen data + monitor over time | Does the model generalize beyond the training set? | Deploying a model that fails on real users |

---

## 3. Mathematical Mechanics of "Training"

How does a model actually "learn patterns"? Consider the simplest regression model predicting a continuous output $\hat{y}_i = w x_i$ (bias $b = 0$ for clarity).

1. **Cost Function (Mean Squared Error):**

$$
J(w) = \frac{1}{N} \sum_{i=1}^{N} (w x_i - y_i)^2
$$

2. **Gradient (Slope of Error w.r.t. Weight $w$):**

$$
\frac{dJ}{dw} = \frac{2}{N} \sum_{i=1}^{N} (w x_i - y_i)\, x_i
$$

3. **Gradient Descent Update Rule:**

$$
w_{t+1} = w_t - \eta \, \frac{dJ}{dw}\Big|_{w=w_t}
$$

Where:
- $w_t$: parameter value at training iteration $t$
- $\eta$: **learning rate** (step size controlling how aggressively weights change)
- $\frac{dJ}{dw}$: direction in which error increases; subtracting it steps **downhill** toward minimum loss

> **Plain-English translation:** On each pass, the model makes predictions, measures how wrong it was, computes which direction reduces the error fastest, and nudges its weights slightly in that direction.

### Hand-Worked Numerical Trace

Suppose our dataset follows $y = 2x$ with two points: $(x_1=1, y_1=2)$ and $(x_2=2, y_2=4)$. Initialize $w_0 = 0.5$ and learning rate $\eta = 0.1$:

| Step $t$ | Current $w_t$ | Predictions $\hat{y} = [w_t(1),\, w_t(2)]$ | Loss $J(w_t)$ | Gradient $\frac{dJ}{dw}$ | Next $w_{t+1} = w_t - 0.1 \cdot \text{grad}$ |
|---|---|---|---|---|---|
| `0` | `0.5000` | `[0.50, 1.00]` | `5.6250` | `-7.5000` | `0.5 - 0.1(-7.5) = 1.2500` |
| `1` | `1.2500` | `[1.25, 2.50]` | `1.4062` | `-3.7500` | `1.25 - 0.1(-3.75) = 1.6250` |
| `2` | `1.6250` | `[1.625, 3.25]` | `0.3516` | `-1.8750` | `1.625 - 0.1(-1.875) = 1.8125` |
| `3` | `1.8125` | `[1.8125, 3.625]` | `0.0879` | `-0.9375` | `1.8125 - 0.1(-0.9375) = 1.9063` |

Notice how $J(w)$ drops from `5.625` $\rightarrow$ `0.088` in 4 steps as $w_t$ converges smoothly toward the true pattern $w^* = 2.0$.

---

## 4. Python Implementation (All 5 Stages Mapped)

```python
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

# 1. Data: load features X and labels y, then isolate an unseen test split
X, y = make_classification(
    n_samples=300, n_features=4, n_informative=3, n_redundant=0, random_state=42
)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)

# 2. Algorithm: wrap preprocessing + classifier in a leak-proof Pipeline
model = make_pipeline(StandardScaler(), LogisticRegression(random_state=42))

# 3. Training: fit scaler statistics and classifier weights ONLY on X_train
model.fit(X_train, y_train)

# 4. Prediction: infer labels on held-out unseen samples
test_preds = model.predict(X_test)
new_sample_pred = model.predict(X_test[:1])[0]

# 5. Evaluation: compare training fit vs. unseen generalization
train_acc = accuracy_score(y_train, model.predict(X_train))
test_acc = accuracy_score(y_test, test_preds)
print(f"Train Acc: {train_acc:.3f} | Unseen Test Acc: {test_acc:.3f} | Sample pred: {new_sample_pred}")
```

Verified output:
```text
Train Acc: 0.842 | Unseen Test Acc: 0.883 | Sample pred: 0
```

---

## 5. Generalization Split Rules & Common Traps

```text
Full Dataset (100%)
├── Training Set (60–80%)    ──► Fit model weights θ
├── Validation Set (10–20%)  ──► Tune hyperparameters & pick model family
└── Test Set (10–20%)        ──► Touch ONCE at the end to measure unseen accuracy
```

- **Trap (Data Leakage):** Fitting `StandardScaler().fit(X)` on the *entire* dataset before `train_test_split`. **Fix:** Always fit scalers, encoders, and imputers inside a `Pipeline` so statistics come strictly from `X_train`.
- **Trap (Static One-Shot Model):** Assuming a model trained once stays accurate forever. **Fix:** Real-world distributions shift; monitor unseen predictions and feed new labeled data back into retraining cycles.

---

## 6. Active Recall Check

<details>
<summary>1. Why must evaluation happen on unseen data rather than the training dataset?</summary>

A sufficiently complex model can memorize training examples (including random noise) and score near 100% on training data while failing completely on new inputs. Unseen test data measures **generalization**, which is the actual goal of ML.

</details>

<details>
<summary>2. How do ML models improve their accuracy over time after deployment?</summary>

Not by magically rewriting themselves in isolation—they improve through **feedback loops** where new real-world inputs and outcomes are collected, cleaned, and used to retrain/adjust model parameters on updated distributions.

</details>

<details>
<summary>3. Why did we wrap StandardScaler and LogisticRegression in make_pipeline(...)?</summary>

To prevent **data leakage** and guarantee identical preprocessing at both training and inference time: `StandardScaler` learns mean/variance solely from `X_train` during `.fit()`, and applies those exact saved statistics to `X_test` during `.predict()`.

</details>
