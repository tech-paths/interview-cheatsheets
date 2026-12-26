# Queues — FIFO, Deque and Priority Queue

> Queues power BFS, task scheduling, and rate limiting. Learn the three types of queues and when to use each.
> **Topic:** DSA · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/queues)**

## What is a Queue?

A queue is a **First In, First Out (FIFO)** data structure. The first element added is the first one removed — like a line at a ticket counter.


```mermaid
graph LR
    Enqueue[Enqueue 30] --> Back
    subgraph Queue
        Front[10 - front] --> Mid[20] --> Back[30 - back]
    end
    Dequeue[Dequeue returns 10] -.-> Front
    style Front fill:#10b981,color:#fff
    style Back fill:#6366f1,color:#fff
    style Enqueue fill:#3b82f6,color:#fff
    style Dequeue fill:#ef4444,color:#fff
```


---

## Three Types of Queues


```mermaid
graph TD
    Q[Queue Types] --> Simple[Simple Queue - FIFO]
    Q --> Deque[Deque - Double Ended]
    Q --> PQ[Priority Queue - By Priority]
    Simple --> S1[Task scheduling]
    Simple --> S2[BFS traversal]
    Deque --> D1[Sliding window max]
    Deque --> D2[Palindrome check]
    PQ --> P1[Dijkstra shortest path]
    PQ --> P2[Top K elements]
    style Q fill:#6366f1,color:#fff
```


---

## Simple Queue

```java
import java.util.Queue;
import java.util.ArrayDeque;

Queue<Integer> queue = new ArrayDeque<>();
queue.offer(10);    // enqueue — O(1)
queue.offer(20);
queue.offer(30);
queue.poll();       // dequeue — O(1), returns 10
```

**Always use `ArrayDeque` or `LinkedList`** in Java, not an `ArrayList` for queues. `ArrayList.remove(0)` is O(n) because it shifts all elements. `queue.poll()` is O(1).

---

## BFS — The Most Important Queue Application

```java
public List<Integer> bfs(Map<Integer, List<Integer>> graph, int start) {
    Set<Integer> visited = new HashSet<>();
    visited.add(start);
    Queue<Integer> queue = new ArrayDeque<>();
    queue.offer(start);
    List<Integer> order = new ArrayList<>();

    while (!queue.isEmpty()) {
        int node = queue.poll();
        order.add(node);
        for (int neighbor : graph.getOrDefault(node, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.offer(neighbor);
            }
        }
    }

    return order;
}
```


```mermaid
graph TD
    A[A - level 0] --> B[B - level 1]
    A --> C[C - level 1]
    B --> D[D - level 2]
    B --> E[E - level 2]
    C --> F[F - level 2]
    style A fill:#6366f1,color:#fff
    style B fill:#3b82f6,color:#fff
    style C fill:#3b82f6,color:#fff
    style D fill:#10b981,color:#fff
    style E fill:#10b981,color:#fff
    style F fill:#10b981,color:#fff
```


BFS visits nodes **level by level** — perfect for shortest path in unweighted graphs.

---

## Deque — Double Ended Queue

A deque supports O(1) add/remove from **both ends**.

```java
import java.util.Deque;
import java.util.ArrayDeque;

Deque<Integer> dq = new ArrayDeque<>();
dq.offerLast(1);    // add to right
dq.offerFirst(0);   // add to left
dq.pollLast();      // remove from right
dq.pollFirst();     // remove from left
```

### Sliding Window Maximum
```java
public int[] maxSlidingWindow(int[] arr, int k) {
    Deque<Integer> dq = new ArrayDeque<>();   // stores indices, decreasing order of values
    int[] result = new int[arr.length - k + 1];
    int resIdx = 0;

    for (int i = 0; i < arr.length; i++) {
        // Remove elements outside window
        while (!dq.isEmpty() && dq.peekFirst() < i - k + 1) {
            dq.pollFirst();
        }
        // Remove smaller elements from back
        while (!dq.isEmpty() && arr[dq.peekLast()] < arr[i]) {
            dq.pollLast();
        }
        dq.offerLast(i);
        if (i >= k - 1) {
            result[resIdx++] = arr[dq.peekFirst()];  // front is always the max
        }
    }

    return result;
}

// maxSlidingWindow(new int[]{1, 3, -1, -3, 5, 3, 6, 7}, 3)
// returns [3, 3, 5, 5, 6, 7]
```

---

## Priority Queue (Heap)

A priority queue always dequeues the **highest priority** element first.

```java
import java.util.PriorityQueue;
import java.util.Collections;

// Min heap (default in Java)
PriorityQueue<Integer> pq = new PriorityQueue<>();
pq.offer(3);
pq.offer(1);
pq.offer(2);
pq.poll();   // returns 1 (smallest)

// Max heap — pass a custom comparator
PriorityQueue<Integer> maxPq = new PriorityQueue<>(Collections.reverseOrder());
maxPq.offer(3);
maxPq.offer(1);
maxPq.poll();  // returns 3 (largest)
```

### Top K Frequent Elements
```java
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> count = new HashMap<>();
    for (int n : nums) {
        count.put(n, count.getOrDefault(n, 0) + 1);
    }

    // Min heap of size k
    PriorityQueue<Integer> heap = new PriorityQueue<>(
        (a, b) -> count.get(a) - count.get(b)
    );
    
    for (int num : count.keySet()) {
        heap.offer(num);
        if (heap.size() > k) {
            heap.poll();  // remove least frequent
        }
    }

    int[] result = new int[k];
    for (int i = 0; i < k; i++) {
        result[i] = heap.poll();
    }
    return result;
}
```

---

## Queue Implementations Compared

| Implementation | Enqueue | Dequeue | Use when |
|---|---|---|---|
| `ArrayDeque` | O(1) amortized | O(1) amortized | General purpose BFS |
| `ArrayList` | O(1) amortized | O(n) | Never for queues |
| `PriorityQueue` | O(log n) | O(log n) | Priority-based processing |
| `ConcurrentLinkedQueue` | O(1) | O(1) | Thread-safe multi-threading |

---

## Key Takeaway

- Queue = FIFO, use `ArrayDeque` in Java
- **BFS always uses a queue** — level-order traversal, shortest path
- **Deque** solves sliding window problems efficiently
- **Priority queue (heap)** for "top K" and greedy problems

---

📌 **Full visual guide & structured path:** [TechPaths — Queues — FIFO, Deque and Priority Queue](https://www.techpaths.dev/blog/queues) · [Browse Learning Paths](https://www.techpaths.dev/learn)
