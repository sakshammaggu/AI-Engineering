# Canonical Revision Note Template

Use this structure when authoring notes inside `software_docs/engineering/`.
Omit sections only when genuinely inapplicable (for example, pure conceptual
comparisons without numeric code), never out of haste.

---

```markdown
# <Topic Title>

> **Source:** [<Source Name>](<url-or-path>)  
> **Roadmap Track:** Phase <N> — <Phase Name>  
> **Last Distilled:** YYYY-MM-DD

---

## 1. Mental Model (TL;DR)

<!-- 2-4 crisp sentences capturing the core idea so a quick scan refreshes everything. -->
<!-- Optional: 3-bullet "If you only remember 3 things" block. -->

---

## 2. Core Concepts & Mathematical Formulation

<!-- Break down the concept logically. Put intuition first, then formalize. -->

### <Sub-concept A>
- **What it is:** ...
- **Why it matters:** ...

**Mathematical Formulation:**

$$
\text{Equation here}
$$

Where:
- $x$: meaning and dimensions/domain
- $\theta$: meaning

> **Plain-English translation:** What the equation actually *does* operationally.

---

## 3. Architecture & Visual Flows

<!-- Use Mermaid diagrams (flowchart, sequenceDiagram, stateDiagram-v2, xychart-beta). -->
<!-- Always quote labels that include parentheses, brackets, slashes, or colons: -->
<!-- e.g. A["Step 1: Fit model (ERM)"] -->

```mermaid
flowchart LR
    A["Input"] --> B["Process"] --> C["Output"]
```

---

## 4. Worked Example & Code Implementation

### Concrete Walkthrough
<!-- Walk through 1 concrete scenario with real numbers or clear domain data. -->

### Python Implementation
<!-- Minimal, self-contained, idiomatic Python. Map comments directly to theory steps. -->

```python
# 1. Data ...
# 2. Model ...
# 3. Fit / Predict / Evaluate ...
```

---

## 5. Comparisons, Trade-offs & Pitfalls

| Dimension / Variant | Option A | Option B | Engineering Rule of Thumb |
|---|---|---|---|
| ... | ... | ... | ... |

### Common Traps & Failure Modes
- **Trap:** ... **Fix:** ...

---

## 6. Active Recall Check

<details>
<summary>1. Quick conceptual / edge-case question?</summary>

Concise, crisp answer explaining *why*.

</details>
```

---

## Formatting Rules

1. **Equations**: Use `$...$` inline for multi-term expressions and `$$...$$` on
   dedicated lines for primary equations. Use Unicode (`→`, `≤`, `≥`) or plain
   text for simple inline arrows/comparisons.
2. **Mermaid Safety**:
   - Quote every label with punctuation or parentheses: `N["Loss L(y_hat, y)"]`.
   - Avoid HTML tags (`<br>`, `<b>`) inside Mermaid labels.
   - Keep node text short (2–6 words) so diagrams stay readable on laptop screens.
3. **Code Samples**:
   - Prefer runnable standard-library or core stack (`numpy`, `pandas`,
     `scikit-learn`, `torch`) snippets over pseudocode whenever practical.
   - Test snippets before committing notes when packages exist locally.
4. **Bold Scannability**: Bold the leading phrase of bullet points (`- **Bias:** ...`)
   so eyes lock onto key anchors during revision.
