# Tokens and Context Windows

> Tokens are the currency of LLMs. Understanding how tokenization works and what context windows mean is essential for building with AI.
> **Topic:** AI / ML · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/tokens-and-context-windows)**

## What is a Token?

LLMs do not read raw characters or whole dictionary words — they process **tokens**, subword chunks created by algorithms like **Byte Pair Encoding (BPE)**. Common English words are usually one token; rare words, code identifiers, and non-English scripts split into several.

```
"Hello, world!"  →  ["Hello", ",", " world", "!"]   = 4 tokens
"unbelievable"   →  ["un", "believ", "able"]         = 3 tokens
"ChatGPT"        →  ["Chat", "G", "PT"]              = 3 tokens
"a"              →  ["a"]                            = 1 token
```

**Fast rules of thumb (English prose):**
- `1 token` ≈ **4 characters** ≈ **¾ of a word**
- `100 tokens` ≈ **75 words**
- `1,000 tokens` ≈ **~1.5 single-spaced pages**
- **Gotcha:** Code, JSON, whitespace, and non-Latin scripts (Hindi, Japanese, Chinese) often consume **1.5×–3× more tokens** per idea than plain English.

---

## Why Tokenization Matters


```mermaid
graph LR
    Text[Raw Text] --> Tokenizer[Tokenizer]
    Tokenizer --> IDs[Token IDs - 15496 11 995 0]
    IDs --> Model[LLM Model]
    Model --> Output[Output Token IDs]
    Output --> Decoder[Decoder]
    Decoder --> Response[Response Text]
    style Tokenizer fill:#6366f1,color:#fff
    style Model fill:#10b981,color:#fff
```


Every core engineering constraint in an LLM app is measured in tokens:
- **Cost:** APIs bill separately for **input** (prompt) and **output** (generated) tokens.
- **Latency:** *Time To First Token (TTFT)* scales with input size; *total response time* scales linearly with output token count.
- **Hard limit:** Input + output combined must fit inside the model's **context window**.
- **Quirks:** Tokenization explains why older LLMs struggled with simple tasks like counting the `"r"`s in `"strawberry"` — the model saw subword IDs, not individual letters!

---

## Token Costs (Why Output Costs More)

Generating output tokens is **sequential** (one token at a time, each waiting on the previous step), while reading input tokens runs **in parallel** on GPUs. That is why output tokens typically cost **3×–5× more** than input tokens.

