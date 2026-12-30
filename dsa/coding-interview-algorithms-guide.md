# Algorithms for Coding Interviews — Complete Pattern Guide

> Master the core algorithm patterns that solve the vast majority of coding interview problems — with a constraint-to-complexity cheat sheet, decision flowchart, and links to every deep dive.
> **Topic:** DSA · **Read time:** 6 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/coding-interview-algorithms-guide)**

## Stop Memorizing 500 Solutions — Learn 9 Patterns

Strong interview candidates do not memorize 500 LeetCode solutions. They read the problem statement, check the input constraint **`n`**, spot which of **9 core algorithm patterns** fits, and adapt a clean template.

If you need a refresher on the structures these algorithms operate on, bookmark [Top 10 Data Structures for Coding Interviews](/blog/top-data-structures-interviews) alongside this guide.

---

## Constraint → Time Complexity Cheat Sheet

One of the fastest interview shortcuts is reading the maximum input size `n` and ruling out slow approaches instantly:

| Input Size (`n`) | Safe Target Complexity | Typical Pattern |
|---|---|---|
| `n <= 20` | `O(2^n)` or `O(n!)` | [Backtracking](/blog/backtracking), subsets, permutations |
| `n <= 500` | `O(n³)` | 3D DP, Floyd-Warshall |
| `n <= 5,000` | `O(n²)` | Nested loops, 2D [Dynamic Programming](/blog/dynamic-programming) |
| `n <= 200,000` | `O(n log n)` | [Sorting](/blog/sorting-algorithms), [Binary Search](/blog/binary-search), Heaps |
| `n <= 1,000,000` | `O(n)` | [Two Pointers](/blog/two-pointers), [Sliding Window](/blog/sliding-window), Hash Map |
| `n > 10⁷` | `O(log n)` or `O(1)` | [Binary Search](/blog/binary-search), math, bit tricks |

*(Always confirm Big-O rules with [Big O Notation — Time and Space Complexity](/blog/big-o-notation).)*

---

## Visual Pattern-Selection Flowchart


```mermaid
flowchart TD
    Q["Read Problem Statement"] --> Sorted{"Sorted array or monotonic answer?"}
    Sorted -->|"Yes - find value or boundary"| BS["Binary Search O(log n)"]
    Sorted -->|"Yes - pairs or duplicates"| TP["Two Pointers O(n)"]
    Sorted -->|No| Sub{"Contiguous subarray or substring?"}
    Sub -->|Yes| SW["Sliding Window O(n)"]
    Sub -->|No| Graph{"Grid tree or graph traversal?"}
    Graph -->|"Shortest unweighted or levels"| BFS["BFS"]
    Graph -->|"All paths or components"| DFS["DFS"]
    Graph -->|No| Opt{"Optimization or counting ways?"}
    Opt -->|"Local choice always optimal"| GR["Greedy"]
    Opt -->|"Overlapping subproblems"| DP["Dynamic Programming"]
    Opt -->|"Generate all valid configs"| BT["Backtracking"]
```


---

## The 9 Essential Interview Algorithm Patterns

### 1. Recursion (The Mental Foundation)
Breaking a problem into a **smaller version of itself** plus a clear base case. Nearly every tree, graph, backtracking, and top-down DP solution builds on clean recursive thinking.
- **Watch out for:** Missing base cases, stack overflow on deep inputs, and exponential recomputation without memoization.
- **Deep dive:** [Recursion — Think Like a Computer](/blog/recursion) *(Free)*

### 2. Binary Search (Far Beyond Sorted Arrays)
Eliminates half the search space every step (`O(log n)`). The senior interview leap is **binary search on the answer space** — whenever a condition flips monotonically from `false` → `true` (e.g. minimum shipping capacity, eating speed, or split-array max sum).
- **Watch out for:** Off-by-one loop conditions (`lo < hi` vs `lo <= hi`) and integer overflow on `(lo + hi) / 2` (use `lo + Math.floor((hi - lo) / 2)`).
- **Deep dive:** [Binary Search — Beyond the Basics](/blog/binary-search) *(Free)*

### 3. Sorting Algorithms
Sorting in `O(n log n)` often unlocks a trivial `O(n)` follow-up pass — interval merging, duplicate detection, greedy scheduling, and two-pointer sums all become straightforward after sorting.
- **Key facts to know:** Merge Sort is stable (`O(n)` extra space); Quick Sort is fast in-place on average (`O(n²)` worst case); Counting/Radix Sort hits `O(n)` for bounded integer ranges.
- **Deep dive:** [Sorting Algorithms — Bubble to Quick Sort](/blog/sorting-algorithms) *(Free)*

