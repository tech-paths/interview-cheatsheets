# Sorting Algorithms — Bubble to Quick Sort

> Every developer should understand sorting algorithms — not just to use them, but to understand the trade-offs that apply to all algorithm design.
> **Topic:** DSA · **Read time:** 9 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/sorting-algorithms)**

## Why Learn Sorting Algorithms?

You'll rarely implement sorting from scratch — every language has a built-in. But understanding sorting teaches you:
- How to analyze time and space complexity
- Divide and conquer thinking
- Trade-offs between time, space, and stability

---

## Complexity Overview

| Algorithm | Best | Average | Worst | Space | Stable |
|---|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | ❌ |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ |

---

## Bubble Sort — O(n²)

Repeatedly swap adjacent elements if they're in the wrong order.


**Java:**

```java
public void bubbleSort(int[] arr) {
    int n = arr.length;
    for (int i = 0; i < n; i++) {
        boolean swapped = false;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
                swapped = true;
            }
        }
        if (!swapped) {
            break;  // already sorted — O(n) best case
        }
    }
}
```

**Python:**

```python
def bubble_sort(arr: list[int]) -> None:
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
                swapped = True
        if not swapped:
            break  # already sorted — O(n) best case
```


---

## Insertion Sort — O(n²) but great for small/nearly sorted arrays


**Java:**

```java
public void insertionSort(int[] arr) {
    for (int i = 1; i < arr.length; i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];  // shift right
            j--;
        }
        arr[j + 1] = key;         // insert in correct position
    }
}
```

**Python:**

```python
def insertion_sort(arr: list[int]) -> None:
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]  # shift right
            j -= 1
        arr[j + 1] = key         # insert in correct position
```


Java's object sorting uses Timsort, which falls back to insertion sort for small subarrays — that's why it's worth knowing.

---

## Merge Sort — O(n log n), Divide and Conquer


```mermaid
graph TD
    A[38 27 43 3] --> B[38 27]
    A --> C[43 3]
    B --> D[38]
    B --> E[27]
    C --> F[43]
    C --> G[3]
    D & E --> H[27 38]
    F & G --> I[3 43]
    H & I --> J[3 27 38 43]
    style J fill:#10b981,color:#fff
```



**Java:**

```java
public void mergeSort(int[] arr) {
    if (arr.length <= 1) {
        return;
    }
    
    int mid = arr.length / 2;
    int[] left = Arrays.copyOfRange(arr, 0, mid);
    int[] right = Arrays.copyOfRange(arr, mid, arr.length);
    
    mergeSort(left);
    mergeSort(right);
    merge(arr, left, right);
}

private void merge(int[] arr, int[] left, int[] right) {
    int i = 0, j = 0, k = 0;
    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
            arr[k++] = left[i++];
        } else {
            arr[k++] = right[j++];
        }
    }
    while (i < left.length) {
        arr[k++] = left[i++];
    }
    while (j < right.length) {
        arr[k++] = right[j++];
    }
}
```

**Python:**

```python
def merge_sort(arr: list[int]) -> None:
    if len(arr) <= 1:
        return

    mid = len(arr) // 2
    left = arr[:mid]
    right = arr[mid:]

    merge_sort(left)
    merge_sort(right)
    _merge(arr, left, right)


def _merge(arr: list[int], left: list[int], right: list[int]) -> None:
    i = j = k = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            arr[k] = left[i]
            i += 1
        else:
            arr[k] = right[j]
            j += 1
        k += 1
    while i < len(left):
        arr[k] = left[i]
        i += 1
        k += 1
    while j < len(right):
        arr[k] = right[j]
        j += 1
        k += 1
```


---

## Quick Sort — O(n log n) average, fastest in practice


**Java:**

```java
public void quickSort(int[] arr, int low, int high) {
    if (low < high) {
        int pivotIdx = partition(arr, low, high);
        quickSort(arr, low, pivotIdx - 1);
        quickSort(arr, pivotIdx + 1, high);
    }
}

private int partition(int[] arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
        }
    }
    int temp = arr[i + 1];
    arr[i + 1] = arr[high];
    arr[high] = temp;
    return i + 1;
}
```

**Python:**

```python
def quick_sort(arr: list[int], low: int, high: int) -> None:
    if low < high:
        pivot_idx = _partition(arr, low, high)
        quick_sort(arr, low, pivot_idx - 1)
        quick_sort(arr, pivot_idx + 1, high)


def _partition(arr: list[int], low: int, high: int) -> int:
    pivot = arr[high]
    i = low - 1
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1
```



```mermaid
graph LR
    subgraph Partition[Partition around pivot=3]
        A[3 6 8 10 1 2 1] --> B[Elements less than 3]
        A --> C[3 pivot]
        A --> D[Elements greater than 3]
    end
    B --> Result[1 1 2 - 3 - 6 8 10]
    style C fill:#6366f1,color:#fff
    style Result fill:#10b981,color:#fff
```


---

## Which to Use When?


