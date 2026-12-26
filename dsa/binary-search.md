# Binary Search — Beyond the Basics

> Binary search is more than just searching a sorted array. It's a thinking pattern that applies to a huge range of problems.
> **Topic:** DSA · **Read time:** 5 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/binary-search)**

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

### Last occurrence of target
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

---

## Binary Search on the Answer

This is the most powerful pattern — **binary search on a value range**, not an array index.

### Minimum capacity to ship packages in D days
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

## Key Takeaway

- Binary search = O(log n), works on any **monotonic** condition
- Always use `mid = left + (right - left) / 2` to avoid overflow
- **Binary search on the answer** is the advanced pattern — search on value range, not array
- When you see "minimum maximum" or "maximum minimum" in a problem, think binary search

---

📌 **Full visual guide & structured path:** [TechPaths — Binary Search — Beyond the Basics](https://www.techpaths.dev/blog/binary-search) · [Browse Learning Paths](https://www.techpaths.dev/learn)
