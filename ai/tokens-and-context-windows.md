# Tokens and Context Windows

> Tokens are the currency of LLMs. Understanding how tokenization works and what context windows mean is essential for building with AI.
> **Topic:** AI / ML · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/tokens-and-context-windows)**

## What is a Token?

LLMs don't read text character by character or word by word — they read **tokens**. A token is a chunk of text, typically 3-4 characters or about ¾ of a word.

```
"Hello, world!"  →  ["Hello", ",", " world", "!"]       = 4 tokens
"unbelievable"   →  ["un", "believ", "able"]             = 3 tokens
"ChatGPT"        →  ["Chat", "G", "PT"]                  = 3 tokens
"a"              →  ["a"]                                 = 1 token
```

**Rule of thumb:** 1 token ≈ 4 characters ≈ ¾ of a word. 100 tokens ≈ 75 words.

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


Everything in an LLM is measured in tokens:
- **Cost** — you pay per token (input + output)
- **Speed** — latency scales with token count
- **Limits** — context window is measured in tokens

---

## Token Costs

Different models charge different rates per token:

| Model | Input (per 1M tokens) | Output (per 1M tokens) |
|---|---|---|
| GPT-4o | $2.50 | $10.00 |
| GPT-4o mini | $0.15 | $0.60 |
| Claude 3.5 Sonnet | $3.00 | $15.00 |
| Claude 3 Haiku | $0.25 | $1.25 |
| Gemini 1.5 Flash | $0.075 | $0.30 |

**Output tokens cost more** — generating text is more expensive than reading it.

---

## What is a Context Window?

The context window is the **maximum number of tokens an LLM can process at once** — both input and output combined.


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


Everything — system prompt, conversation history, retrieved documents, user message, and the model's response — must fit within the context window.

---

## Context Window Sizes

| Model | Context Window | Approx. pages of text |
|---|---|---|
| GPT-3.5 | 16,384 tokens | ~12 pages |
| GPT-4o | 128,000 tokens | ~96 pages |
| Claude 3.5 Sonnet | 200,000 tokens | ~150 pages |
| Gemini 1.5 Pro | 1,000,000 tokens | ~750 pages |
| Llama 3.1 | 128,000 tokens | ~96 pages |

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


Most production systems use a combination — summarize old conversation history and use RAG to retrieve only relevant documents rather than stuffing everything in.

---

## Counting Tokens Before Sending

Always count tokens before making an API call to avoid errors and control costs:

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
        // Check before sending
        String prompt = "Explain quantum computing in simple terms";
        int tokens = countTokens(prompt, ModelType.GPT_4O);
        System.out.printf("Prompt uses %d tokens\n", tokens);  // Prompt uses 8 tokens

        // Estimate cost
        double cost = (tokens / 1_000_000.0) * 2.50;  // GPT-4o input rate
        System.out.printf("Estimated cost: $%.6f\n", cost);
    }
}
```

---

## Key Takeaway

- 1 token ≈ 4 characters ≈ ¾ of a word
- You pay per token — both input and output
- Context window = maximum tokens the model can see at once
- Output tokens cost more than input tokens
- Always count tokens before sending to avoid surprises
- When context is too large: truncate, summarize, or use RAG

---

📌 **Full visual guide & structured path:** [TechPaths — Tokens and Context Windows](https://www.techpaths.dev/blog/tokens-and-context-windows) · [Browse Learning Paths](https://www.techpaths.dev/learn)
