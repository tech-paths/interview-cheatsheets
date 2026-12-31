# Controlling LLM Output — Temperature and Sampling

> Temperature and top-p sampling control how creative or deterministic an LLM's output is. Understanding them helps you get consistent, predictable results.
> **Topic:** AI / ML · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/llm-temperature-sampling)**

## How LLMs Generate Text

LLMs don't look up a single "correct" answer — at every generation step they output raw scores (**logits**) across their entire vocabulary, convert those scores into a **probability distribution** using `softmax`, and then pick the next [token](/blog/tokens-and-context-windows) from that distribution (see [How Large Language Models Work](/blog/how-llms-work)).

```
Input: "The capital of France is"

Token probabilities:
"Paris"    → 94.2%
"Lyon"     → 2.1%
"a"        → 1.8%
"the"      → 0.9%
...
```

**Temperature**, **top-p**, and **top-k** control *how* the next token is sampled from those probabilities. Picking the wrong setting causes two classic failures: robotic, repetitive prose when it's too low, or hallucinations and broken JSON when it's too high.

---

## Temperature

Temperature (`T`) divides the raw logits before applying `softmax` (`probability ∝ exp(logit / T)`):
- **`T → 0` (greedy decoding):** Sharpens the peak until the highest-probability token wins almost every time.
- **`T = 1.0`:** Samples from the model's unmodified probability distribution.
- **`T > 1.0`:** Flattens the distribution so lower-probability tokens get picked far more often.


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


| Temperature | Behaviour | Use When |
|---|---|---|
| **0** | Greedy — picks the most likely token | Extraction, classification, SQL, JSON, coding |
| **0.2 – 0.5** | Focused with light phrasing variation | Summaries, RAG answers, technical docs |
| **0.7 – 1.0** | Natural, varied language | Chatbots, general writing, explanations |
| **1.1 – 2.0** | High surprise, lower coherence | Brainstorming, poetry, ideation (watch for nonsense above ~1.4) |

```python
from openai import OpenAI
client = OpenAI()

# Deterministic — ideal for facts, math, and extraction
response = client.chat.completions.create(
    model="gpt-4o",
    temperature=0,
    messages=[{"role": "user", "content": "What is 2+2?"}]
)

# Creative — varied answer on every call
response = client.chat.completions.create(
    model="gpt-4o",
    temperature=1.2,
    messages=[{"role": "user", "content": "Write a poem about code"}]
)
```

> **Wait — why isn't `temperature=0` 100% identical every single time?**  
> Even at `temperature=0`, hosted LLM APIs can occasionally differ slightly between calls due to **floating-point non-determinism on GPUs**, Mixture-of-Experts (MoE) batch routing, or backend model updates. Always combine `temperature=0` with [Structured Outputs](/blog/structured-outputs-json-mode) and automated tests rather than assuming byte-for-byte determinism.

---

## Top-p Sampling (Nucleus Sampling)

Top-p sorts all tokens from highest to lowest probability and keeps only the smallest group whose **cumulative probability reaches `p`**. Everything in the long tail is dropped before sampling.

```
All tokens sorted by probability:
"Paris"    → 94.2%  ← cumulative: 94.2%
"Lyon"     → 2.1%   ← cumulative: 96.3%
"a"        → 1.8%   ← cumulative: 98.1%  ← top_p=0.98 cuts off here
"the"      → 0.9%   ← excluded
...
```

With `top_p=0.9`, only tokens inside the top 90% probability mass survive — so when the model is **confident**, the candidate pool shrinks to 1–2 tokens, and when the model is **uncertain** (creative open-ended prompt), the pool expands dynamically to allow variety.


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
| **0.1** | Extremely conservative — almost greedy |
| **0.8 – 0.9** | Good guardrail against bizarre tail tokens |
| **1.0** | Disabled — full vocabulary eligible |

### What About Top-k?
Some APIs (like Gemini and open-weight models in `vLLM` / Ollama) also expose **`top_k`**, which keeps a **fixed number** `k` of highest-probability tokens (e.g., `top_k=40`). Unlike `top_p`, `top_k` cannot adapt dynamically — if only 2 tokens make sense, it still leaves 38 mediocre tokens in the pool; if 80 valid words exist, it cuts half of them off. That is why **`top_p` is preferred** for most general tasks.