```mermaid
graph TD
    Q{What is your situation?} --> Small[Small array less than 20 elements]
    Q --> Nearly[Nearly sorted]
    Q --> Stable[Need stable sort]
    Q --> General[General purpose]
    Small --> IS[Insertion Sort]
    Nearly --> IS2[Insertion Sort]
    Stable --> MS[Merge Sort]
    General --> QS[Quick Sort or built-in]
    style IS fill:#10b981,color:#fff
    style IS2 fill:#10b981,color:#fff
    style MS fill:#3b82f6,color:#fff
    style QS fill:#6366f1,color:#fff
```


**In practice:** Just use your language's built-in sort. Java's `Arrays.sort()` and `Collections.sort()` use **Dual-Pivot Quicksort** for primitives and **Timsort** (a hybrid of merge sort and insertion sort) for objects. Both are highly optimized for real-world data.

---

## Counting Sort — O(n+k) for integers

When values are in a known range, you can sort in linear time:


**Java:**

```java
public void countingSort(int[] arr, int maxVal) {
    int[] count = new int[maxVal + 1];
    for (int num : arr) {
        count[num]++;
    }
    int index = 0;
    for (int val = 0; val < count.length; val++) {
        while (count[val] > 0) {
            arr[index++] = val;
            count[val]--;
        }
    }
}
```

**Python:**

```python
def counting_sort(arr: list[int], max_val: int) -> None:
    count = [0] * (max_val + 1)
    for num in arr:
        count[num] += 1
    index = 0
    for val, freq in enumerate(count):
        for _ in range(freq):
            arr[index] = val
            index += 1
```


---

## Preventing Quick Sort's O(n²) Worst Case

In the snippet above, always picking the **last element (`arr[high]`)** as the pivot degrades Quick Sort to **O(n²)** on already-sorted or reverse-sorted arrays — creating an unbalanced recursion tree of depth `n`. Production implementations avoid this with:

- **Randomized pivot:** Swap a random element in `[low, high]` to `high` before partitioning (expected **O(n log n)** on any input).
- **Median-of-three pivot:** Pick the median of `arr[low]`, `arr[mid]`, and `arr[high]`.
- **Introsort:** Fall back to **Heap Sort** (see [Heaps](/blog/heaps)) if recursion depth exceeds `2 · log n`, guaranteeing strict O(n log n) worst case with zero extra heap memory.

---

## Sorting Larger Than RAM (External Merge Sort)

How do you sort a **100 GB log file** on a machine with **4 GB of RAM**? You can't load it all into an array. Use **External Merge Sort**:

1. Split the file into 2 GB chunks that fit comfortably in RAM.
2. Sort each chunk in memory and write the sorted runs back to disk.
3. Run a **K-way merge** using a min-[heap](/blog/heaps) that holds just one current record per chunk — streaming the final globally sorted file out cleanly.

---

## Common Interview Pitfalls

1. **Integer overflow in custom comparators:** Writing `(a, b) -> a - b` breaks when `a = -2,000,000,000` and `b = 2,000,000,000` (wraps around!). Always use **`Integer.compare(a, b)`**.
2. **Sorting when you only need Top K:** Full sort costs **O(n log n)**, whereas a min-[heap](/blog/heaps) of size `k` costs **O(n log k)** and QuickSelect finds the Kth element in **O(n) average** time.
3. **Forgetting stability on multi-key sorts:** If you sort orders by `date` and then by `customerId`, only a **stable sort** (Merge Sort / Timsort) preserves the date ordering for equal customer IDs.
4. **Ignoring sorting cost before [Binary Search](/blog/binary-search):** Sorting an unsorted array just to do a single lookup wastes O(n log n) — a plain linear scan takes O(n)!
5. **Forgetting auxiliary space in Merge Sort:** Standard array Merge Sort allocates **O(n)** temporary buffer space, whereas on [linked lists](/blog/linked-lists) it runs cleanly without copying elements.

---

## Key Takeaway

- **Merge sort** — guaranteed O(n log n), stable, O(n) extra space; ideal for linked lists and external sorting.
- **Quick sort** — fastest in practice on [arrays](/blog/arrays) (cache-friendly), O(n log n) average with randomized/median-of-three pivot, unstable.
- **Insertion sort** — fastest for tiny or nearly sorted inputs (used inside Timsort).
- **Counting sort** — breaks the O(n log n) comparison lower bound in **O(n + k)** when integers live in a bounded range.
- Review cost trade-offs in [Big-O Notation](/blog/big-o-notation) and divide-and-conquer templates in [Recursion](/blog/recursion).

**Continue learning:** Pair sorting with [Binary Search](/blog/binary-search), master priority queues in [Heaps](/blog/heaps), compare contiguous vs pointer memory in [Arrays](/blog/arrays) and [Linked Lists](/blog/linked-lists), or see the full interview roadmap in [Coding Interview Algorithms Guide](/blog/coding-interview-algorithms-guide).

---

📌 **Full visual guide & structured path:** [TechPaths — Sorting Algorithms — Bubble to Quick Sort](https://www.techpaths.dev/blog/sorting-algorithms) · [Browse Learning Paths](https://www.techpaths.dev/learn)
