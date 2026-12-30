# What is a Neural Network?

> Neural networks are the engine behind modern AI. Here's how they actually work — from a single neuron to deep networks that power GPT.
> **Topic:** AI / ML · **Read time:** 7 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/neural-networks)**

## The Biological Inspiration

A neural network is loosely inspired by the human brain. The brain has ~86 billion neurons connected by synapses. When a neuron receives enough signal, it fires and passes the signal forward.

Artificial neural networks mimic this with **mathematical neurons** connected in layers.

---

## A Single Neuron


```mermaid
graph LR
    X1[Input 1 - x1] -->|weight w1| N((Neuron))
    X2[Input 2 - x2] -->|weight w2| N
    X3[Input 3 - x3] -->|weight w3| N
    N -->|activation function| O[Output]
    B[Bias] --> N
    style N fill:#6366f1,color:#fff
    style O fill:#10b981,color:#fff
```


A neuron:
1. Takes multiple inputs
2. Multiplies each by a **weight** (how important is this input?)
3. Adds a **bias** (shifts the output)
4. Passes through an **activation function** (adds non-linearity)

```python
def neuron(inputs, weights, bias):
    # Weighted sum
    z = sum(x * w for x, w in zip(inputs, weights)) + bias
    # Activation function (ReLU)
    return max(0, z)
```

---

## Activation Functions

Activation functions add non-linearity — without them, a neural network is just linear regression no matter how many layers you add.

| Function | Formula | Use case |
|---|---|---|
| ReLU | max(0, x) | Hidden layers (most common) |
| Sigmoid | 1/(1+e⁻ˣ) | Binary classification output |
| Softmax | eˣⁱ/Σeˣ | Multi-class output |
| Tanh | (eˣ-e⁻ˣ)/(eˣ+e⁻ˣ) | RNNs, some hidden layers |

---

## A Full Neural Network


```mermaid
graph LR
    subgraph Input[Input Layer]
        I1[x1]
        I2[x2]
        I3[x3]
    end
    subgraph Hidden1[Hidden Layer 1]
        H1[n1]
        H2[n2]
        H3[n3]
        H4[n4]
    end
    subgraph Hidden2[Hidden Layer 2]
        H5[n5]
        H6[n6]
        H7[n7]
    end
    subgraph Output[Output Layer]
        O1[cat]
        O2[dog]
    end
    I1 & I2 & I3 --> H1 & H2 & H3 & H4
    H1 & H2 & H3 & H4 --> H5 & H6 & H7
    H5 & H6 & H7 --> O1 & O2
    style Input fill:#dbeafe
    style Hidden1 fill:#ede9fe
    style Hidden2 fill:#ede9fe
    style Output fill:#d1fae5
```


- **Input layer** — raw data (pixels, numbers, tokens)
- **Hidden layers** — learn intermediate representations
- **Output layer** — final prediction

The "deep" in deep learning refers to having many hidden layers.

---

## How Training Works

### Forward Pass
Data flows through the network, producing a prediction.

```python
# Simplified forward pass
def forward(x, weights):
    h1 = relu(x @ weights[0])   # hidden layer 1
    h2 = relu(h1 @ weights[1])  # hidden layer 2
    output = softmax(h2 @ weights[2])  # output
    return output
```

### Loss Function
Measures how wrong the prediction is.

```python
# Cross-entropy loss for classification
loss = -sum(y_true * log(y_pred))
# If predicted "cat" with 90% confidence and it IS a cat → low loss
# If predicted "cat" with 90% confidence and it's a dog → high loss
```

### Backpropagation
Calculate how much each weight contributed to the error, then adjust.


```mermaid
flowchart LR
    Input --> Forward[Forward Pass — get prediction]
    Forward --> Loss[Calculate Loss — how wrong?]
    Loss --> Backward[Backpropagation — calculate gradients]
    Backward --> Update[Update Weights — gradient descent]
    Update --> Input
    style Loss fill:#ef4444,color:#fff
    style Update fill:#10b981,color:#fff
```


```java
// Gradient descent weight update pseudo-code
weight = weight - learningRate * gradient;
```

The **learning rate** controls how big each update step is:
- Too high → overshoots, unstable training
- Too low → takes forever to converge

---

## Types of Neural Networks


```mermaid
graph TD
    NN[Neural Networks] --> MLP[MLP - Fully Connected — Tabular data]
    NN --> CNN[CNN - Convolutional — Images video]
    NN --> RNN[RNN LSTM - Recurrent — Sequences time series]
    NN --> Transformer[Transformer — Text code multimodal]
    style NN fill:#6366f1,color:#fff
    style MLP fill:#3b82f6,color:#fff
    style CNN fill:#10b981,color:#fff
    style RNN fill:#f59e0b,color:#fff
    style Transformer fill:#ef4444,color:#fff
```


