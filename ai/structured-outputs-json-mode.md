# Structured Outputs and JSON Mode

> Getting LLMs to return reliable, parseable data is critical for production applications. Learn how structured outputs and JSON mode work.
> **Topic:** AI / ML · **Read time:** 3 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/structured-outputs-json-mode)**

## The Problem with Unstructured LLM Output

LLMs naturally produce free-form text. For applications, you need structured data you can parse reliably.

```python
# ❌ Unreliable — model might format differently each time
response = "The user's name is John, age 30, from Mumbai"

# ✅ Reliable — always parseable
response = {"name": "John", "age": 30, "city": "Mumbai"}
```

Without structured output, you're writing fragile string parsing code that breaks when the model changes its phrasing.

---

## JSON Mode

JSON Mode instructs the model to always return valid JSON. It guarantees the output is parseable — but not that it matches a specific schema.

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

**Limitation:** JSON mode guarantees valid JSON but not a specific structure. The model decides the keys.

---

## Structured Outputs (Schema-based)

Structured outputs let you define an exact schema using JSON Schema or Pydantic. The model is constrained to match it exactly.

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

## Real-World Use Cases

### Data Extraction
```python
class InvoiceData(BaseModel):
    vendor: str
    amount: float
    currency: str
    date: str
    line_items: list[str]

# Extract structured data from unstructured invoice text
```

### Classification
```python
class SentimentResult(BaseModel):
    sentiment: Literal["positive", "negative", "neutral"]
    confidence: float
    reasoning: str
```

### Multi-step Pipelines
```python
class SearchQuery(BaseModel):
    query: str
    filters: list[str]
    max_results: int

# LLM converts natural language to structured search params
# Then pass to your search API
```

---

## Handling Failures

Even with structured outputs, always validate:

```python
from pydantic import ValidationError

try:
    result = response.choices[0].message.parsed
    if result is None:
        # Model refused or couldn't parse
        handle_refusal()
except ValidationError as e:
    # Schema validation failed
    log_error(e)
    use_fallback()
```

---

## JSON Mode vs Structured Outputs

| | JSON Mode | Structured Outputs |
|---|---|---|
| Valid JSON | ✅ Always | ✅ Always |
| Exact schema | ❌ No | ✅ Yes |
| Type safety | ❌ No | ✅ Yes |
| Model support | Broad | GPT-4o, some others |
| Use when | Simple JSON needed | Exact schema required |

---

## Key Takeaway

- Free-form LLM output is unreliable for production — use structured outputs
- **JSON Mode** guarantees valid JSON but not a specific schema
- **Structured Outputs** guarantee both valid JSON and an exact schema
- Use Pydantic models to define schemas — they integrate directly with OpenAI's API
- Always handle `None` responses — the model may refuse to fill a schema

---

📌 **Full visual guide & structured path:** [TechPaths — Structured Outputs and JSON Mode](https://www.techpaths.dev/blog/structured-outputs-json-mode) · [Browse Learning Paths](https://www.techpaths.dev/learn)
