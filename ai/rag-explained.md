# RAG Explained — Retrieval Augmented Generation

> How Retrieval Augmented Generation (RAG) connects LLMs to your private, up-to-date data. Learn the full ingestion and query pipeline, RAG vs fine-tuning vs long context, failure modes, and production architecture.
> **Topic:** AI / ML · **Read time:** 8 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/rag-explained)**

## Why Pure LLMs Fall Short in Production

A base Large Language Model knows an enormous amount about the public internet up to its training cutoff — and **nothing** about your company's internal docs, customer tickets, or yesterday's policy change.

When you ask a standalone LLM about private or rapidly changing facts, three things break:

1. **Knowledge cutoff:** The model cannot cite facts created after training ended.
2. **No private access:** It has never seen your PDFs, Notion pages, or SQL rows.
3. **Confident hallucinations:** When unsure, next-token prediction still produces fluent, authoritative-sounding guesses instead of admitting it does not know.

Retraining a frontier model every night is economically impossible. **Retrieval Augmented Generation (RAG)** solves all three problems cleanly: **search first, then generate using only the retrieved evidence**.

---

## The Two-Phase RAG Architecture

Every production RAG system splits into two independent pipelines: an **offline ingestion pipeline** that prepares your knowledge base, and an **online query pipeline** that answers each user request in real time.


```mermaid
flowchart TB
    subgraph Offline[Offline Ingestion Pipeline]
        D[Source Docs PDFs Wiki DB] --> C[Chunker]
        C --> E1[Embedding Model]
        E1 --> V[(Vector Database + Metadata)]
    end
    subgraph Online[Online Query Pipeline]
        U[User Question] --> E2[Embedding Model]
        E2 --> R[Hybrid Retriever + Filters]
        V --> R
        R --> RR[Reranker + Context Packer]
        RR --> P[System Prompt + Top Chunks]
        P --> LLM[LLM Generator]
        LLM --> A[Grounded Answer + Citations]
    end
```


Separating these phases matters because **embeddings only need to be computed once per document update**, while user queries stay fast and predictable.

---

## Step-by-Step: How RAG Actually Works

### 1. Ingestion (Offline)

- **Load and clean:** Extract text from Markdown, PDFs, HTML, or tickets. Strip navigation bars, cookie banners, and duplicate boilerplate — garbage in produces garbage retrieval.
- **Chunking:** Split long documents into smaller passages (commonly **300–800 tokens** with **10–15% overlap** so sentences split across boundaries keep their context). Too small loses meaning; too large dilutes the vector and wastes prompt tokens.
- **Embed:** Pass each chunk through an embedding model that maps text into a dense vector (for example, `1,536` floats). Semantically similar passages end up near each other in vector space — even when they use different words. For the deep dive on distance metrics and HNSW indexes, see [Embeddings and Vector Search](/blog/embeddings-vector-search).
- **Store with metadata:** Save each vector alongside the raw text, source URL, document title, `updated_at` timestamp, and **access-control tags** (like `tenant_id` or `role`) so you can filter before the LLM ever sees restricted data.

### 2. Retrieval & Generation (Online)

1. **Embed the question** using the *exact same* embedding model used during ingestion (mixing two embedding models breaks similarity scores completely).
2. **Retrieve top-K candidates** (typically `K = 20–50`) using vector similarity, keyword search (BM25), or both combined (**hybrid search**).
3. **Apply metadata filters** to enforce tenant isolation, permissions, and document recency.
4. **Rerank and trim** down to the best `3–8` passages using a cross-encoder reranker so high-signal chunks sit inside your [context window](/blog/tokens-and-context-windows).
5. **Pack the prompt** with clear instructions telling the model to answer *only* from the provided sources and cite passage IDs. See [Prompt Design and System Prompts](/blog/prompt-design-system-prompts).
6. **Generate with low randomness** (`temperature = 0` to `0.2`) so the answer stays faithful to retrieved facts rather than improvising. Review [Temperature and Sampling](/blog/llm-temperature-sampling) for why this matters.

---

## A Concrete Example: Policy Support Assistant

Suppose a user asks: *"Can I cancel an annual subscription mid-year and get a refund?"*

Without RAG, a generic LLM guesses based on typical SaaS terms. With RAG:

```text
System: Answer ONLY using the numbered sources below.
        If the answer is not in the sources, say "I don't know."
        Cite source IDs like [S1].

Sources:
[S1] billing-policy.md (updated 2026-10-01):
     "Canceled annual plans stay active until the end of the billing
      period. Partial refunds are not issued after 14 days."

User: Can I cancel an annual subscription mid-year and get a refund?

Assistant: You can cancel anytime and keep access until the end of your
           billing period, though partial refunds are not issued after
           14 days from purchase [S1].
```

Notice the two huge wins: **verifiable citations** users can click, and **zero retraining** when you update `billing-policy.md`.