| Type | Best for | Key idea |
|---|---|---|
| MLP (Fully Connected) | Tabular data | Every neuron connects to every next neuron |
| CNN | Images, video | Shared filters detect local patterns |
| RNN/LSTM | Sequences, time series | Hidden state carries memory |
| Transformer | Text, code, multimodal | Attention — relate any position to any other |

---

## What Neural Networks Actually Learn

Each layer learns increasingly abstract representations:

```
Image of a cat:
Layer 1: edges and corners
Layer 2: shapes (circles, curves)
Layer 3: parts (eyes, ears, whiskers)
Layer 4: "cat-ness"
Output: 97% cat, 3% dog
```

This hierarchical feature learning is why deep networks are so powerful — they build up complex understanding from simple patterns.

---

## Training Hyperparameters That Make or Break Results

Understanding the forward pass and backpropagation gets you halfway; tuning a few core knobs determines whether a network converges or diverges:

| Concept | What It Controls | Too Low | Too High |
|---|---|---|---|
| **Learning rate** | Step size per weight update | Crawls / stalls in plateau | Loss oscillates or turns `NaN` |
| **Batch size** | Examples averaged per gradient step | Noisy gradients, slower GPU utilization | Poor generalization, high VRAM |
| **Epochs** | Full passes over training data | Underfitting (high train & val loss) | Overfitting (train loss drops, val rises) |
| **Hidden depth / width** | Model capacity | Cannot capture complex patterns | Memorizes noise unless regularized |

In practice, most modern teams start with the **Adam / AdamW** optimizer (adaptive learning rate per parameter), a **learning rate warmup + cosine decay**, and **mini-batches** sized to saturate GPU memory.

---

## Common Training Failures & How to Fix Them

1. **Overfitting (memorizing training data):** Validation loss climbs while training loss keeps falling. Fixes: add more diverse data, apply **dropout**, **weight decay (L2)**, **data augmentation**, or **early stopping**.
2. **Vanishing / exploding gradients:** In very deep networks, multiplying many small or large derivatives shrinks early-layer gradients to ~0 or blows them up to `NaN`. Fixes: **ReLU/GELU** activations, **residual (skip) connections**, **LayerNorm / BatchNorm**, and **gradient clipping**.
3. **Dead ReLU neurons:** If a large negative update pushes a neuron's input below `0` for all examples, its gradient stays `0` forever. Fixes: lower the learning rate, use proper initialization (He/Xavier), or switch to **Leaky ReLU / GELU**.
4. **Unnormalized input features:** Feeding house price (`500,000`) alongside rooms (`3`) makes loss contours wildly stretched and slows convergence. Standardize numeric inputs to mean `0`, std `1`.
5. **Evaluating on the training set:** Always reserve a strict **validation** split for tuning and an untouched **test** split for final reporting.

---

## From Neural Networks to Modern LLMs

Large Language Models like GPT and Claude are **deep neural networks built with the Transformer architecture** — replacing slow sequential RNNs with parallel **self-attention** so every token can weigh every other token simultaneously. They predict the next token over billions of parameters, trained with the exact same loop shown above: forward pass → cross-entropy loss → backpropagation → weight update.

Read how the stack fits together across [How LLMs Work](/blog/how-llms-work), [Tokens & Context Windows](/blog/tokens-and-context-windows), [Attention Mechanism](/blog/attention-mechanism), and [Transformers](/blog/transformers).

---

## Key Takeaway

- A neuron = weighted sum + bias + non-linear activation (`ReLU`, `GELU`, `Sigmoid`, `Softmax`).
- Training = forward pass → loss → backpropagation → gradient descent update (repeat over mini-batches).
- Watch **train vs validation loss** to catch underfitting, overfitting, and gradient instability early.
- Different architectures (MLP, CNN, RNN, Transformer) match different data shapes — modern LLMs are deep Transformers.

**Continue learning:** Step back to [AI vs ML vs Deep Learning](/blog/ml-vs-dl-vs-ai) and [Supervised vs Unsupervised vs RL](/blog/ml-learning-types), or go deep into modern architectures with [Embeddings & Vector Search](/blog/embeddings-vector-search), [Attention Mechanism](/blog/attention-mechanism), and [Transformers](/blog/transformers).

---

📌 **Full visual guide & structured path:** [TechPaths — What is a Neural Network?](https://www.techpaths.dev/blog/neural-networks) · [Browse Learning Paths](https://www.techpaths.dev/learn)
