# Recursion — Think Like a Computer

> Recursion is one of the hardest concepts to grasp but once it clicks, it unlocks trees, graphs, dynamic programming and more.
> **Topic:** DSA · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/recursion)**

## What is Recursion?

Recursion is when a function **calls itself** to solve a smaller version of the same problem.

Every recursive solution has two parts:
1. **Base case** — when to stop
2. **Recursive case** — break the problem down and call self

```java
public void countdown(int n) {
    if (n <= 0) {        // base case
        System.out.println("Done!");
        return;
    }
    System.out.println(n);
    countdown(n - 1);    // recursive case
}
```

---

## How the Call Stack Works


```mermaid
sequenceDiagram
    participant M as Main
    participant F3 as factorial(3)
    participant F2 as factorial(2)
    participant F1 as factorial(1)
    participant F0 as factorial(0)
    M->>F3: call factorial(3)
    F3->>F2: call factorial(2)
    F2->>F1: call factorial(1)
    F1->>F0: call factorial(0)
    F0-->>F1: return 1 base case
    F1-->>F2: return 1 times 1 = 1
    F2-->>F3: return 2 times 1 = 2
    F3-->>M: return 3 times 2 = 6
```


```java
public int factorial(int n) {
    if (n == 0) return 1;        // base case
    return n * factorial(n - 1); // recursive case
}

// factorial(3)
// = 3 * factorial(2)
// = 3 * 2 * factorial(1)
// = 3 * 2 * 1 * factorial(0)
// = 3 * 2 * 1 * 1 = 6
```

---

## The Three Laws of Recursion

1. Must have a **base case**
2. Must **move toward** the base case
3. Must **call itself**

Violate any of these and you get infinite recursion → stack overflow.

---

## Fibonacci — Naive vs Optimized

### Naive — O(2ⁿ)
```java
public int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```


```mermaid
graph TD
    F5[fib 5] --> F4[fib 4]
    F5 --> F3a[fib 3]
    F4 --> F3b[fib 3 - recalculated]
    F4 --> F2a[fib 2]
    F3a --> F2b[fib 2 - recalculated]
    F3a --> F1a[fib 1]
    style F3b fill:#ef4444,color:#fff
    style F2b fill:#ef4444,color:#fff
```


The red nodes are **recalculated** — massive waste.

### Memoized — O(n)
```java
public int fib(int n) {
    return fibMemo(n, new HashMap<>());
}

private int fibMemo(int n, Map<Integer, Integer> memo) {
    if (memo.containsKey(n)) return memo.get(n);
    if (n <= 1) return n;
    
    int result = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
    memo.put(n, result);
    return result;
}
```

---

## Recursion Patterns

### Pattern 1 — Divide and Conquer
Split problem in half each time.
```java
public void mergeSort(int[] arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);      // sort left half
    mergeSort(arr, mid + 1, right); // sort right half
    merge(arr, left, mid, right);   // combine
}
```

### Pattern 2 — Tree Traversal
```java
public void inorder(TreeNode node) {
    if (node == null) return;     // base case
    inorder(node.left);           // left subtree
    System.out.println(node.val); // process
    inorder(node.right);          // right subtree
}
```

### Pattern 3 — Backtracking
Try all possibilities, undo if wrong.
```java
public void permutations(int[] arr, List<Integer> current, boolean[] used) {
    if (current.size() == arr.length) {
        System.out.println(current);
        return;
    }
    for (int i = 0; i < arr.length; i++) {
        if (!used[i]) {
            used[i] = true;
            current.add(arr[i]);         // choose
            permutations(arr, current, used);
            current.remove(current.size() - 1); // undo (backtrack)
            used[i] = false;
        }
    }
}
```

---

## Recursion vs Iteration


```mermaid
graph LR
    subgraph Recursion[Recursion]
        R1[Elegant code]
        R2[Natural for trees and graphs]
        R3[Stack overhead]
        R4[Risk of stack overflow]
    end
    subgraph Iteration[Iteration]
        I1[More verbose]
        I2[Better performance]
        I3[No stack overhead]
        I4[Explicit stack needed for tree problems]
    end
    style Recursion fill:#dbeafe
    style Iteration fill:#d1fae5
```


**Rule of thumb:** Use recursion for trees/graphs/divide-and-conquer. Use iteration for simple loops.

---

## Tail Recursion

When the recursive call is the **last operation**, some languages optimize it to avoid stack growth.

```java
// Not tail recursive — multiplication happens after return
public int factorial(int n) {
    if (n == 0) return 1;
    return n * factorial(n - 1); // multiply after recursive call
}

// Tail recursive — accumulator carries the result
public int factorialTail(int n, int acc) {
    if (n == 0) return acc;
    return factorialTail(n - 1, n * acc); // last operation is the call
}
```

Java and Python don't optimize tail recursion, but languages like Scala, Haskell, and Kotlin do.

---

## Key Takeaway

- Every recursive function needs a **base case** and moves toward it
- Draw the call stack when debugging — it makes recursion visual
- Memoize overlapping subproblems to avoid exponential time
- Recursion is the foundation of trees, graphs, and dynamic programming

---

📌 **Full visual guide & structured path:** [TechPaths — Recursion — Think Like a Computer](https://www.techpaths.dev/blog/recursion) · [Browse Learning Paths](https://www.techpaths.dev/learn)
