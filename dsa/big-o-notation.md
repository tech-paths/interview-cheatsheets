# Big O Notation Explained: Time and Space Complexity for Coding Interviews

> Master Big O notation for your next DSA interview. Learn how to calculate time and space complexity with clear examples of O(1), O(n), O(n²), and O(log n).
> **Topic:** DSA · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/big-o-notation)**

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
```java
public int getFirst(int[] arr) {
    return arr[0];  // always one operation
}
```

### O(log n) — Logarithmic
Input is halved each step. Very efficient.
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

### O(n) — Linear
One operation per element.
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

### O(n log n) — Linearithmic
Typical of efficient sorting algorithms.
```java
// Merge sort, heap sort, Java's Arrays.sort()
Arrays.sort(arr);  // O(n log n)
```

### O(n²) — Quadratic
Nested loops over the same input.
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

### O(2ⁿ) — Exponential
Each step doubles the work. Avoid for large inputs.
```java
public int fibonacci(int n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);  // two recursive calls each time
}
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

### Rule 4 — Nested loops multiply
```java
for (int i : arr) {      // O(n)
    for (int j : arr) {  // O(n)
        // ...           // O(n²) total
    }
}
```

---

## Space Complexity

Space complexity measures **extra memory** used (not counting the input itself).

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

---

## Cheat Sheet

| Operation | Array | Linked List | Hash Table | BST |
|---|---|---|---|---|
| Access | O(1) | O(n) | O(1) | O(log n) |
| Search | O(n) | O(n) | O(1) | O(log n) |
| Insert | O(n) | O(1) | O(1) | O(log n) |
| Delete | O(n) | O(1) | O(1) | O(log n) |

---

## Key Takeaway

- Big O describes growth rate, not exact time
- Always aim for O(1) or O(log n) where possible
- O(n²) is usually a red flag — look for a better approach
- Space and time complexity are often trade-offs

---

📌 **Full visual guide & structured path:** [TechPaths — Big O Notation Explained: Time and Space Complexity for Coding Interviews](https://www.techpaths.dev/blog/big-o-notation) · [Browse Learning Paths](https://www.techpaths.dev/learn)
