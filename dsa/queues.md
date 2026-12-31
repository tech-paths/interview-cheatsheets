# Queues — FIFO, Deque and Priority Queue

> Queues power BFS, task scheduling, and rate limiting. Learn the three types of queues and when to use each.
> **Topic:** DSA · **Read time:** 10 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/queues)**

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


**Java:**

```java
import java.util.Queue;
import java.util.ArrayDeque;

Queue<Integer> queue = new ArrayDeque<>();
queue.offer(10);    // enqueue — O(1)
queue.offer(20);
queue.offer(30);
queue.poll();       // dequeue — O(1), returns 10
```

**Python:**

```python
from collections import deque

queue: deque[int] = deque()
queue.append(10)    # enqueue — O(1)
queue.append(20)
queue.append(30)
queue.popleft()     # dequeue — O(1), returns 10
```


**Always use `ArrayDeque` or `LinkedList`** in Java, not an `ArrayList` for queues. `ArrayList.remove(0)` is O(n) because it shifts all elements. `queue.poll()` is O(1).

---

## BFS — The Most Important Queue Application


**Java:**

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

**Python:**

```python
from collections import deque


def bfs(graph: dict[int, list[int]], start: int) -> list[int]:
    visited: set[int] = {start}
    queue: deque[int] = deque([start])
    order: list[int] = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order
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


**Java:**

```java
import java.util.Deque;
import java.util.ArrayDeque;

Deque<Integer> dq = new ArrayDeque<>();
dq.offerLast(1);    // add to right
dq.offerFirst(0);   // add to left
dq.pollLast();      // remove from right
dq.pollFirst();     // remove from left
```

**Python:**

```python
from collections import deque

dq: deque[int] = deque()
dq.append(1)        # add to right
dq.appendleft(0)    # add to left
dq.pop()            # remove from right
dq.popleft()        # remove from left
```


### Sliding Window Maximum

**Java:**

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

**Python:**

```python
from collections import deque


def max_sliding_window(arr: list[int], k: int) -> list[int]:
    dq: deque[int] = deque()  # stores indices, decreasing order of values
    result: list[int] = []

    for i, val in enumerate(arr):
        # Remove elements outside window
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        # Remove smaller elements from back
        while dq and arr[dq[-1]] < val:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(arr[dq[0]])  # front is always the max

    return result

# max_sliding_window([1, 3, -1, -3, 5, 3, 6, 7], 3)
# returns [3, 3, 5, 5, 6, 7]
```


---

## Priority Queue (Heap)

A priority queue always dequeues the **highest priority** element first.


**Java:**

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

**Python:**

```python
import heapq

# Min heap (default in Python)
pq: list[int] = []
heapq.heappush(pq, 3)
heapq.heappush(pq, 1)
heapq.heappush(pq, 2)
heapq.heappop(pq)   # returns 1 (smallest)

# Max heap — negate values since heapq is a min heap
max_pq: list[int] = []
heapq.heappush(max_pq, -3)
heapq.heappush(max_pq, -1)
-heapq.heappop(max_pq)  # returns 3 (largest)
```


### Top K Frequent Elements

**Java:**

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

**Python:**

```python
import heapq
from collections import Counter


def top_k_frequent(nums: list[int], k: int) -> list[int]:
    count = Counter(nums)

    # Min heap of size k keyed by (frequency, number)
    heap: list[tuple[int, int]] = []
    for num, freq in count.items():
        heapq.heappush(heap, (freq, num))
        if len(heap) > k:
            heapq.heappop(heap)  # remove least frequent

    return [heapq.heappop(heap)[1] for _ in range(len(heap))]
```


---

## Circular Queue (Ring Buffer)

When you build a bounded queue on top of a fixed-size array, naively shifting elements on every dequeue wastes O(n) time. A **circular queue** (ring buffer) wraps the `head` and `tail` pointers around using modulo arithmetic so both enqueue and dequeue stay **O(1)** with zero allocations and strong CPU cache locality.


**Java:**

```java
class CircularQueue {
    private final int[] buffer;
    private int head = 0;
    private int tail = 0;
    private int size = 0;

    public CircularQueue(int capacity) {
        this.buffer = new int[capacity];
    }

    public boolean enqueue(int val) {
        if (size == buffer.length) return false; // queue is full
        buffer[tail] = val;
        tail = (tail + 1) % buffer.length;
        size++;
        return true;
    }

    public Integer dequeue() {
        if (size == 0) return null;              // queue is empty
        int val = buffer[head];
        head = (head + 1) % buffer.length;
        size--;
        return val;
    }

    public boolean isFull() { return size == buffer.length; }
    public boolean isEmpty() { return size == 0; }
}
```

**Python:**

```python
class CircularQueue:
    def __init__(self, capacity: int) -> None:
        self._buffer: list[int] = [0] * capacity
        self._head = 0
        self._tail = 0
        self._size = 0

    def enqueue(self, val: int) -> bool:
        if self._size == len(self._buffer):
            return False  # queue is full
        self._buffer[self._tail] = val
        self._tail = (self._tail + 1) % len(self._buffer)
        self._size += 1
        return True

    def dequeue(self) -> int | None:
        if self._size == 0:
            return None   # queue is empty
        val = self._buffer[self._head]
        self._head = (self._head + 1) % len(self._buffer)
        self._size -= 1
        return val

    def is_full(self) -> bool:
        return self._size == len(self._buffer)

    def is_empty(self) -> bool:
        return self._size == 0
