# Big O Notation: Time & Space Complexity Guide

> Master Big O notation for your next DSA interview. Learn how to calculate time and space complexity with clear examples of O(1), O(n), O(n²), and O(log n).
> **Topic:** DSA · **Read time:** 9 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/big-o-notation)**

## What is Big O Notation?

Big O notation describes how the runtime or memory usage of an algorithm **grows relative to the input size**. It answers: "If I double the input, what happens to the time/memory?"

It focuses on the **worst case** and **dominant terms** — we drop constants and lower-order terms.

```
f(n) = 3n² + 5n + 100  →  O(n²)
```

---

## Why It Matters

Two solutions can both be "correct" but one might take 1ms and the other 10 minutes on large inputs. Big O helps you reason about this before writing a single line of code.

---

## Common Complexities


```mermaid
graph LR
    O1[O of 1 - Constant] --> OlogN[O of log N - Logarithmic]
    OlogN --> ON[O of N - Linear]
    ON --> ONlogN[O of N log N - Linearithmic]
    ONlogN --> ON2[O of N squared - Quadratic]
    ON2 --> O2N[O of 2 to N - Exponential]
    O2N --> ONF[O of N factorial]
    style O1 fill:#10b981,color:#fff
    style OlogN fill:#3b82f6,color:#fff
    style ON fill:#6366f1,color:#fff
    style ONlogN fill:#f59e0b,color:#fff
    style ON2 fill:#ef4444,color:#fff
    style O2N fill:#dc2626,color:#fff
    style ONF fill:#7f1d1d,color:#fff
```


### O(1) — Constant
Runtime doesn't change regardless of input size.

**Java:**

```java
public int getFirst(int[] arr) {
    return arr[0];  // always one operation
}
```

**Python:**

```python
def get_first(arr: list[int]) -> int:
    return arr[0]  # always one operation
```


### O(log n) — Logarithmic
Input is halved each step. Very efficient.

**Java:**

```java
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) return mid;
        else if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

**Python:**

```python
def binary_search(arr: list[int], target: int) -> int:
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```


### O(n) — Linear
One operation per element.

**Java:**

```java
public int findMax(int[] arr) {
    int maxVal = arr[0];
    for (int num : arr) {       // n iterations
        if (num > maxVal) {
            maxVal = num;
        }
    }
    return maxVal;
}
```

**Python:**

```python
def find_max(arr: list[int]) -> int:
    max_val = arr[0]
    for num in arr:  # n iterations
        if num > max_val:
            max_val = num
    return max_val
