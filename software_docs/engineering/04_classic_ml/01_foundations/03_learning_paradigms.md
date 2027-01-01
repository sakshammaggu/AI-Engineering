# Types of Machine Learning (Core Learning Paradigms)

> **Source:** [GeeksforGeeks — Introduction to Machine Learning](https://www.geeksforgeeks.org/machine-learning/introduction-machine-learning/)  
> **Roadmap Track:** Phase 4 — Classical ML and Data  
> **Prev:** [02_learning_workflow_pipeline.md](./02_learning_workflow_pipeline.md) | **Next:** [04_applications_and_challenges.md](./04_applications_and_challenges.md)

---

## 1. Mental Model (TL;DR)

Machine Learning divides into **three foundational paradigms** defined entirely by **what feedback signal the learner receives**:
- **Supervised Learning:** learns input-to-output mappings from **labeled examples** $(x_i, y_i)$.
- **Unsupervised Learning:** discovers hidden structure or groupings in **unlabeled data** $\{x_i\}$.
- **Reinforcement Learning:** learns sequential action policies via **trial-and-error rewards/penalties** from an environment.

**If you only remember 3 things:**
1. Have $(x, y)$ pairs? It is **Supervised** (**Classification** for categories, **Regression** for continuous numbers).
2. Have only $x$ with no ground truth $y$? It is **Unsupervised** (e.g., **Clustering** customers into segments).
3. Have an agent taking actions over time and receiving delayed scalar rewards? It is **Reinforcement Learning**.

---

## 2. Paradigm Taxonomy & Master Comparison

```mermaid
flowchart TD
    ML["Machine Learning Paradigms"] --> SUP["Supervised Learning (Labeled: X, y)"]
    ML --> UNSUP["Unsupervised Learning (Unlabeled: X only)"]
    ML --> RL["Reinforcement Learning (State, Action, Reward)"]

    SUP --> CLS["Classification (Discrete Labels)"]
    SUP --> REG["Regression (Continuous Values)"]
    UNSUP --> CLU["Clustering (Group Similar Points)"]
    UNSUP --> DIM["Dim. Reduction & Anomaly Detection"]
    RL --> POL["Policy / Value Learning (Trial & Error)"]
```

| Paradigm | Training Signal | Primary Goal | Common Sub-Tasks | Canonical Examples |
|---|---|---|---|---|
| **Supervised Learning** | Labeled pairs $(x_i, y_i)$ | Predict $y$ accurately for new $x$ | Classification, Regression | Spam detection, animal recognition (Camel/Elephant/Cow), house price prediction |
| **Unsupervised Learning** | Unlabeled vectors $\{x_i\}$ | Discover latent groups, structure, or outliers | Clustering, Dim. Reduction, Anomaly Detection | Customer segmentation by purchasing behavior, compressing features |
| **Reinforcement Learning** | Environment states $s_t$, actions $a_t$, rewards $r_{t+1}$ | Learn policy $\pi(a \mid s)$ maximizing long-term reward | Control, Sequential Decision Making | Game AI, robotics navigation, autonomous driving policies |
| *Semi-Supervised (Bridge)* | Small labeled set + large unlabeled pool | Leverage cheap unlabeled data to sharpen decision boundaries | Hybrid classification / pseudo-labeling | Medical scans where expert labeling is costly |

---

## 3. Deep Dive: Math, Mechanics & Examples

### 3.1 Supervised Learning (Labeled Data)

Given $\mathcal{D} = \{(x_i, y_i)\}_{i=1}^{N}$, learn $f_\theta(x) \approx y$. Splits into two primary tasks based on the target type $y$:

#### A. Classification ($y \in \{0, 1, \dots, K-1\}$)
Predicts which **discrete category** an input belongs to (e.g., *Spam vs. Not Spam*, *Fraud vs. Legit*, *Elephant vs. Camel vs. Cow*). For binary classification outputting probability $\hat{p}_i = P(y_i = 1 \mid x_i)$, models minimize **Binary Cross-Entropy (Log Loss)**:

$$
\mathcal{L}_{\text{BCE}} = -\frac{1}{N} \sum_{i=1}^{N} \Big[ y_i \log(\hat{p}_i) + (1 - y_i)\log(1 - \hat{p}_i) \Big]
$$

> **Plain-English translation:** Penalizes confident wrong predictions heavily (if $y_i=1$ and $\hat{p}_i \to 0$, $-\log(\hat{p}_i) \to \infty$).

#### B. Regression ($y \in \mathbb{R}$)
Predicts a **continuous numeric quantity** (e.g., house price from historical sales data, traffic volume, product demand). Models typically minimize **Mean Squared Error (MSE)**:

$$
\mathcal{L}_{\text{MSE}} = \frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{y}_i)^2
$$

> **Plain-English translation:** Measures average squared distance between predicted numbers and true numbers, punishing large misses quadratically.

---

### 3.2 Unsupervised Learning (Unlabeled Data)

Given only $\mathcal{D} = \{x_i\}_{i=1}^{N}$ with **no target labels $y_i$**, the algorithm uncovers intrinsic patterns.

#### Clustering (e.g., Customer Segmentation)
Partition $N$ points into $K$ clusters $\{C_1, \dots, C_K\}$ such that points inside each cluster are close together. **K-Means** minimizes within-cluster sum of squared distances to cluster centroids $\mu_k$:

$$
\min_{\{C_k,\, \mu_k\}} \sum_{k=1}^{K} \sum_{x_i \in C_k} \|x_i - \mu_k\|_2^2
$$

Where:
- $C_k$: set of data points assigned to cluster $k$
- $\mu_k$: mean centroid vector of cluster $k$
- $\|x_i - \mu_k\|_2^2$: squared Euclidean distance from point $x_i$ to its assigned centroid

