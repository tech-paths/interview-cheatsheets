# Structured Outputs and JSON Mode

> Getting LLMs to return reliable, parseable data is critical for production applications. Learn how structured outputs and JSON mode work.
> **Topic:** AI / ML · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/structured-outputs-json-mode)**

## The Problem with Unstructured LLM Output

LLMs naturally predict free-form text (see [How Large Language Models Work](/blog/how-llms-work)). That works well for chat UIs, but production software expects **deterministic, typed data** you can validate, store in a database, or pass to another API.

```python
# Unreliable — phrasing or formatting changes between runs
response = "The user's name is John, age 30, from Mumbai"

# Reliable — parseable directly into application logic
response = {"name": "John", "age": 30, "city": "Mumbai"}
```

Without structured outputs, teams end up writing brittle regexes and "please output ONLY valid JSON, no markdown fences!" retries that still fail in production whenever a model adds a polite intro sentence like *"Sure! Here is your JSON:"*.

---

## JSON Mode

JSON Mode tells the inference engine to emit **syntactically valid JSON** (no prose, no unescaped quotes, no trailing commas).

```python
from openai import OpenAI
import json

client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o",
    response_format={"type": "json_object"},  # enable JSON mode
    messages=[
        {"role": "system", "content": "Return responses as JSON"},
        {"role": "user", "content": "Extract: John is 30 years old from Mumbai"}
    ]
)

data = json.loads(response.choices[0].message.content)
# {"name": "John", "age": 30, "city": "Mumbai"}
```

**Important limitation:** JSON Mode only guarantees *valid syntax* — **not** that the keys match your code. One run might return `{"city": "Mumbai"}` while the next returns `{"location": "Mumbai"}` or `{"age": "thirty"}`. You must still describe your expected keys in the [system prompt](/blog/prompt-design-system-prompts) and validate the payload afterward.

---

## Structured Outputs (Schema-Based Constrained Decoding)

Structured Outputs go a step further: you supply an exact **JSON Schema** (often generated from **Pydantic** in Python or **Zod** in TypeScript). Under the hood, the inference engine uses **constrained decoding** — masking out any next token that would violate the schema grammar so invalid keys or wrong types literally cannot be sampled.

```python
from pydantic import BaseModel
from openai import OpenAI

client = OpenAI()

class UserInfo(BaseModel):
    name: str
    age: int
    city: str
    is_premium: bool

response = client.beta.chat.completions.parse(
    model="gpt-4o",
    messages=[
        {"role": "user", "content": "Extract: John is 30, from Mumbai, premium user"}
    ],
    response_format=UserInfo,
)

user = response.choices[0].message.parsed
print(user.name)       # "John"
print(user.age)        # 30
print(user.is_premium) # True
```


```mermaid
graph LR
    subgraph JSONMode[JSON Mode]
        J1[Valid JSON guaranteed]
        J2[Schema not guaranteed]
        J3[Keys decided by model]
    end
    subgraph Structured[Structured Outputs]
        S1[Valid JSON guaranteed]
        S2[Exact schema guaranteed]
        S3[Type safety guaranteed]
    end
    style JSONMode fill:#fef9c3
    style Structured fill:#d1fae5
```


---

## How Constrained Decoding Works in Plain English

During normal text generation, the model outputs probabilities across the entire vocabulary (see [Temperature and Sampling](/blog/llm-temperature-sampling)). With schema-constrained decoding:
1. Your JSON Schema compiles into a state machine / context-free grammar.
2. At every token step, tokens that would break valid syntax or violate field types/enums are set to probability `0`.
3. Only schema-valid tokens can be chosen until the closing `}` finishes cleanly.

Note that **schema validity is not semantic accuracy**: a model constrained to `confidence: float` will always emit a float, but it can still hallucinate the *wrong* value if your prompt or source context is ambiguous.

---

## Real-World Production Use Cases

### 1. Document & Invoice Extraction
```python
class LineItem(BaseModel):
    description: str
    quantity: int
    unit_price: float

class InvoiceData(BaseModel):
    vendor: str
    amount: float
    currency: str
    date: str
    line_items: list[LineItem]
```

### 2. Ticket Routing & Classification
```python
from typing import Literal

class SentimentResult(BaseModel):
    sentiment: Literal["positive", "negative", "neutral"]
    urgency: Literal["low", "medium", "high"]
    reasoning: str
```
Notice how `Literal[...]` enforces a closed enum so downstream `switch` statements never hit unexpected labels.