*(Example reference rates — LLM pricing changes frequently; always verify your provider's live pricing page before budgeting.)*

| Model Class | Illustrative Input (/ 1M tokens) | Illustrative Output (/ 1M tokens) | Best Fit |
|---|---|---|---|
| **Flagship (GPT-4o / Sonnet-class)** | ~$2.50 – $3.00 | ~$10.00 – $15.00 | Complex reasoning, architecture, coding |
| **Small / Fast (mini / Flash / Haiku-class)** | ~$0.075 – $0.25 | ~$0.30 – $1.25 | Classification, extraction, high-volume chat |

**Two massive production cost levers:**
1. **Prompt caching:** Providers cache repeated prefixes (like long [system prompts](/blog/prompt-design-system-prompts) or shared docs), cutting repeated input token costs by up to **50%–90%** and speeding up TTFT.
2. **Model routing:** Send simple classification/tagging to a cheap fast model and reserve flagship models only for hard queries.

---

## What is a Context Window?

The context window is the **working memory** of an LLM for a single request — everything sent in *plus* the tokens it generates must fit inside it:


```mermaid
graph LR
    subgraph Context[Context Window - 128k tokens]
        SP[System Prompt - 500 tokens]
        CH[Conversation History - 10000 tokens]
        DOC[Retrieved Documents - 5000 tokens]
        Q[User Question - 100 tokens]
        ANS[Model Answer - 500 tokens]
    end
    style Context fill:#dbeafe
    style SP fill:#6366f1,color:#fff
    style ANS fill:#10b981,color:#fff
```


| Model Family | Typical Context Window | Approx. Pages |
|---|---|---|
| Legacy small models | 16k tokens | ~12 pages |
| Modern standard models (GPT-4o, Llama 3.1) | 128k tokens | ~96 pages |
| Long-context models (Claude-class) | 200k tokens | ~150 pages |
| Ultra-long context (Gemini Pro/Flash-class) | 1M+ tokens | ~750+ pages |

### The "Lost in the Middle" Problem
Just because a model *accepts* 200k tokens doesn't mean you should dump everything into every prompt. Research shows accuracy often drops when key facts are buried in the middle of a giant context — plus latency and cost spike dramatically. **More precise context almost always beats more context.**

---

## What Happens When You Exceed the Context Window?


```mermaid
flowchart TD
    Input[Input exceeds context window] --> Strategy{Strategy}
    Strategy --> Truncate[Truncate oldest messages]
    Strategy --> Summarize[Summarize history]
    Strategy --> RAG[Use RAG - retrieve relevant chunks]
    Strategy --> Error[Return error]
    style Input fill:#ef4444,color:#fff
    style RAG fill:#10b981,color:#fff
```


Production apps usually combine **three strategies**:
1. **Sliding window + memory summary:** Keep the last ~6–10 turns verbatim and compress older turns into a short running summary.
2. **RAG (Retrieval-Augmented Generation):** Store docs as vectors ([Embeddings and Vector Search](/blog/embeddings-vector-search)) and inject only the top 3–8 relevant chunks per query.
3. **Output caps (`max_tokens`):** Reserve explicit headroom for the model's answer — and watch for truncated JSON when using [Structured Outputs](/blog/structured-outputs-json-mode).

---

## Counting Tokens Before Sending

Estimate token budgets *before* calling an API so you prevent 400 errors and runaway bills. (In Java, `jtokkit` counts OpenAI-family tokens locally; in Python, `tiktoken` or your provider's `count_tokens` endpoint does the same.)

```java
import com.knuddels.jtokkit.Encodings;
import com.knuddels.jtokkit.api.Encoding;
import com.knuddels.jtokkit.api.EncodingRegistry;
import com.knuddels.jtokkit.api.ModelType;

public class TokenCounter {
    private static final EncodingRegistry registry = Encodings.newDefaultEncodingRegistry();

    public static int countTokens(String text, ModelType modelType) {
        Encoding encoding = registry.getEncodingForModel(modelType);
        return encoding.countTokens(text);
    }

    public static void main(String[] args) {
        String prompt = "Explain quantum computing in simple terms";
        int tokens = countTokens(prompt, ModelType.GPT_4O);
        System.out.printf("Prompt uses %d tokens%n", tokens);

        double cost = (tokens / 1_000_000.0) * 2.50;  // illustrative input rate
        System.out.printf("Estimated input cost: $%.6f%n", cost);
    }
}
```

---

## Practical Context Budgeting Checklist (Production Apps)

When designing a real chat or [RAG](/blog/rag-explained) endpoint, allocate explicit **token slices** instead of letting user history crowd out your instructions or answer:

1. **System prompt (fixed):** ~300–800 tokens — put **static content first** so provider **prompt caching** hits on every call!
2. **Retrieved context (capped):** ~2,000–6,000 tokens — limit chunk count and rerank before packing; quality beats raw volume.
3. **Conversation history (sliding):** Last `6–10` turns verbatim + a 200-token rolling summary of older turns.
4. **Reserved output headroom (`max_tokens`):** Always leave explicit room (e.g., `1,000–4,000` tokens) so responses never truncate mid-sentence or mid-JSON.
5. **Reasoning tokens count too:** On reasoning models (`o1`/`o3`/thinking-mode APIs), hidden internal thinking tokens are billed as **output tokens** and consume the same budget — track them separately in your cost logs!

## Common Tokenization Mistakes

- **Splitting RAG chunks by *characters* instead of *tokens*:** A 1,000-character JSON snippet eats far more tokens than 1,000 characters of English prose — measure chunk sizes with a real tokenizer.
- **Hardcoding one tokenizer across providers:** OpenAI, Anthropic, Gemini, and Llama use different vocabularies (sizes vary from ~32k to 200k tokens). Always count using the *target* model's tokenizer or API endpoint.
- **Putting timestamps or random IDs at the start of system prompts:** Changing even 1 character at the prefix **invalidates prompt caching** for the entire rest of the prompt — move dynamic metadata to the *end*!

## Key Takeaway

- **1 token ≈ 4 chars ≈ ¾ of an English word** (code, JSON, and non-Latin scripts cost more).
- Tokens drive **cost, latency, and context limits** — and output tokens always cost more than input tokens.
- Context windows are working memory, not free storage — avoid dumping irrelevant text ("lost in the middle").
- Control budgets with **token counting, prompt caching, model routing, conversation summaries, and RAG**.

Next up: [Transformers](/blog/transformers), [How Large Language Models Work](/blog/how-llms-work), and [Prompt Design and System Prompts](/blog/prompt-design-system-prompts).

---

📌 **Full visual guide & structured path:** [TechPaths — Tokens and Context Windows](https://www.techpaths.dev/blog/tokens-and-context-windows) · [Browse Learning Paths](https://www.techpaths.dev/learn)