> **Plain-English translation:** Group unlabeled users/items so members inside a group look as similar to their group center as possible (e.g., grouping shoppers into budget browsers, frequent bulk buyers, and luxury buyers without predefined labels).

- **Related Unsupervised Families:** *Dimensionality Reduction* (compress high-dimensional features into fewer informative axes, e.g., PCA) and *Anomaly Detection* (flag rare samples far from normal dense clusters).

---

### 3.3 Reinforcement Learning (Trial-and-Error Feedback)

Instead of static datasets, an **Agent** interacts sequentially with an **Environment**:

```mermaid
flowchart LR
    AG["Agent (Policy pi)"] -- "Action a_t" --> ENV["Environment"]
    ENV -- "Next State s_t+1 & Reward r_t+1" --> AG
```

At step $t$, the agent observes state $s_t$, takes action $a_t \sim \pi(a \mid s_t)$, transitions to $s_{t+1}$, and receives scalar reward $r_{t+1}$ (positive reward or negative penalty). Its objective is maximizing **Expected Cumulative Discounted Return** $G_t$:

$$
G_t = \sum_{k=0}^{\infty} \gamma^k R_{t+k+1}, \qquad 0 \le \gamma < 1
$$

Where:
- $R_{t+k+1}$: reward received $k+1$ steps into the future
- $\gamma$: **discount factor** ($\gamma \approx 0$ is short-sighted; $\gamma \to 1$ values long-term consequences)
- $\pi(a \mid s)$: **policy** mapping states to action probabilities

> **Plain-English translation:** Learn which action to take in any situation by trying actions, observing rewards/penalties, and optimizing for long-term payoff rather than just instant gratification.

---

## 4. Code Intuition: API & Loop Signatures

Comparing how each paradigm looks in code makes the structural difference unmistakable:

```python
import numpy as np
from sklearn.cluster import KMeans
from sklearn.linear_model import LogisticRegression

# 1. SUPERVISED: requires BOTH features X and ground-truth labels y
X_sup = np.array([[0.1, 1.0], [0.9, 8.0], [0.2, 0.5], [0.8, 7.5]])
y_sup = np.array([0, 1, 0, 1])  # 0 = ham, 1 = spam
clf = LogisticRegression().fit(X_sup, y_sup)
print("Supervised prediction:", clf.predict([[0.85, 7.8]])[0])

# 2. UNSUPERVISED: takes ONLY features X (no y labels exist!)
customers = np.array([
    [15, 20], [18, 22], [16, 19],   # low spenders
    [50, 52], [48, 49], [53, 51],   # mid spenders
    [85, 88], [82, 90], [88, 84],   # high spenders
])
kmeans = KMeans(n_clusters=3, n_init="auto", random_state=42).fit(customers)
print("Unsupervised clusters:", kmeans.labels_)
print("Discovered centers:\n", np.round(kmeans.cluster_centers_, 1))
```

Verified output:
```text
Supervised prediction: 1
Unsupervised clusters: [2 2 2 0 0 0 1 1 1]
Discovered centers:
 [[50.3 50.7]
 [85.  87.3]
 [16.3 20.3]]
```

And conceptually for **Reinforcement Learning** (unlike static `.fit(X, y)` or `.fit(X)`):

```python
# 3. REINFORCEMENT LEARNING: interactive trial-and-error loop (conceptual)
state = env.reset()
for step in range(max_steps):
    action = agent.select_action(state)               # explore or exploit policy
    next_state, reward, done = env.step(action)       # environment gives feedback
    agent.update_policy(state, action, reward, next_state)
    state = next_state
```

---

## 5. Common Traps & Rules of Thumb

- **Trap:** Framing an unlabeled clustering problem as classification when you don't actually have labels—or conversely, forcing clustering when you *do* have clear target labels. **Fix:** Always ask first: *"Do I have ground-truth $y$ targets, or am I trying to discover unknown groupings?"*
- **Trap:** Ignoring feature scaling in distance-based unsupervised algorithms like K-Means. **Fix:** Features on larger scales (e.g., annual income in thousands vs. age in tens) dominate Euclidean distance $\|x_i - \mu_k\|_2^2$ unless standardized first.
- **Trap:** Using Reinforcement Learning where simple supervised prediction works. **Fix:** RL is sample-inefficient and harder to stabilize; reserve it for sequential control/feedback tasks where actions alter future states.

---

## 6. Active Recall Check

<details>
<summary>1. Classify each scenario as Classification, Regression, Clustering, or Reinforcement Learning: (a) predicting house price from historical sales, (b) grouping shoppers without labels, (c) tagging spam emails, (d) training a robot to walk using balance rewards.</summary>

- (a) House price (continuous number from labeled sales) $\rightarrow$ **Supervised Regression**
- (b) Grouping shoppers without predefined labels $\rightarrow$ **Unsupervised Clustering**
- (c) Spam vs. not-spam (discrete categories from labeled emails) $\rightarrow$ **Supervised Classification**
- (d) Robot learning through trial-and-error rewards/penalties $\rightarrow$ **Reinforcement Learning**

</details>

<details>
<summary>2. What is the fundamental difference in training data between Supervised and Unsupervised learning?</summary>

Supervised learning trains on **labeled pairs $(x_i, y_i)$** where each input has a known target answer, whereas unsupervised learning trains solely on **unlabeled inputs $\{x_i\}$** to uncover hidden structure or groupings.

</details>

<details>
<summary>3. In Reinforcement Learning, why do we multiply future rewards by $\gamma^k$?</summary>

Because $0 \le \gamma < 1$ ensures the infinite sum stays finite, accounts for uncertainty in distant future outcomes, and lets engineers tune how much the agent prioritizes immediate rewards vs. long-term payoff.

</details>
