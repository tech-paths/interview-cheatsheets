# Recursion — Think Like a Computer

> Recursion is one of the hardest concepts to grasp but once it clicks, it unlocks trees, graphs, dynamic programming and more.
> **Topic:** DSA · **Read time:** 10 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/recursion)**

## What is Recursion?

Recursion is when a function **calls itself** to solve a smaller version of the same problem.

Every recursive solution has two parts:
1. **Base case** — when to stop
2. **Recursive case** — break the problem down and call self


**Java:**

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

**Python:**

```python
def countdown(n: int) -> None:
    if n <= 0:  # base case
        print("Done!")
        return
    print(n)
    countdown(n - 1)  # recursive case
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



**Java:**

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

**Python:**

```python
def factorial(n: int) -> int:
    if n == 0:
        return 1  # base case
    return n * factorial(n - 1)  # recursive case

# factorial(3)
# = 3 * factorial(2)
# = 3 * 2 * factorial(1)
# = 3 * 2 * 1 * factorial(0)
# = 3 * 2 * 1 * 1 = 6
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

**Java:**

```java
public int fib(int n) {
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);
}
```

**Python:**

```python
def fib(n: int) -> int:
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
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

**Java:**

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

**Python:**

```python
def fib(n: int) -> int:
    def fib_memo(k: int, memo: dict[int, int]) -> int:
        if k in memo:
            return memo[k]
        if k <= 1:
            return k

        result = fib_memo(k - 1, memo) + fib_memo(k - 2, memo)
        memo[k] = result
        return result

    return fib_memo(n, {})
```


---

## Recursion Patterns

### Pattern 1 — Divide and Conquer
Split problem in half each time.

**Java:**

```java
public void mergeSort(int[] arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);      // sort left half
    mergeSort(arr, mid + 1, right); // sort right half
    merge(arr, left, mid, right);   // combine
}
```

**Python:**

```python
def merge_sort(arr: list[int], left: int, right: int) -> None:
    if left >= right:
        return
    mid = left + (right - left) // 2
    merge_sort(arr, left, mid)       # sort left half
    merge_sort(arr, mid + 1, right)  # sort right half
    merge(arr, left, mid, right)     # combine
```


### Pattern 2 — Tree Traversal

**Java:**

```java
public void inorder(TreeNode node) {
    if (node == null) return;     // base case
    inorder(node.left);           // left subtree
    System.out.println(node.val); // process
    inorder(node.right);          // right subtree
}
```

**Python:**

```python
def inorder(node: TreeNode | None) -> None:
    if node is None:
        return  # base case
    inorder(node.left)   # left subtree
    print(node.val)      # process
    inorder(node.right)  # right subtree
```


### Pattern 3 — Backtracking
Try all possibilities, undo if wrong.

**Java:**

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

**Python:**

```python
def permutations(arr: list[int], current: list[int], used: list[bool]) -> None:
    if len(current) == len(arr):
        print(current)
        return
    for i in range(len(arr)):
        if not used[i]:
            used[i] = True
            current.append(arr[i])  # choose
            permutations(arr, current, used)
            current.pop()           # undo (backtrack)
            used[i] = False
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


**Java:**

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

**Python:**

```python
# Not tail recursive — multiplication happens after return
def factorial(n: int) -> int:
    if n == 0:
        return 1
    return n * factorial(n - 1)  # multiply after recursive call


# Tail recursive — accumulator carries the result
def factorial_tail(n: int, acc: int = 1) -> int:
    if n == 0:
        return acc
    return factorial_tail(n - 1, n * acc)  # last operation is the call
```


Java and Python don't optimize tail recursion, but languages like Scala, Haskell, and Kotlin do.

---

## Time & Space Complexity of Recursive Trees

Recursive code hides cost inside the call tree. A fast way to compute complexity is:

- **Time complexity** ≈ `(number of calls) × (work per call)`
- **Space complexity** ≈ `(maximum call stack depth) × (extra space per frame)` — plus any memo table or output array.

