# Binary Search — Beyond the Basics

> Binary search is more than just searching a sorted array. It's a thinking pattern that applies to a huge range of problems.
> **Topic:** DSA · **Read time:** 9 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/binary-search)**

## What is Binary Search?

Binary search finds a target in a **sorted array** by repeatedly halving the search space. Each step eliminates half the remaining elements.

```
Array: [1, 3, 5, 7, 9, 11, 13]
Target: 7

Step 1: mid = 5 → 7 > 5 → search right half
Step 2: mid = 9 → 7 < 9 → search left half
Step 3: mid = 7 → found!
```

Time: **O(log n)** — 1 billion elements needs only ~30 comparisons.

---

## The Template


**Java:**

```java
public int binarySearch(int[] arr, int target) {
    int left = 0, right = arr.length - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;  // avoids integer overflow

        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;   // target is in right half
        } else {
            right = mid - 1;  // target is in left half
        }
    }

    return -1;  // not found
}
```

**Python:**

```python
def binary_search(arr: list[int], target: int) -> int:
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2  # avoids overflow in fixed-width languages

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1   # target is in right half
        else:
            right = mid - 1  # target is in left half

    return -1  # not found
```



```mermaid
graph TD
    Start[left=0 right=6] --> Mid1[mid=3 arr-mid=7]
    Mid1 -->|target=7 found| Found[Return index 3]
    Mid1 -->|target less than 7| Right[right = mid-1]
    Mid1 -->|target greater than 7| Left[left = mid+1]
    style Found fill:#10b981,color:#fff
```


---

## Finding Boundaries

### First occurrence of target

**Java:**

```java
public int firstOccurrence(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            result = mid;
            right = mid - 1;  // keep searching left
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return result;
}
```

**Python:**

```python
def first_occurrence(arr: list[int], target: int) -> int:
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            result = mid
            right = mid - 1  # keep searching left
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result
```


### Last occurrence of target

**Java:**

```java
public int lastOccurrence(int[] arr, int target) {
    int left = 0, right = arr.length - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            result = mid;
            left = mid + 1;   // keep searching right
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return result;
}
```

**Python:**

```python
def last_occurrence(arr: list[int], target: int) -> int:
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            result = mid
            left = mid + 1   # keep searching right
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result
```


---

## Binary Search on the Answer

This is the most powerful pattern — **binary search on a value range**, not an array index.

### Minimum capacity to ship packages in D days

**Java:**

```java
public int shipWithinDays(int[] weights, int days) {
    // Binary search on capacity (answer range)
    int left = 0, right = 0;
    for (int w : weights) {
        left = Math.max(left, w);   // minimum possible capacity
        right += w;                 // maximum possible capacity
    }

    while (left < right) {
        int mid = left + (right - left) / 2;
        if (canShip(weights, days, mid)) {
            right = mid;      // try smaller capacity
        } else {
            left = mid + 1;   // need more capacity
        }
    }

    return left;
}

private boolean canShip(int[] weights, int days, int capacity) {
    int daysNeeded = 1, current = 0;
    for (int w : weights) {
        if (current + w > capacity) {
            daysNeeded++;
            current = 0;
        }
        current += w;
    }
    return daysNeeded <= days;
}
```

**Python:**

```python
def ship_within_days(weights: list[int], days: int) -> int:
    # Binary search on capacity (answer range)
    left = max(weights, default=0)  # minimum possible capacity
    right = sum(weights)            # maximum possible capacity

    while left < right:
        mid = left + (right - left) // 2
        if _can_ship(weights, days, mid):
            right = mid      # try smaller capacity
        else:
            left = mid + 1   # need more capacity

    return left


def _can_ship(weights: list[int], days: int, capacity: int) -> bool:
    days_needed, current = 1, 0
    for w in weights:
        if current + w > capacity:
            days_needed += 1
            current = 0
        current += w
    return days_needed <= days
```



```mermaid
graph LR
    subgraph Search[Binary Search on Answer]
        L[left = min valid] --> M[mid = try this answer]
        M -->|works| R[right = mid - try smaller]
        M -->|fails| L2[left = mid+1 - need more]
    end
    style M fill:#6366f1,color:#fff
```


---

## Search in Rotated Sorted Array


**Java:**