### 3. Natural Language → Search / SQL Filters
```python
class SearchQuery(BaseModel):
    query: str
    filters: list[str]
    max_results: int
```
You can pair this directly with [Function Calling and Tool Use](/blog/function-calling-tool-use) or vector retrieval ([Embeddings and Vector Search](/blog/embeddings-vector-search)).

---

## Schema Design Best Practices (and Cost Gotchas)

- **Keep schemas flat and small:** Deeply nested objects increase both latency and output [token usage](/blog/tokens-and-context-windows).
- **Order reasoning before the final verdict:** Putting `reasoning: str` *before* `sentiment` lets the model think briefly before locking in its classification token.
- **Make uncertain fields nullable (`str | None`):** If an invoice lacks a PO number, forcing `str` encourages the model to fabricate one instead of returning `null`.
- **Use low temperature (`0`–`0.2`):** Schema enforcement fixes syntax; low [temperature](/blog/llm-temperature-sampling) maximizes extraction consistency.
- **Avoid overly strict regexes or giant enums:** Huge schemas slow down first-call compilation (most providers cache compiled grammars afterward).

---

## Handling Failures & Edge Cases

Even with Structured Outputs, production code must handle **three failure paths**:
1. **Safety refusals:** `message.parsed` is `None` and `message.refusal` contains the reason.
2. **Truncated output (`finish_reason == "length"`):** If `max_tokens` cuts off mid-JSON, parsing fails even with schema constraints.
3. **Business-rule validation:** A float can be negative (`amount: -50`) or a date can be impossible — validate domain rules inside Pydantic/Zod after parsing.

```python
from pydantic import ValidationError

try:
    choice = response.choices[0]
    if choice.finish_reason == "length":
        handle_truncation()
    elif choice.message.refusal:
        handle_refusal(choice.message.refusal)
    else:
        result = choice.message.parsed
        if result is None:
            handle_missing_parse()
except ValidationError as e:
    log_error(e)
    use_fallback()
```

---

## JSON Mode vs Structured Outputs vs Function Calling

| Capability | JSON Mode | Structured Outputs | Function Calling |
|---|---|---|---|
| **Valid JSON syntax** | Always | Always | Always (tool args) |
| **Exact schema / types** | No | Yes | Yes (strict mode) |
| **Best suited for** | Quick legacy APIs | Data extraction, UI JSON, classification | Executing external tools/APIs |
| **Handles multi-step actions** | Manual | Manual | Built-in loop ([guide](/blog/function-calling-tool-use)) |

---

## Common Production Pitfalls (And How to Avoid Them)

1. **Expecting schema enforcement to stop hallucinations:** A required `invoice_date: str` field forces the model to *emit a string* — if the PDF doesn't contain a date, it may invent today's date! Always make optional/missing values **nullable** (`str | None`) and instruct the model to return `null` when unsure.
2. **Breaking strict-mode schema rules:** Strict JSON Schema modes typically reject open-ended dicts (`dict[str, Any]`), require `additionalProperties: false`, and require every property to appear in `required` (using `["string", "null"]` for optional fields). Keep Pydantic/Zod models explicit and flat.
3. **Forgetting streaming trade-offs:** Constrained JSON is great once complete, yet streaming half-finished JSON straight to a UI needs a **partial JSON parser** (or wrapping prose before JSON) so users don't stare at a blank spinner during long extractions.
4. **Skipping post-parse domain checks:** Schema validation checks types, *not* business invariants (e.g., `end_date > start_date`, valid currency codes, or referenced IDs actually existing in Postgres). Always validate against your DB and domain rules before committing writes!

## Key Takeaway

- Free-form LLM text breaks downstream code — always use **Structured Outputs** for production data extraction and classification.
- **JSON Mode** guarantees valid syntax; **Structured Outputs** guarantee both valid syntax *and* your exact schema.
- Design nullable fields for missing data, put short reasoning fields before labels, and pair with low temperature.
- Always guard against **refusals**, **token truncation**, and **business-logic violations** — never blindly trust schema-valid values.

Next up: [Function Calling and Tool Use](/blog/function-calling-tool-use), [Tokens and Context Windows](/blog/tokens-and-context-windows), and [Prompt Design and System Prompts](/blog/prompt-design-system-prompts).

---

📌 **Full visual guide & structured path:** [TechPaths — Structured Outputs and JSON Mode](https://www.techpaths.dev/blog/structured-outputs-json-mode) · [Browse Learning Paths](https://www.techpaths.dev/learn)