| Pattern | Example | Branching | Depth | Time | Call-Stack Space |
|---|---|---|---|---|---|
| Linear recursion | Factorial, linked list reverse | 1 | n | O(n) | O(n) |
| Logarithmic | Binary search | 1 | log n | O(log n) | O(log n) |
| Divide & conquer | Merge sort | 2 | log n | O(n log n) | O(log n) |
| Naive Fibonacci | `fib(n-1) + fib(n-2)` | 2 | n | O(2ⁿ) | O(n) |
| Subsets / backtracking | Generate all subsets | 2 | n | O(n · 2ⁿ) | O(n) |
| Permutations | Arrange n distinct items | n shrinking | n | O(n · n!) | O(n) |

Notice the key distinction: naive `fib(n)` takes **exponential time** because it creates ~2ⁿ calls, yet its **space complexity is only O(n)** because only one root-to-leaf path lives on the call stack at a time. Review the fundamentals in [Big-O Notation](/blog/big-o-notation) and divide-and-conquer costs in [Sorting Algorithms](/blog/sorting-algorithms).

---

## Converting Recursion to Iteration

Whenever a tree or linked list can grow very deep (say 100,000+ nodes), Java can hit `StackOverflowError` because the default JVM thread stack is limited (typically ~1 MB). You can convert **any** recursion to iteration by moving the implicit call stack onto the heap with an explicit [stack](/blog/stacks).


**Java:**

```java
// Iterative inorder traversal — identical order to recursive inorder()
public List<Integer> inorderIterative(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;

    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {
            stack.push(curr);      // mimic descending into left subtree
            curr = curr.left;
        }
        curr = stack.pop();        // process current node
        result.add(curr.val);
        curr = curr.right;         // move to right subtree
    }

    return result;
}
```

**Python:**

```python
# Iterative inorder traversal — identical order to recursive inorder()
def inorder_iterative(root: TreeNode | None) -> list[int]:
    result: list[int] = []
    stack: list[TreeNode] = []
    curr = root

    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)  # mimic descending into left subtree
            curr = curr.left
        curr = stack.pop()      # process current node
        result.append(curr.val)
        curr = curr.right       # move to right subtree

    return result
```


Both versions run in **O(n) time** and **O(h) space** (where `h` is tree height), except the iterative version stores frames on the heap instead of the fixed JVM thread stack — making it safe for skewed trees of any size.

---

## Debugging Checklist for Recursive Solutions

When a recursive function returns the wrong answer or overflows the stack, walk through these four checks in order:

1. **Verify the base case first:** Does it trigger for the smallest valid inputs (`0`, `1`, `null`, empty string, single-element slice)? Trace `n = 0` and `n = 1` by hand before larger inputs.
2. **Confirm state strictly shrinks:** Every recursive call must move closer to the base case — e.g., `left` increases, `right` decreases, or a node moves to a child. Watch for `mid = (left + right) / 2` paired with `search(arr, mid, right)` which can loop forever when `right == left + 1`.
3. **Check for accidental shared mutation:** In backtracking, passing a single `List` means you must **undo** (`remove` last element) after the recursive call and **copy** (`new ArrayList<>(current)`) when storing a valid answer.
4. **Spot overlapping subproblems:** Draw the call tree for `n = 4` or `n = 5`. If the same arguments appear more than once, add memoization or switch to bottom-up [Dynamic Programming](/blog/dynamic-programming).

---

## Key Takeaway

- Every recursive function needs a **base case** and state that strictly moves toward it.
- Estimate cost using `(calls × work per call)` for time and `max stack depth` for space.
- Convert deep recursion to an explicit [stack](/blog/stacks) when `StackOverflowError` is a risk.
- Memoize overlapping subproblems to collapse exponential trees into linear or polynomial time.

**Continue learning:** Apply recursion to [Trees](/blog/trees), explore choice-and-undo templates in [Backtracking](/blog/backtracking), eliminate redundant calls in [Dynamic Programming](/blog/dynamic-programming), or see the big picture in [Coding Interview Algorithms Guide](/blog/coding-interview-algorithms-guide).

---

📌 **Full visual guide & structured path:** [TechPaths — Recursion — Think Like a Computer](https://www.techpaths.dev/blog/recursion) · [Browse Learning Paths](https://www.techpaths.dev/learn)