### 4. Two Pointers
Two indices moving toward each other (or at different speeds: slow/fast) to process pairs, partitions, or linked list cycles in `O(n)` time and `O(1)` extra space.
- **Trigger phrases:** *"sorted array pair summing to target"*, *"remove duplicates in-place"*, *"palindrome"*, *"linked list cycle"*.
- **Deep dive:** **[Two Pointers Technique](/blog/two-pointers)** *(TechPaths Pro)*

### 5. Sliding Window
Maintains a dynamic `[left, right]` range over contiguous arrays or strings, expanding right and shrinking left only when an invariant breaks — turning `O(n²)` substring checks into a single `O(n)` pass.
- **Trigger phrases:** *"longest substring without repeating characters"*, *"minimum window"*, *"subarray of size k"*.
- **Deep dive:** **[Sliding Window Technique](/blog/sliding-window)** *(TechPaths Pro)*

### 6. BFS & DFS (Graph and Tree Traversal)
- **BFS (Queue):** Explores ring-by-ring — always finds the **shortest path** in unweighted graphs and grids.
- **DFS (Stack / Recursion):** Dives deep first — ideal for connected components, cycle detection, topological sort, and exhaustive path exploration.
- **Watch out for:** Always mark nodes **`visited` when enqueuing** (BFS), not when popping, or the same node gets added repeatedly.
- **Deep dive:** **[BFS and DFS — Graph Traversal](/blog/bfs-dfs)** *(TechPaths Pro)*

### 7. Dynamic Programming (DP)
Reuses answers to overlapping subproblems instead of recomputing them. Follow the exact 4-step habit in every interview:
1. Define the **state** (`dp[i]` or `dp[i][j]`) in plain English.
2. Write the **recurrence transition**.
3. Set the **base cases**.
4. Decide **memoization (top-down)** vs **tabulation (bottom-up)** — and compress space if only the previous row is needed.
- **Trigger phrases:** *"count number of ways"*, *"minimum/maximum cost"*, *"can we partition"*, *"longest common subsequence"*.
- **Deep dive:** **[Dynamic Programming — From Zero to Hero](/blog/dynamic-programming)** *(TechPaths Pro)*

### 8. Greedy Algorithms
Commits to the locally best choice at each step without backtracking. Faster and simpler than DP (`O(n log n)` or `O(n)`) — **when it is actually correct**.
- **Critical interview habit:** Always briefly explain *why* the greedy choice cannot hurt a future step (exchange argument or counterexample check). Classic wins: interval scheduling, jump game, Huffman coding.
- **Deep dive:** **[Greedy Algorithms](/blog/greedy-algorithms)** *(TechPaths Pro)*

### 9. Backtracking
Explores a decision tree systematically: **choose → explore → unchoose**. Add pruning checks early to skip invalid branches before wasting recursive calls.
- **Trigger phrases:** *"generate all subsets/permutations/combinations"*, *"N-Queens"*, *"Sudoku solver"*, *"word search"*.
- **Deep dive:** **[Backtracking](/blog/backtracking)** *(TechPaths Pro)*

---

## Side-by-Side Comparison: Greedy vs. DP vs. Backtracking

| Strategy | Explores | Reuses Subproblems? | Typical Speed | Classic Example |
|---|---|---|---|---|
| **Greedy** | Single best branch | No | `O(n)`–`O(n log n)` | Meeting rooms / interval scheduling |
| **Dynamic Programming** | All reachable states (cached) | Yes | `O(n)`–`O(n²)` | Coin change, knapsack, edit distance |
| **Backtracking** | All valid combinations | No | Exponential (`O(2^n)`) | Subsets, permutations, Sudoku |

---

## Your 5-Step Interview Execution Playbook

1. **Clarify edge cases first:** empty input, duplicates, negative numbers, integer overflow, disconnected graphs.
2. **State the brute force + Big-O** in 20 seconds so you always have a working baseline.
3. **Spot the pattern** using the flowchart & constraint table above, then name the exact data structure from [Top 10 Data Structures](/blog/top-data-structures-interviews).
4. **Dry-run on a small example** *before* coding — catching an index bug on paper saves 10 minutes.
5. **Trace time and space complexity** out loud after coding (including recursion stack space!).

---

📌 **Full visual guide & structured path:** [TechPaths — Algorithms for Coding Interviews — Complete Pattern Guide](https://www.techpaths.dev/blog/coding-interview-algorithms-guide) · [Browse Learning Paths](https://www.techpaths.dev/learn)