```java
public int searchRotated(int[] arr, int target) {
    int left = 0, right = arr.length - 1;

    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] == target) {
            return mid;
        }

        // Left half is sorted
        if (arr[left] <= arr[mid]) {
            if (arr[left] <= target && target < arr[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        // Right half is sorted
        } else {
            if (arr[mid] < target && target <= arr[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }

    return -1;
}
```

**Python:**

```python
def search_rotated(arr: list[int], target: int) -> int:
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2
        if arr[mid] == target:
            return mid

        # Left half is sorted
        if arr[left] <= arr[mid]:
            if arr[left] <= target < arr[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # Right half is sorted
        else:
            if arr[mid] < target <= arr[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1
```


---

## When to Use Binary Search

Ask yourself: **"Is there a monotonic condition I can binary search on?"**

| Problem type | Binary search on |
|---|---|
| Find element in sorted array | Index |
| Find minimum valid value | Answer range |
| Find first/last occurrence | Index with boundary tracking |
| Minimize maximum / Maximize minimum | Answer range |
| Kth smallest/largest | Value range |

---

## Choosing Between `left <= right` vs `left < right`

Mixing up loop conditions is the #1 source of infinite loops in binary search interviews. Pick one invariant deliberately:

| Style | Loop Condition | Right Update | When It Ends | Best For |
|---|---|---|---|---|
| **Closed interval `[left, right]`** | `while (left <= right)` | `right = mid - 1` | `left > right` (search space empty) | Exact match, first/last occurrence (tracking `result`) |
| **Converging boundary `[left, right]`** | `while (left < right)` | `right = mid` | `left == right` (single candidate left) | Binary search on answer, peak element, minimum in rotated array |

**Infinite loop check:** Whenever you use `while (left < right)`, make sure the branch that keeps `mid` uses `right = mid` with **floor** `mid = left + (right - left) / 2` — and if a branch uses `left = mid`, round `mid` **up** (`left + (right - left + 1) / 2`). Otherwise a 2-element window `[3, 4]` can spin forever on `mid = 3`.

---

## Common Binary Search Pitfalls

1. **Integer overflow on midpoint:** `(left + right) / 2` overflows 32-bit `int` when both indices exceed `~1.07 × 10⁹`. Always write `left + (right - left) / 2`.
2. **Assuming the input is already sorted (or sorting without checking cost):** Sorting an unsorted array takes **O(n log n)** (see [Sorting Algorithms](/blog/sorting-algorithms)) — if you only need one lookup, linear scan in O(n) is faster!
3. **Duplicates breaking rotated-array assumptions:** In *Search in Rotated Sorted Array II*, when `arr[left] == arr[mid] == arr[right]`, you cannot tell which half is sorted — shrink both ends (`left++`, `right--`), degrading worst case from O(log n) to O(n).
4. **Wrong upper/lower bounds in "Binary Search on Answer":** Setting `left = 0` instead of `max(weights)` causes `canShip` to fail on items larger than capacity; double-check the exact **minimum possible** and **maximum possible** valid answers.
5. **Forgetting floating-point precision termination:** On continuous ranges (like square root to `1e-6`), loop for a fixed count (`for (int iter = 0; iter < 100; iter++)`) or `while (right - left > 1e-6)` instead of `left + 1`.

---

## Key Takeaway

- Binary search runs in **O(log n)** (see [Big-O Notation](/blog/big-o-notation)) and works on **any monotonic yes/no condition**, not just sorted arrays.
- Always compute `mid = left + (right - left) / 2` and match your loop condition (`<=` vs `<`) to your `right` update (`mid - 1` vs `mid`).
- **Binary search on the answer** unlocks "minimize the maximum" and "maximize the minimum" optimization questions.
- Check duplicates, initial bounds, and empty-array edge cases before coding.

**Continue learning:** Pair binary search with [Arrays](/blog/arrays), explore tree-based search in [Binary Search Trees](/blog/binary-search-trees), contrast linear window scans in [Two Pointers](/blog/two-pointers) and [Sliding Window](/blog/sliding-window), or browse the full prep roadmap in [Coding Interview Algorithms Guide](/blog/coding-interview-algorithms-guide).

---

📌 **Full visual guide & structured path:** [TechPaths — Binary Search — Beyond the Basics](https://www.techpaths.dev/blog/binary-search) · [Browse Learning Paths](https://www.techpaths.dev/learn)