```


This is how Java's `ArrayDeque` works internally (it doubles the backing array only when full), and it is the backbone of network packet buffers, audio streaming pipelines, and high-throughput disruptors.

---

## Real-World System Design Uses

Queues don't just live inside single-process algorithms — they decouple services at scale:

- **Asynchronous job & message queues:** Producers push work (emails, video transcoding, webhooks) so HTTP handlers return fast while workers drain the backlog at a steady pace. See [Message Queues & Event-Driven Architecture](/blog/message-queues-event-driven) for Kafka, SQS, and dead-letter queues.
- **Traffic shaping & rate limiting:** Sliding-window timestamp queues track recent request times per client to enforce quotas cleanly. Compare token bucket and sliding-window logs in [Rate Limiting](/blog/rate-limiting).
- **Level-order scheduling & BFS:** Crawl frontiers, shortest-path routing on unweighted grids, and multi-source propagation ("rotting oranges", "walls and gates") all rely on strict FIFO order.
- **Sliding window & streaming analytics:** Monotonic deques maintain rolling max/min metrics over event streams in O(1) amortized time per event. Pair this with [Sliding Window](/blog/sliding-window).
- **Priority scheduling:** Alert triage, Dijkstra's shortest path, and K-way log merging rely on min/max heaps — dive deeper in [Heaps](/blog/heaps).

---

## BFS vs DFS — Why the Queue Matters

Swapping a queue for a [stack](/blog/stacks) turns Breadth-First Search into Depth-First Search — completely changing traversal guarantees:

| Dimension | BFS (Queue) | DFS (Stack / Recursion) |
|---|---|---|
| Exploration order | Level by level | Branch by branch |
| Shortest path (unweighted) | Guaranteed | Not guaranteed |
| Typical space complexity | O(width) — large on wide trees | O(height) — large on deep trees |
| Classic interview cues | "minimum steps", "nearest", "level order" | "all paths", "cycle detection", "topological order" |

Read [BFS and DFS](/blog/bfs-dfs) for side-by-side grid, tree, and graph templates.

---

## Common Java Queue Pitfalls

1. **Forgetting `ArrayDeque` forbids `null`:** Calling `queue.offer(null)` throws `NullPointerException`. Use `LinkedList` only if you genuinely need `null` elements (rare in interviews — usually a sentinel or `Optional` is cleaner).
2. **Mixing up throwing vs safe methods:** `add()`, `remove()`, and `element()` throw exceptions on full/empty queues; `offer()`, `poll()`, and `peek()` return `false` or `null`. Prefer `offer` / `poll` / `peek` so empty checks stay predictable.
3. **Marking `visited` on `poll()` instead of `offer()`:** In BFS, if you wait until dequeue to mark a node visited, multiple neighbors can enqueue the same node before it is popped — causing exponential blowup on dense grids. Always mark `visited` **at enqueue time**.
4. **Using `PriorityQueue.iterator()` expecting sorted order:** Iterating over a `PriorityQueue` traverses the heap array, not sorted order. Always drain it with `while (!pq.isEmpty()) pq.poll()`.
5. **Forgetting integer overflow in comparators:** Avoid `(a, b) -> a - b` in `PriorityQueue` comparators when values can be negative; use `Integer.compare(a, b)` instead.

---

## Queue Implementations Compared

| Implementation | Enqueue | Dequeue | Use when |
|---|---|---|---|
| `ArrayDeque` | O(1) amortized | O(1) amortized | General purpose BFS and deque |
| `ArrayList` | O(1) amortized | O(n) | Never for queues |
| `LinkedList` | O(1) | O(1) | Only if `null` elements are required |
| `PriorityQueue` | O(log n) | O(log n) | Priority-based processing / Top K |
| `ConcurrentLinkedQueue` | O(1) | O(1) | Lock-free thread-safe queues |

---

## Key Takeaway

- Queue = FIFO, and **`ArrayDeque`** is the default choice in Java (backed by a resizing circular buffer).
- **BFS always uses a queue** — mark nodes `visited` when enqueueing, not when dequeueing.
- **Deque** unlocks O(n) sliding window max/min problems.
- **Priority queue (heap)** powers "top K", merging sorted streams, and shortest-path greedy algorithms.

**Continue learning:** Pair queues with [Stacks](/blog/stacks), practice level-order patterns in [BFS and DFS](/blog/bfs-dfs), master priority queues in [Heaps](/blog/heaps), or review the complete interview map in [Top Data Structures for Interviews](/blog/top-data-structures-interviews).

---

📌 **Full visual guide & structured path:** [TechPaths — Queues — FIFO, Deque and Priority Queue](https://www.techpaths.dev/blog/queues) · [Browse Learning Paths](https://www.techpaths.dev/learn)