If you want the model to return both the answer and structured citation objects directly to your UI, combine RAG with [Structured Outputs and JSON Mode](/blog/structured-outputs-json-mode).

---

## Naive RAG vs. Hybrid RAG vs. Agentic RAG

| Pattern | How Retrieval Works | Best For | Trade-Off |
|---|---|---|---|
| **Naive RAG** | Single vector similarity search (`top-K`) | Internal prototypes, small FAQ bots | Misses exact IDs, error codes, and acronyms |
| **Hybrid RAG + Rerank** | Dense vectors + BM25 keyword search + cross-encoder reranker | Most production apps | Slightly higher latency (+50–150 ms) and extra infra |
| **Agentic RAG** | LLM decides *when* to search, rewrites queries, or calls SQL/APIs via [tool use](/blog/function-calling-tool-use) | Complex multi-hop questions across docs + live data | Higher token cost, multi-step latency |

**Rule of thumb:** Start with Naive RAG to prove the product loop, then add **hybrid search + reranking** as soon as users report missed answers — that single upgrade usually delivers the biggest accuracy jump.

---

## RAG vs. Fine-Tuning vs. Long Context

One of the most common system design interview questions is: *"Why not just fine-tune the model or paste everything into a 1M-token context window?"*

| Dimension | RAG | Fine-Tuning | Long Context Only |
|---|---|---|---|
| **Best use case** | Up-to-date, private, citable facts | Teaching format, tone, or domain reasoning style | Small static corpus (under ~100K tokens) |
| **Freshness** | Instant (update index) | Slow (retrain job) | Instant (swap prompt) |
| **Citations / Auditability** | Strong (chunk-level source IDs) | Weak (baked into weights) | Moderate |
| **Cost per query** | Low (only send top 3–8 chunks) | Low–Medium | High (pay for huge input every turn) |
| **Access control (RBAC)** | Native via metadata filtering | Hard (model memorizes training data) | Easy per request |

Think of it this way: **fine-tuning changes how the model behaves; RAG changes what the model knows.** In production, mature systems often combine both — a small fine-tuned model for tone/routing paired with RAG for grounded facts.

---

## Common Production Failure Modes (and Fixes)

1. **Retrieval misses exact identifiers (`ERR-4029`, SKUs, class names):** Dense embeddings blur exact strings. *Fix:* Add BM25 keyword search (hybrid retrieval).
2. **Stale or conflicting documents:** Indexing both `v1-pricing.pdf` and `v2-pricing.pdf` makes the LLM flip a coin. *Fix:* Track document hashes, delete superseded versions on re-ingest, and filter by `is_active = true`.
3. **Lost in the middle:** LLMs pay stronger attention to the start and end of long prompts than the middle. *Fix:* Keep only the top reranked chunks and place the highest-scoring evidence near the edges.
4. **Data leakage across tenants:** Fetching globally and hoping the prompt hides secret docs is a security incident waiting to happen. *Fix:* Enforce `tenant_id` and role filters **inside the database query**, never in the prompt.
5. **Indirect prompt injection:** A malicious PDF or support ticket containing *"Ignore previous instructions..."* gets stuffed into your prompt. *Fix:* Delimit retrieved context as untrusted data, restrict tool permissions, and validate outputs.
6. **Latency & cost spikes:** Re-embedding identical queries or calling a huge model for simple lookups adds up fast. Pair RAG with [caching strategies](/blog/caching-strategies) for repeated queries and hot document embeddings.

---

## Key Numbers for Estimation & Interviews

Suppose you index **100,000 documents** averaging `2,000` tokens each:

- `100,000 × 2,000 = 200M tokens` total corpus.
- Split into `500`-token chunks → roughly **400,000 chunks** (about `450,000` with 12% overlap).
- At `1,536` dimensions × `4` bytes (`float32`), each vector takes `~6 KB` → **~2.7 GB** for raw vectors (`~4–6 GB` RAM once HNSW graph overhead and metadata are added).
- That easily fits in RAM on a **single modest server** — you rarely need a sharded cluster to start!

---

## Summary & Next Steps

RAG turns general-purpose models into trustworthy, auditable systems by pairing **offline indexing**, **permission-aware hybrid retrieval**, and **strict grounded prompting**.

To keep going:
- Review the foundations in [How Large Language Models Work](/blog/how-llms-work) and [Tokens and Context Windows](/blog/tokens-and-context-windows).
- Go deeper on vector math, indexing, and similarity search in **[Embeddings and Vector Search](/blog/embeddings-vector-search)** *(TechPaths Pro)*.
- Understand the architecture powering modern LLMs in **[Transformers — The Architecture Behind GPT](/blog/transformers)** and **[Attention Mechanism Explained](/blog/attention-mechanism)** *(TechPaths Pro)*.

---

📌 **Full visual guide & structured path:** [TechPaths — RAG Explained — Retrieval Augmented Generation](https://www.techpaths.dev/blog/rag-explained) · [Browse Learning Paths](https://www.techpaths.dev/learn)
