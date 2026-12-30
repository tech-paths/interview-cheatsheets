# TechPaths — Engineering Interview Cheatsheets

Free, diagram-first visual cheatsheets covering **System Design**, **DSA**, **AI / ML**, and **Cloud & DevOps**.

All diagrams use native Mermaid so they render directly on GitHub.

🔗 **Full platform & structured learning paths:** [techpaths.dev](https://www.techpaths.dev)

```mermaid
flowchart LR
  Start([Start]) --> SD[System Design]
  Start --> DSA[DSA]
  Start --> AI[AI / ML]
  Start --> Cloud[Cloud & DevOps]
  SD --> Ready([Interview Ready])
  DSA --> Ready
  AI --> Ready
  Cloud --> Ready
```

## System Design (12 cheatsheets)

| Guide | Summary | Read |
|---|---|---|
| [Back-of-the-Envelope Estimation](./system-design/back-of-envelope-estimation.md) | Every system design interview requires estimation. Learn the numbers, the method, and how to confidently estimate scale for any system. | 7 min read |
| [DNS — How Domain Name System Works](./system-design/dns-explained.md) | DNS is the phonebook of the internet. Understanding how it works is essential for system design — from latency to failover to global load balancing. | 6 min read |
| [CDN — How Content Delivery Networks Work](./system-design/cdn-explained.md) | CDNs are one of the most impactful performance optimizations you can make. Learn how they work, what they cache, and when to use them. | 7 min read |
| [Caching Strategies — Where and How to Cache](./system-design/caching-strategies.md) | Caching is the single most effective way to improve system performance. Learn the strategies, patterns, and trade-offs you need to know. | 6 min read |
| [Load Balancing in System Design: Algorithms and Architecture Patterns](./system-design/load-balancing.md) | Discover how load balancers scale distributed systems. Learn core load balancing algorithms like Round Robin, Least Connections, and Consistent Hashing. | 6 min read |
| [SQL vs NoSQL Databases: Which Should You Choose for System Design?](./system-design/sql-vs-nosql.md) | A complete guide to choosing between relational (SQL) and non-relational (NoSQL) databases. Compare ACID vs BASE, scaling strategies, and real-world database examples. | 6 min read |
| [ACID vs BASE](./system-design/acid-vs-base.md) | ACID and BASE are two opposing models for database transactions. Learn what each guarantees, where they apply, and how to choose between them. | 7 min read |
| [CAP Theorem Explained Simply: CP vs AP in Distributed Systems](./system-design/cap-theorem.md) | Struggling with the CAP theorem? Learn why you must choose between Consistency and Availability (CP vs AP), with real-world database examples like Cassandra and MongoDB. | 6 min read |
| [Availability and Reliability](./system-design/availability-and-reliability.md) | What availability and reliability mean in distributed systems, how to measure them, and the patterns used to achieve high availability. | 6 min read |
| [Latency vs Throughput](./system-design/latency-vs-throughput.md) | Two of the most important performance metrics in system design — what they mean, how they differ, and how to optimize for each. | 6 min read |
| [Scalability: Vertical vs Horizontal Scaling](./system-design/scalability-vertical-vs-horizontal.md) | Understand the two core approaches to scaling systems — vertical and horizontal — and when to use each in real-world architectures. | 6 min read |
| [System Design Interview Basics: A Beginner's Guide to Architecture](./system-design/introduction-to-system-design.md) | Master the core building blocks of system design. Learn horizontal vs vertical scaling, load balancing, and everything you need to ace your next engineering interview. | 6 min read |

## DSA (11 cheatsheets)

| Guide | Summary | Read |
|---|---|---|
| [Top 10 Data Structures for Coding Interviews](./dsa/top-data-structures-interviews.md) | A visual, interview-focused guide to the 10 data structures every software engineer must know — with a selection flowchart, Big-O cheat sheet, problem triggers, and study order. | 6 min read |
| [Algorithms for Coding Interviews — Complete Pattern Guide](./dsa/coding-interview-algorithms-guide.md) | Master the core algorithm patterns that solve the vast majority of coding interview problems — with a constraint-to-complexity cheat sheet, decision flowchart, and links to every deep dive. | 6 min read |
| [Strings — Manipulation and Patterns](./dsa/strings.md) | Strings are in almost every coding interview. Master the core techniques — sliding window, two pointers, hashing — and you'll handle any string problem. | 6 min read |
| [Sorting Algorithms — Bubble to Quick Sort](./dsa/sorting-algorithms.md) | Every developer should understand sorting algorithms — not just to use them, but to understand the trade-offs that apply to all algorithm design. | 7 min read |
| [Binary Search — Beyond the Basics](./dsa/binary-search.md) | Binary search is more than just searching a sorted array. It's a thinking pattern that applies to a huge range of problems. | 7 min read |
| [Queues — FIFO, Deque and Priority Queue](./dsa/queues.md) | Queues power BFS, task scheduling, and rate limiting. Learn the three types of queues and when to use each. | 8 min read |
| [Stacks — LIFO and Real-World Uses](./dsa/stacks.md) | Stacks are everywhere — your browser's back button, function call management, undo/redo. Learn how they work and how to use them to solve problems. | 7 min read |
| [Linked Lists — Singly and Doubly](./dsa/linked-lists.md) | Linked lists are the gateway to understanding pointers, dynamic memory, and how more complex data structures like stacks and queues are built. | 7 min read |
| [Recursion — Think Like a Computer](./dsa/recursion.md) | Recursion is one of the hardest concepts to grasp but once it clicks, it unlocks trees, graphs, dynamic programming and more. | 7 min read |
| [Arrays — The Foundation of Data Structures](./dsa/arrays.md) | Arrays are the most fundamental data structure. Master them and you'll solve 40% of coding interview problems. | 6 min read |
| [Big O Notation Explained: Time and Space Complexity for Coding Interviews](./dsa/big-o-notation.md) | Master Big O notation for your next DSA interview. Learn how to calculate time and space complexity with clear examples of O(1), O(n), O(n²), and O(log n). | 7 min read |

## AI / ML (11 cheatsheets)

| Guide | Summary | Read |
|---|---|---|
| [RAG Explained — Retrieval Augmented Generation](./ai/rag-explained.md) | How Retrieval Augmented Generation (RAG) connects LLMs to your private, up-to-date data. Learn the full ingestion and query pipeline, RAG vs fine-tuning vs long context, failure modes, and production architecture. | 8 min read |
| [Function Calling and Tool Use](./ai/function-calling-tool-use.md) | Function calling lets LLMs interact with the real world — calling APIs, querying databases, running code. It's the foundation of AI agents. | 6 min read |
| [Structured Outputs and JSON Mode](./ai/structured-outputs-json-mode.md) | Getting LLMs to return reliable, parseable data is critical for production applications. Learn how structured outputs and JSON mode work. | 5 min read |
| [Controlling LLM Output — Temperature and Sampling](./ai/llm-temperature-sampling.md) | Temperature and top-p sampling control how creative or deterministic an LLM's output is. Understanding them helps you get consistent, predictable results. | 6 min read |
| [Prompt Design and System Prompts](./ai/prompt-design-system-prompts.md) | The quality of your prompt determines the quality of the output. Learn how to design effective prompts and use system prompts to control LLM behaviour. | 5 min read |
| [Tokens and Context Windows](./ai/tokens-and-context-windows.md) | Tokens are the currency of LLMs. Understanding how tokenization works and what context windows mean is essential for building with AI. | 5 min read |
| [How Large Language Models Work](./ai/how-llms-work.md) | LLMs power ChatGPT, Claude, and Gemini. Here's a clear explanation of how they actually work — from tokenization to generation. | 6 min read |
| [What is a Neural Network?](./ai/neural-networks.md) | Neural networks are the engine behind modern AI. Here's how they actually work — from a single neuron to deep networks that power GPT. | 7 min read |
| [Supervised vs Unsupervised vs Reinforcement Learning](./ai/ml-learning-types.md) | The three fundamental paradigms of machine learning — what they are, how they differ, and which real-world problems each one solves. | 7 min read |
| [Machine Learning vs Deep Learning vs AI](./ai/ml-vs-dl-vs-ai.md) | These three terms are used interchangeably but they mean very different things. Here's a clear breakdown with real examples. | 6 min read |
| [What is Artificial Intelligence?](./ai/what-is-ai.md) | A clear, no-hype explanation of what AI actually is, how it works, and why it matters for every software engineer today. | 5 min read |

## Cloud & DevOps (6 cheatsheets)

| Guide | Summary | Read |
|---|---|---|
| [Kubernetes — Container Orchestration](./cloud/kubernetes-explained.md) | Kubernetes is the standard for running containers at scale. Learn what it is, how it works, and the core concepts every developer should know. | 7 min read |
| [Docker Explained — Containers from Scratch](./cloud/docker-explained.md) | Docker solved the 'works on my machine' problem. Learn how containers work, why they matter, and how to use them effectively. | 6 min read |
| [How the Internet Works — HTTP, TCP/IP](./cloud/how-internet-works.md) | Every web request travels through multiple layers of protocols. Understanding this makes you a better developer and helps you debug network issues. | 7 min read |
| [AWS Core Services Overview](./cloud/aws-core-services.md) | AWS has 200+ services but you only need to know about 15 to build most applications. Here's the essential map of AWS. | 7 min read |
| [IaaS vs PaaS vs SaaS Explained](./cloud/iaas-paas-saas.md) | IaaS, PaaS, and SaaS are the three layers of cloud services. Understanding the difference helps you choose the right tool and have better architecture conversations. | 6 min read |
| [What is Cloud Computing?](./cloud/what-is-cloud-computing.md) | Cloud computing is the foundation of modern software infrastructure. Learn what it is, why it exists, and how it changed the way we build software. | 6 min read |

---

## Staying Updated
- Star this repo to bookmark these cheatsheets for interview prep.
- Explore interactive articles & structured learning paths at **[techpaths.dev](https://www.techpaths.dev/learn)**.

## License
MIT © TechPaths