---

## Temperature vs Top-p — Which Should You Tune?

**Rule of thumb from OpenAI and Anthropic:** **Tune one parameter, leave the other at its default.** Changing both aggressively stacks two different reshaping mechanisms and makes debugging output drift much harder.

```python
# Recommended: tune temperature, keep top_p at default
response = client.chat.completions.create(
    model="gpt-4o",
    temperature=0.7,
    top_p=1.0,
    messages=[...]
)
```

Also note a **modern exception**: reasoning models (such as `o1` / `o3`-class models) often **ignore or disallow custom `temperature` and `top_p`** — they manage internal chain-of-thought sampling automatically via a reasoning-effort knob instead.

---

## Practical Production Presets

| Use Case | Temperature | Top-p | Extra Tip |
|---|---|---|---|
| **Data extraction / JSON** | `0` | `1.0` | Pair with [Structured Outputs](/blog/structured-outputs-json-mode) |
| **Code generation / bug fixes** | `0 – 0.2` | `1.0` | Run tests/linters in a loop |
| **RAG / factual Q&A** | `0 – 0.3` | `1.0` | Explicitly instruct "say I don't know" in [system prompt](/blog/prompt-design-system-prompts) |
| **Summarization** | `0.3 – 0.5` | `1.0` | Specify exact bullet/word limits |
| **General assistant / chat** | `0.7` | `1.0` | Natural default balance |
| **Brainstorming / copy variants** | `1.0 – 1.2` | `0.9` | Generate 3–5 options and rank |

---

## Bonus: Repetition Penalties & Seed Parameters

- **`frequency_penalty` / `presence_penalty`:** Slightly penalize already-used tokens so long generations don't loop on favorite phrases (leave at `0` for code, where repeating variable names is mandatory!).
- **`seed`:** Helps reproduce outputs during evals and debugging, though still treat it as *best-effort* across hosted GPU batches.

---

## Common Sampling Mistakes (And Quick Debugging Fixes)

| Symptom in Production | Likely Cause | Fix |
|---|---|---|
| JSON breaks or invents extra keys | Temperature too high (`0.7+`) | Drop to `0` + enable [Structured Outputs](/blog/structured-outputs-json-mode) |
| RAG bot invents facts outside docs | Weak grounding (high `T` makes it worse) | Drop to `0–0.2` + add explicit escape hatch in [system prompt](/blog/prompt-design-system-prompts) + improve retrieval ([RAG Explained](/blog/rag-explained)) |
| Output loops the same sentence repeatedly | Greedy decoding (`T=0`) on long open-ended text | Raise `T` slightly (`0.3–0.5`) or add small `frequency_penalty` (`0.1–0.3`) |
| Responses suddenly feel gibberish | Both high `temperature` (`>1.3`) *and* `top_p=1.0` | Lower `temperature` below `1.0` or add `top_p=0.9` safety net |
| API rejects `temperature` parameter | Using a reasoning model | Remove `temperature`/`top_p` and tune reasoning effort instead |

## Key Takeaway

- LLMs sample from a probability distribution — **temperature** rescales confidence, **top-p** trims the unlikely tail, and **top-k** caps candidate count.
- Use **`temperature=0–0.2`** for factual Q&A, extraction, JSON, and code; **`0.7–1.0`** for conversational writing.
- Tune **either temperature or top-p**, not both at once.
- Remember that `temperature=0` reduces randomness dramatically — it does **not** fix weak prompts or stop hallucinations on its own.

Next up: [Structured Outputs and JSON Mode](/blog/structured-outputs-json-mode), [Prompt Design and System Prompts](/blog/prompt-design-system-prompts), and [Transformers](/blog/transformers).

---

📌 **Full visual guide & structured path:** [TechPaths — Controlling LLM Output — Temperature and Sampling](https://www.techpaths.dev/blog/llm-temperature-sampling) · [Browse Learning Paths](https://www.techpaths.dev/learn)
