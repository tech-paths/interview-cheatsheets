# Supervised vs Unsupervised vs Reinforcement Learning

> The three fundamental paradigms of machine learning — what they are, how they differ, and which real-world problems each one solves.
> **Topic:** AI / ML · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/ml-learning-types)**

## The Three Paradigms

All of machine learning falls into three categories based on **how the model learns**:


```mermaid
graph TD
    ML[Machine Learning] --> SL[Supervised Learning
Labeled data]
    ML --> UL[Unsupervised Learning
No labels]
    ML --> RL[Reinforcement Learning
Rewards and penalties]
    SL --> S1[Classification]
    SL --> S2[Regression]
    UL --> U1[Clustering]
    UL --> U2[Dimensionality Reduction]
    RL --> R1[Game playing]
    RL --> R2[Robotics]
    RL --> R3[Recommendation]
    style ML fill:#6366f1,color:#fff
    style SL fill:#3b82f6,color:#fff
    style UL fill:#10b981,color:#fff
    style RL fill:#f59e0b,color:#fff
```


---

## Supervised Learning

**Definition:** The model learns from **labeled examples** — input/output pairs where the correct answer is provided.

```
Training data:
Email: "Win a free iPhone!" → Label: SPAM
Email: "Meeting at 3pm"    → Label: NOT SPAM
Email: "Claim your prize"  → Label: SPAM

Model learns: what patterns predict spam
```

### Two types

**Classification** — predict a category
```python
# Is this email spam? (yes/no)
# Is this tumor malignant? (yes/no)
# Which digit is this? (0-9)
model.predict(email) → "spam"
```

**Regression** — predict a number
```python
# What will this house sell for?
# What will the stock price be tomorrow?
model.predict(house_features) → 450000
```

### Real-world examples
- Email spam detection
- Medical diagnosis
- Credit scoring
- Image classification
- Price prediction

### The catch
You need **labeled data** — someone has to manually label thousands of examples. This is expensive and time-consuming.

---

## Unsupervised Learning

**Definition:** The model finds patterns in data **without labels**. No correct answers provided.

```
Training data:
Customer 1: [age=25, purchases=10, avg_spend=50]
Customer 2: [age=45, purchases=2,  avg_spend=500]
Customer 3: [age=26, purchases=8,  avg_spend=45]
...

Model discovers: there are 3 natural customer groups
```

### Two main types

**Clustering** — group similar items
```python
from sklearn.cluster import KMeans

# Group customers by behavior
kmeans = KMeans(n_clusters=3)
kmeans.fit(customer_data)
# Discovers: budget shoppers, premium buyers, occasional buyers
```

**Dimensionality Reduction** — compress data while preserving structure
```python
from sklearn.decomposition import PCA

# Reduce 100 features to 2 for visualization
pca = PCA(n_components=2)
reduced = pca.fit_transform(data)
```


```mermaid
graph LR
    subgraph Before[Before Clustering]
        P1[.] 
        P2[.]
        P3[.]
        P4[.]
        P5[.]
        P6[.]
    end
    subgraph After[After Clustering]
        G1[Group A]
        G2[Group B]
        G3[Group C]
    end
    style G1 fill:#3b82f6,color:#fff
    style G2 fill:#10b981,color:#fff
    style G3 fill:#f59e0b,color:#fff
```


### Real-world examples
- Customer segmentation
- Anomaly detection (fraud, network intrusion)
- Topic modeling in documents
- Recommendation systems (find similar users)
- Data compression

---

## Reinforcement Learning

**Definition:** An agent learns by **taking actions** in an environment and receiving rewards or penalties.

```
Agent: AI player
Environment: Chess board
Action: Move a piece
Reward: +1 for winning, -1 for losing, 0 otherwise

Agent learns: which moves lead to winning
```


```mermaid
flowchart LR
    Agent -->|Action| Environment
    Environment -->|State| Agent
    Environment -->|Reward| Agent
    Agent -->|Updates policy| Agent
    style Agent fill:#6366f1,color:#fff
    style Environment fill:#10b981,color:#fff
```


### The exploration vs exploitation dilemma
- **Exploit** — do what you know works (get safe rewards)
- **Explore** — try new things that might work better (risk lower rewards)

Too much exploitation → stuck in local optimum
Too much exploration → never converges

### Real-world examples
- Game playing (AlphaGo, OpenAI Five)
- Robot locomotion
- RLHF — training ChatGPT to be helpful (human feedback as reward)
- Ad bidding optimization
- Autonomous vehicles

---

## Comparison

| | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Data needed | Labeled pairs | Unlabeled data | Environment to interact with |
| Goal | Predict output | Find structure | Maximize reward |
| Feedback | Immediate (labels) | None | Delayed (reward) |
| Difficulty | Medium | Medium | Hard |
| Examples | Spam filter, diagnosis | Clustering, anomaly | Games, robotics, RLHF |

---

## Self-Supervised Learning — The Fourth Paradigm

Modern LLMs use a fourth approach: **self-supervised learning**.

The model creates its own labels from unlabeled data:

```
Text: "The cat sat on the ___"
Task: Predict the missing word → "mat"

No human labels needed — the text itself provides supervision
```

This is how GPT, BERT, and all modern LLMs are trained. It scales to internet-scale data without expensive labeling.

---

## Key Takeaway

- **Supervised** — labeled data, predict output (classification/regression)
- **Unsupervised** — no labels, find hidden structure (clustering/compression)
- **Reinforcement** — learn by trial and error with rewards
- **Self-supervised** — create labels from data itself (how LLMs are trained)
- Most production ML is supervised — it's the most reliable when you have labeled data

---

📌 **Full visual guide & structured path:** [TechPaths — Supervised vs Unsupervised vs Reinforcement Learning](https://www.techpaths.dev/blog/ml-learning-types) · [Browse Learning Paths](https://www.techpaths.dev/learn)
