# Arrays — The Foundation of Data Structures

> Arrays are the most fundamental data structure. Master them and you'll solve 40% of coding interview problems.
> **Topic:** DSA · **Read time:** 8 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/arrays)**

## What is an Array?

An array is a **contiguous block of memory** storing elements of the same type, accessed by index.


**Java:**

```java
int[] arr = {10, 20, 30, 40, 50};
//           0    1   2   3   4   ← indices
```

**Python:**

```python
arr = [10, 20, 30, 40, 50]
#       0   1   2   3   4   ← indices
```


Because elements are stored contiguously, accessing any element by index is **O(1)** — the CPU can jump directly to `base_address + index * element_size`.

---

## Core Operations


```mermaid
graph TD
    Array[Array Operations] --> Access[Access by index - O of 1]
    Array --> Search[Search - O of N]
    Array --> Insert[Insert at end - O of 1 amortized]
    Array --> InsertMid[Insert at middle - O of N]
    Array --> Delete[Delete at end - O of 1]
    Array --> DeleteMid[Delete at middle - O of N]
    style Array fill:#6366f1,color:#fff
    style Access fill:#10b981,color:#fff
    style Insert fill:#10b981,color:#fff
    style Delete fill:#10b981,color:#fff
    style Search fill:#f59e0b,color:#fff
    style InsertMid fill:#ef4444,color:#fff
    style DeleteMid fill:#ef4444,color:#fff
```


### Access — O(1)

**Java:**

```java
arr[2];   // direct access, always instant
```

**Python:**

```python
arr[2]  # direct access, always instant
```


### Search — O(n)

**Java:**

```java
public int linearSearch(int[] arr, int target) {
    for (int i = 0; i < arr.length; i++) {
        if (arr[i] == target) {
            return i;
        }
    }
    return -1;
}
```

**Python:**

```python
def linear_search(arr: list[int], target: int) -> int:
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1
```


### Insert at middle — O(n)
Inserting shifts all elements to the right.

**Java:**

```java
list.add(2, 99);  // shifts list.get(2), list.get(3)... right
```

**Python:**

```python
arr.insert(2, 99)  # shifts arr[2], arr[3]... right
```


### Delete at middle — O(n)
Deleting shifts all elements to the left.

**Java:**

```java
list.remove(2);  // shifts list.get(3), list.get(4)... left
```

**Python:**

```python
arr.pop(2)  # shifts arr[3], arr[4]... left
```


---

## Static vs Dynamic Arrays


```mermaid
graph LR
    subgraph Static[Static Array - Fixed size]
        S1[Size fixed at creation]
        S2[No resizing]
        S3[C arrays, Java int array]
    end
    subgraph Dynamic[Dynamic Array - Resizable]
        D1[Starts with capacity]
        D2[Doubles when full]
        D3[Python list, Java ArrayList]
    end
    style Static fill:#dbeafe
    style Dynamic fill:#d1fae5
```


Dynamic arrays (Python lists, Java ArrayList) **double in size** when full — this makes append O(1) amortized even though occasional resizes are O(n).

---

## Two Pointers — The Most Important Array Pattern

Two pointers is used in ~30% of array interview problems.

### Pattern 1 — Opposite ends

**Java:**

```java
public int[] twoSumSorted(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    while (left < right) {
        int total = arr[left] + arr[right];
        if (total == target) {
            return new int[]{left, right};
        } else if (total < target) {
            left++;
        } else {
            right--;
        }
    }
    return new int[]{};
}
```

**Python:**

```python
def two_sum_sorted(arr: list[int], target: int) -> list[int]:
    left, right = 0, len(arr) - 1
    while left < right:
        total = arr[left] + arr[right]
        if total == target:
            return [left, right]
        if total < target:
            left += 1
        else:
            right -= 1
    return []
```


### Pattern 2 — Fast and slow (Floyd's)

**Java:**

```java
public int removeDuplicates(int[] arr) {
    if (arr.length == 0) return 0;
    int slow = 0;
    for (int fast = 1; fast < arr.length; fast++) {
        if (arr[fast] != arr[slow]) {
            slow++;
            arr[slow] = arr[fast];
        }
    }
    return slow + 1;
}
```

**Python:**

```python
def remove_duplicates(arr: list[int]) -> int:
    if not arr:
        return 0
    slow = 0
    for fast in range(1, len(arr)):
        if arr[fast] != arr[slow]:
            slow += 1
            arr[slow] = arr[fast]
    return slow + 1
```


---

## Sliding Window — Second Most Important Pattern


**Java:**

```java
public int maxSumSubarray(int[] arr, int k) {
    // Find max sum of any subarray of size k
    int windowSum = 0;
    for (int i = 0; i < k; i++) {
        windowSum += arr[i];
    }
    int maxSum = windowSum;

    for (int i = k; i < arr.length; i++) {
        windowSum += arr[i] - arr[i - k];  // slide window
        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}
```

**Python:**

```python
def max_sum_subarray(arr: list[int], k: int) -> int:
    # Find max sum of any subarray of size k
    window_sum = sum(arr[:k])
    max_sum = window_sum

    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]  # slide window
        max_sum = max(max_sum, window_sum)

    return max_sum
```



```mermaid
graph LR
    subgraph Window[Sliding Window - size k=3]
        A[1] --- B[2] --- C[3] --- D[4] --- E[5]
    end
    W1[Window 1 - 1,2,3 sum=6] --> W2[Window 2 - 2,3,4 sum=9]
    W2 --> W3[Window 3 - 3,4,5 sum=12]
    style W3 fill:#10b981,color:#fff
```


