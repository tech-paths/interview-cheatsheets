# Arrays — The Foundation of Data Structures

> Arrays are the most fundamental data structure. Master them and you'll solve 40% of coding interview problems.
> **Topic:** DSA · **Read time:** 5 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/arrays)**

## What is an Array?

An array is a **contiguous block of memory** storing elements of the same type, accessed by index.

```java
int[] arr = {10, 20, 30, 40, 50};
//           0    1   2   3   4   ← indices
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
```java
arr[2];   // direct access, always instant
```

### Search — O(n)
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

### Insert at middle — O(n)
Inserting shifts all elements to the right.
```java
list.add(2, 99);  // shifts list.get(2), list.get(3)... right
```

### Delete at middle — O(n)
Deleting shifts all elements to the left.
```java
list.remove(2);  // shifts list.get(3), list.get(4)... left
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

### Pattern 2 — Fast and slow (Floyd's)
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

---

## Sliding Window — Second Most Important Pattern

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

---

## Key Takeaway

- Arrays give O(1) access but O(n) insert/delete in the middle
- **Two pointers** and **sliding window** solve most array problems
- **Prefix sums** turn O(n) range queries into O(1)
- When stuck on an array problem, ask: can I sort it first? Can I use two pointers?

---

📌 **Full visual guide & structured path:** [TechPaths — Arrays — The Foundation of Data Structures](https://www.techpaths.dev/blog/arrays) · [Browse Learning Paths](https://www.techpaths.dev/learn)
