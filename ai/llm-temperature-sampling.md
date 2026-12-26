# Controlling LLM Output — Temperature and Sampling

> Temperature and top-p sampling control how creative or deterministic an LLM's output is. Understanding them helps you get consistent, predictable results.
> **Topic:** AI / ML · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/llm-temperature-sampling)**

## How LLMs Generate Text

LLMs don't pick the "correct" next word — they generate a **probability distribution** over all possible next tokens, then sample from it.

```
Input: "The capital of France is"

Token probabilities:
"Paris"    → 94.2%
"Lyon"     → 2.1%
"a"        → 1.8%
"the"      → 0.9%
...
```

**Temperature** and **top-p** control how you sample from this distribution.

---

## Temperature

Temperature scales the probability distribution before sampling. It's a number between 0 and 2.


```mermaid
graph LR
    subgraph Low[Temperature 0 - Deterministic]
        L1[Paris 99.9%]
        L2[Lyon 0.1%]
    end
    subgraph Mid[Temperature 1 - Balanced]
        M1[Paris 94%]
        M2[Lyon 4%]
        M3[Other 2%]
    end
    subgraph High[Temperature 2 - Creative]
        H1[Paris 60%]
        H2[Lyon 20%]
        H3[Other 20%]
    end
    style Low fill:#dbeafe
    style Mid fill:#d1fae5
    style High fill:#fef9c3
```


| Temperature | Behaviour | Use when |
|---|---|---|
| 0 | Always picks highest probability token | Facts, code, structured data |
| 0.3 - 0.7 | Mostly predictable, slight variation | Summaries, Q&A, analysis |
| 0.7 - 1.0 | Balanced creativity | General chat, writing assistance |
| 1.0 - 2.0 | High creativity, less coherent | Brainstorming, creative writing |

```python
from openai import OpenAI
client = OpenAI()

# Deterministic — same answer every time
response = client.chat.completions.create(
    model="gpt-4o",
    temperature=0,
    messages=[{"role": "user", "content": "What is 2+2?"}]
)

# Creative — different answer each time
response = client.chat.completions.create(
    model="gpt-4o",
    temperature=1.2,
    messages=[{"role": "user", "content": "Write a poem about code"}]
)
```

---

## Top-p Sampling (Nucleus Sampling)

Top-p limits sampling to the smallest set of tokens whose cumulative probability exceeds p.

```
All tokens sorted by probability:
"Paris"    → 94.2%  ← cumulative: 94.2%
"Lyon"     → 2.1%   ← cumulative: 96.3%
"a"        → 1.8%   ← cumulative: 98.1%  ← top-p=0.98 stops here
"the"      → 0.9%   ← excluded
...
```

With `top_p=0.9`, only tokens in the top 90% of probability mass are considered.


```mermaid
graph TD
    subgraph TopP[Top-p = 0.9]
        T1[Paris 94% - included]
        T2[Lyon 2% - excluded - already at 94 percent]
    end
    subgraph TopP2[Top-p = 0.99]
        T3[Paris 94% - included]
        T4[Lyon 2% - included]
        T5[a 1.8% - included]
        T6[the 0.9% - included]
    end
    style TopP fill:#dbeafe
    style TopP2 fill:#d1fae5
```


| Top-p | Behaviour |
|---|---|
| 0.1 | Very conservative — only top tokens |
| 0.9 | Balanced — default for most use cases |
| 1.0 | All tokens considered — no filtering |

---

## Temperature vs Top-p — Which to Use?

**Use temperature** when you want to control the overall creativity level.

**Use top-p** when you want to prevent very unlikely tokens from appearing.

**In practice:** Most APIs let you set both. The recommendation from OpenAI and Anthropic is to **alter one, not both** — changing both simultaneously makes behaviour hard to predict.

```python
# Recommended: set one, leave the other at default
response = client.chat.completions.create(
    model="gpt-4o",
    temperature=0.7,   # set this
    top_p=1.0,         # leave at default
    messages=[...]
)
```

---

## Practical Settings by Use Case

| Use Case | Temperature | Top-p |
|---|---|---|
| Code generation | 0 - 0.2 | 1.0 |
| Factual Q&A | 0 - 0.3 | 1.0 |
| Summarization | 0.3 - 0.5 | 1.0 |
| Chatbot | 0.7 | 1.0 |
| Creative writing | 1.0 - 1.5 | 0.9 |
| Brainstorming | 1.2 - 1.5 | 0.95 |

---

## Key Takeaway

- LLMs sample from a probability distribution — temperature and top-p control how
- **Temperature 0** = deterministic, always picks the most likely token
- **High temperature** = more creative, less predictable
- **Top-p** limits the pool of tokens to sample from
- For production: use low temperature (0-0.3) for facts and code, higher (0.7-1.0) for creative tasks
- Change one parameter at a time — not both

---

📌 **Full visual guide & structured path:** [TechPaths — Controlling LLM Output — Temperature and Sampling](https://www.techpaths.dev/blog/llm-temperature-sampling) · [Browse Learning Paths](https://www.techpaths.dev/learn)