---

## Prefix Sum — O(1) Range Queries


**Java:**

```java
public int[] buildPrefix(int[] arr) {
    int[] prefix = new int[arr.length + 1];
    for (int i = 0; i < arr.length; i++) {
        prefix[i + 1] = prefix[i] + arr[i];
    }
    return prefix;
}

public int rangeSum(int[] prefix, int left, int right) {
    return prefix[right + 1] - prefix[left];  // O(1) query!
}
```

**Python:**

```python
def build_prefix(arr: list[int]) -> list[int]:
    prefix = [0] * (len(arr) + 1)
    for i, val in enumerate(arr):
        prefix[i + 1] = prefix[i] + val
    return prefix

def range_sum(prefix: list[int], left: int, right: int) -> int:
    return prefix[right + 1] - prefix[left]  # O(1) query!
```


---

## Common Interview Patterns

| Pattern | When to use | Example problems |
|---|---|---|
| Two pointers | Sorted array, pairs | Two Sum, Container With Most Water |
| Sliding window | Subarray/substring | Max sum subarray, Longest substring |
| Prefix sum | Range sum queries | Subarray sum equals K |
| Kadane's algorithm | Max subarray sum | Maximum Subarray |
| Binary search | Sorted array search | Search in rotated array |

---

## Kadane's Algorithm — Max Subarray


**Java:**

```java
public int maxSubarray(int[] arr) {
    int maxSum = arr[0];
    int currentSum = arr[0];
    for (int i = 1; i < arr.length; i++) {
        currentSum = Math.max(arr[i], currentSum + arr[i]);
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}
```

**Python:**

```python
def max_subarray(arr: list[int]) -> int:
    max_sum = current_sum = arr[0]
    for num in arr[1:]:
        current_sum = max(num, current_sum + num)
        max_sum = max(max_sum, current_sum)
    return max_sum
```


---

## Why Arrays Are Faster Than Linked Lists in Practice (Cache Locality)

On paper, iterating over an array and iterating over a [linked list](/blog/linked-lists) are both **O(n)**. In real hardware, arrays are dramatically faster because modern CPUs read memory in **64-byte cache lines**:

- **Array:** Elements sit side by side, so reading `arr[0]` automatically preloads `arr[1]..arr[15]` into ultra-fast L1 CPU cache.
- **Linked list:** Nodes are scattered across the heap — every `curr = curr.next` can trigger a **cache miss**, stalling the CPU while waiting for RAM.

This is why `ArrayList` and `ArrayDeque` beat `LinkedList` for almost every real-world workload in Java.

---

## Common Array Interview Pitfalls

1. **Off-by-one bounds errors:** Mixing inclusive (`right = arr.length - 1`) and exclusive (`right = arr.length`) indices leads to `ArrayIndexOutOfBoundsException` or skipped last elements. Pick one convention and stick to it throughout the function.
2. **Forgetting empty or single-element arrays:** Guard `if (arr.length == 0)` before accessing `arr[0]` (as in Kadane's algorithm or `findMax`).
3. **Modifying an array while iterating forward:** Removing elements shifts subsequent indices left, causing the loop to skip the element right after each removal. Either iterate **backward**, write in-place with a **slow/fast pointer**, or build a new list.
4. **Integer overflow in prefix sums or subarray sums:** Summing `10⁵` elements up to `10⁹` exceeds Java's 32-bit `int` max (`~2.1 × 10⁹`). Use `long[]` for prefix sums when constraints allow large values.
5. **Confusing subarray vs subsequence:** A **subarray** must be contiguous (think [Sliding Window](/blog/sliding-window) or prefix sum); a **subsequence** can skip elements (often DP or greedy).

---

## Choosing the Right Array Technique

When an array question appears in an interview, use this quick decision trigger:

- **Sorted array + pair/triplet search** → [Two Pointers](/blog/two-pointers) (`O(n)` instead of `O(n²)`)
- **Sorted array + target or monotonic answer** → [Binary Search](/blog/binary-search) (`O(log n)`)
- **Contiguous subarray with fixed/variable length** → [Sliding Window](/blog/sliding-window)
- **Repeated sum queries on static array** → Prefix Sum (`O(n)` build, `O(1)` query)
- **Unsorted lookup / complement / frequency count** → [Hash Tables](/blog/hash-tables)

*(Note: Strings behave like immutable character arrays — apply these exact same patterns in [Strings](/blog/strings).)*

---

## Key Takeaway

- Arrays deliver **O(1)** indexed access and unmatched **CPU cache locality**, at the cost of **O(n)** middle inserts/deletes.
- Dynamic arrays double capacity when full — giving **O(1) amortized** append (review [Big-O Notation](/blog/big-o-notation)).
- **[Two pointers](/blog/two-pointers)**, **[sliding window](/blog/sliding-window)**, and **prefix sums** unlock the majority of array interview questions.
- Always check empty inputs, off-by-one boundaries, and `long` overflow for sum problems.

**Continue learning:** Compare memory trade-offs in [Linked Lists](/blog/linked-lists), speed up lookups with [Hash Tables](/blog/hash-tables), or browse the complete prep roadmaps in [Top Data Structures for Interviews](/blog/top-data-structures-interviews) and [Coding Interview Algorithms Guide](/blog/coding-interview-algorithms-guide).

---

📌 **Full visual guide & structured path:** [TechPaths — Arrays — The Foundation of Data Structures](https://www.techpaths.dev/blog/arrays) · [Browse Learning Paths](https://www.techpaths.dev/learn)