```


### O(n log n) — Linearithmic
Typical of efficient sorting algorithms.

**Java:**

```java
// Merge sort, heap sort, Java's Arrays.sort()
Arrays.sort(arr);  // O(n log n)
```

**Python:**

```python
# Merge sort, heap sort, Python's list.sort() (Timsort)
arr.sort()  # O(n log n)
```


### O(n²) — Quadratic
Nested loops over the same input.

**Java:**

```java
public void bubbleSort(int[] arr) {
    for (int i = 0; i < arr.length; i++) {           // n
        for (int j = 0; j < arr.length - 1; j++) {   // n
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}
```

**Python:**

```python
def bubble_sort(arr: list[int]) -> None:
    n = len(arr)
    for i in range(n):          # n
        for j in range(n - 1):  # n
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
```


### O(2ⁿ) — Exponential
Each step doubles the work. Avoid for large inputs.

**Java:**

```java
public int fibonacci(int n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);  // two recursive calls each time
}
```

**Python:**

```python
def fibonacci(n: int) -> int:
    if n <= 1:
        return n
    return fibonacci(n - 1) + fibonacci(n - 2)  # two recursive calls each time
```


---

## How to Calculate Big O

### Rule 1 — Drop constants
```
O(2n) → O(n)
O(500) → O(1)
```

### Rule 2 — Drop lower-order terms
```
O(n² + n) → O(n²)
O(n + log n) → O(n)
```

### Rule 3 — Different inputs = different variables

**Java:**

```java
public void func(int[] a, int[] b) {
    for (int x : a) {   // O(a)
        System.out.println(x);
    }
    for (int y : b) {   // O(b)
        System.out.println(y);
    }
}
// Total: O(a + b), NOT O(n)
```

**Python:**

```python
def func(a: list[int], b: list[int]) -> None:
    for x in a:  # O(a)
        print(x)
    for y in b:  # O(b)
        print(y)
# Total: O(a + b), NOT O(n)
```


### Rule 4 — Nested loops multiply

**Java:**

```java
for (int i : arr) {      // O(n)
    for (int j : arr) {  // O(n)
        // ...           // O(n²) total
    }
}
```

**Python:**

```python
for i in arr:      # O(n)
    for j in arr:  # O(n)
        ...        # O(n²) total
```


---

## Space Complexity

Space complexity measures **extra memory** used (not counting the input itself).


**Java:**

```java
public int sumList(int[] arr) {
    int total = 0;          // O(1) space — just one variable
    for (int n : arr) {
        total += n;
    }
    return total;
}

public List<Integer> doubleList(int[] arr) {
    List<Integer> result = new ArrayList<>();  // O(n) space — new list relative to input
    for (int n : arr) {
        result.add(n * 2);
    }
    return result;
}
```

**Python:**

```python
def sum_list(arr: list[int]) -> int:
    total = 0  # O(1) space — just one variable
    for n in arr:
        total += n
    return total


def double_list(arr: list[int]) -> list[int]:
    result: list[int] = []  # O(n) space — new list relative to input
    for n in arr:
        result.append(n * 2)
    return result
```


---

## Amortized, Average & Best-Case Complexity

Interviewers almost always ask for **worst-case** Big O, yet three related terms show up constantly:

- **Best case (Ω):** Input is already ideal (e.g., linear search hits index `0` → O(1)).
- **Average case (Θ):** Expected cost over typical inputs (e.g., Hash Table lookup → O(1), QuickSort → O(n log n)).
- **Amortized:** Occasional expensive steps averaged across a sequence of cheap ones. Appending to a Java `ArrayList` normally takes O(1), occasionally copies the entire backing array in O(n) when full, and **averages to O(1) amortized per append** because capacity doubles each time.

---

## Real-World Input Size Cheat Sheet (Interview Rule of Thumb)

As a rough estimate, a typical interview judge executes **~10⁷ to 10⁸ simple operations per second**. Use the problem constraint `n` to reverse-engineer the target complexity before coding:

| Input constraint `n` | Target Big O | Typical Algorithm / Pattern |
|---|---|---|
| `n <= 20` | O(2ⁿ) or O(n!) | Backtracking, brute-force subsets/permutations |
| `n <= 500` | O(n³) | Floyd-Warshall, 3-loop DP |
| `n <= 5,000` | O(n²) | Nested loops, simple DP |
| `n <= 200,000` | O(n log n) | Sorting, heap, divide & conquer |
| `n <= 1,000,000` | O(n) | Hash map, two pointers, sliding window |
| `n <= 10⁹` or higher | O(log n) or O(1) | [Binary search](/blog/binary-search), math formula |

---

## Common Complexity Traps in Interviews

1. **Hidden string concatenation loops:** In Java, `s += ch` inside a loop copies the entire immutable `String` every iteration — turning what looks like O(n) into **O(n²)**. Use `StringBuilder` to keep it O(n).
2. **Forgetting recursion stack space:** A recursive function with zero extra lists still consumes **O(depth)** call-stack space. Balanced trees use O(log n); skewed trees or naive linear [recursion](/blog/recursion) use O(n).
3. **Treating `Arrays.sort()` as O(1) space:** Sorting uses extra stack/buffer memory — O(log n) to O(n) depending on algorithm and object vs primitive arrays. See [Sorting Algorithms](/blog/sorting-algorithms).
4. **Assuming `list.contains()` or `remove(0)` is free:** On an `ArrayList`, both scan/shift elements in **O(n)**. Put a `contains()` inside a loop and you silently wrote O(n²); swap in a `HashSet` (see [Hash Tables](/blog/hash-tables)) for O(1) average lookup.
5. **Saying "O(n) space" without clarifying output vs auxiliary space:** Always separate the required return array from the extra data structures you allocate — interviewers notice this precision immediately.
6. **Misreading nested loops with dependent bounds:** `for (i = 0..n) for (j = i+1..n)` still runs `n(n-1)/2` steps → **O(n²)**. Conversely, a sliding window or two-pointer `while` loop nested inside a `for` loop where each index moves forward once is **O(n)** total.

---

## Cheat Sheet

| Operation | Array | Linked List | Hash Table | Balanced BST |
|---|---|---|---|---|
| Access | O(1) | O(n) | O(1) avg | O(log n) |
| Search | O(n) | O(n) | O(1) avg | O(log n) |
| Insert | O(n) | O(1) at head/ref | O(1) avg | O(log n) |
| Delete | O(n) | O(1) with ref | O(1) avg | O(log n) |

*(Note: An **unbalanced** BST degrades to O(n) — always mention "balanced" in interviews.)*

---

## Key Takeaway

- Big O describes **growth rate**, not exact milliseconds — drop constants and lower-order terms.
- Always check **input constraints** first; `n = 10⁵` immediately rules out O(n²).
- Don't forget **hidden costs** like string concatenation, `remove(0)`, and recursion stack depth.
- Space and time are almost always a trade-off — [Hash Tables](/blog/hash-tables) and [Dynamic Programming](/blog/dynamic-programming) spend O(n) memory to kill repeated work.

**Continue learning:** Compare core structures in [Arrays](/blog/arrays), [Linked Lists](/blog/linked-lists), and [Hash Tables](/blog/hash-tables), or browse the full prep maps in [Top Data Structures for Interviews](/blog/top-data-structures-interviews) and [Coding Interview Algorithms Guide](/blog/coding-interview-algorithms-guide).

---

📌 **Full visual guide & structured path:** [TechPaths — Big O Notation: Time & Space Complexity Guide](https://www.techpaths.dev/blog/big-o-notation) · [Browse Learning Paths](https://www.techpaths.dev/learn)
