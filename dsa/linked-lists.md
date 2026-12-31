# Linked Lists — Singly and Doubly

> Linked lists are the gateway to understanding pointers, dynamic memory, and how more complex data structures like stacks and queues are built.
> **Topic:** DSA · **Read time:** 9 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/linked-lists)**

## What is a Linked List?

A linked list is a sequence of **nodes** where each node stores a value and a pointer to the next node. Unlike arrays, nodes are **not stored contiguously** in memory.


```mermaid
graph LR
    H[Head] --> N1[10 - next]
    N1 --> N2[20 - next]
    N2 --> N3[30 - next]
    N3 --> N4[40 - next]
    N4 --> NULL[null]
    style H fill:#6366f1,color:#fff
    style NULL fill:#9ca3af,color:#fff
```



**Java:**

```java
class Node {
    int val;
    Node next;

    Node(int val) {
        this.val = val;
        this.next = null;
    }
}

class LinkedList {
    Node head;

    LinkedList() {
        this.head = null;
    }
}
```

**Python:**

```python
from __future__ import annotations


class Node:
    def __init__(self, val: int) -> None:
        self.val: int = val
        self.next: Node | None = None


class LinkedList:
    def __init__(self) -> None:
        self.head: Node | None = None
```


---

## Singly vs Doubly Linked List


```mermaid
graph TD
    subgraph Singly[Singly Linked List]
        S1[10] -->|next| S2[20]
        S2 -->|next| S3[30]
    end
    subgraph Doubly[Doubly Linked List]
        D1[10] -->|next| D2[20]
        D2 -->|next| D3[30]
        D3 -->|prev| D2
        D2 -->|prev| D1
    end
    style Singly fill:#dbeafe
    style Doubly fill:#d1fae5
```


| | Singly | Doubly |
|---|---|---|
| Memory | Less (one pointer) | More (two pointers) |
| Traversal | Forward only | Both directions |
| Delete node | Need previous node | Can delete directly |
| Use case | Stacks, simple lists | Deques, LRU cache |

---

## Core Operations

### Insert at head — O(1)

**Java:**

```java
public void prepend(int val) {
    Node node = new Node(val);
    node.next = this.head;
    this.head = node;
}
```

**Python:**

```python
def prepend(self, val: int) -> None:
    node = Node(val)
    node.next = self.head
    self.head = node
```


### Insert at tail — O(n)

**Java:**

```java
public void append(int val) {
    Node node = new Node(val);
    if (this.head == null) {
        this.head = node;
        return;
    }
    Node curr = this.head;
    while (curr.next != null) {      // traverse to end
        curr = curr.next;
    }
    curr.next = node;
}
```

**Python:**

```python
def append(self, val: int) -> None:
    node = Node(val)
    if self.head is None:
        self.head = node
        return
    curr = self.head
    while curr.next is not None:  # traverse to end
        curr = curr.next
    curr.next = node
```


### Delete a value — O(n)

**Java:**

```java
public void delete(int val) {
    if (this.head == null) return;
    if (this.head.val == val) {
        this.head = this.head.next;
        return;
    }
    Node curr = this.head;
    while (curr.next != null) {
        if (curr.next.val == val) {
            curr.next = curr.next.next;  // skip the node
            return;
        }
        curr = curr.next;
    }
}
```

**Python:**

```python
def delete(self, val: int) -> None:
    if self.head is None:
        return
    if self.head.val == val:
        self.head = self.head.next
        return
    curr = self.head
    while curr.next is not None:
        if curr.next.val == val:
            curr.next = curr.next.next  # skip the node
            return
        curr = curr.next
```


---

## Array vs Linked List

| Operation | Array | Linked List |
|---|---|---|
| Access by index | O(1) | O(n) |
| Insert at head | O(n) | O(1) |
| Insert at tail | O(1) amortized | O(n) |
| Insert at middle | O(n) | O(1) if pointer known |
| Memory | Contiguous | Scattered |
| Cache performance | Excellent | Poor |

---

## The Two Pointer Technique on Linked Lists

### Find middle node

**Java:**

```java
public Node findMiddle(Node head) {
    Node slow = head;
    Node fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;         // moves 1 step
        fast = fast.next.next;    // moves 2 steps
    }
    return slow;  // slow is at middle when fast reaches end
}
```

**Python:**

```python
def find_middle(head: Node | None) -> Node | None:
    slow = head
    fast = head
    while fast is not None and fast.next is not None:
        slow = slow.next          # moves 1 step
        fast = fast.next.next     # moves 2 steps
    return slow  # slow is at middle when fast reaches end
```



```mermaid
graph LR
    N1[1] --> N2[2] --> N3[3] --> N4[4] --> N5[5]
    S1[slow] -.-> N1
    F1[fast] -.-> N1
    S2[slow after] -.-> N3
    F2[fast after] -.-> N5
    style S2 fill:#10b981,color:#fff
    style F2 fill:#6366f1,color:#fff
```


### Detect cycle — Floyd's Algorithm

**Java:**

```java
public boolean hasCycle(Node head) {
    Node slow = head;
    Node fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;
        fast = fast.next.next;
        if (slow == fast) {    // they meet inside the cycle
            return true;
        }
    }
    return false;
}
```

**Python:**

```python
def has_cycle(head: Node | None) -> bool:
    slow = head
    fast = head
    while fast is not None and fast.next is not None:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:  # they meet inside the cycle
            return True
    return False
```


### Reverse a linked list

**Java:**

```java
public Node reverse(Node head) {
    Node prev = null;
    Node curr = head;
    while (curr != null) {
        Node nextNode = curr.next;  // save next
        curr.next = prev;           // reverse pointer
        prev = curr;                // move prev forward
        curr = nextNode;            // move curr forward
    }
    return prev;  // new head
}
```

**Python:**

```python
def reverse(head: Node | None) -> Node | None:
    prev: Node | None = None
    curr = head
    while curr is not None:
        next_node = curr.next  # save next
        curr.next = prev       # reverse pointer
        prev = curr            # move prev forward
        curr = next_node       # move curr forward
    return prev  # new head
```



```mermaid
graph LR
    subgraph Before[Before]
        A[1] --> B[2] --> C[3] --> D[null]
    end
    subgraph After[After]
        D2[null] --> C2[3] --> B2[2] --> A2[1]
    end
    style Before fill:#dbeafe
    style After fill:#d1fae5
```


---

## LRU Cache — Real-World Use of Doubly Linked List

LRU (Least Recently Used) cache combines a **hash map** + **doubly linked list**:
- Hash map for O(1) lookup
- Doubly linked list to track access order (most recent at head, evict from tail)


**Java:**

```java
import java.util.LinkedHashMap;
import java.util.Map;

class LRUCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    public LRUCache(int capacity) {
        // true for access-order, false for insertion-order
        super(capacity, 0.75f, true);
        this.capacity = capacity;
    }

    public int get(int key) {
        return (int) super.getOrDefault(key, -1);
    }

    public void put(int key, int value) {
        super.put((K) Integer.valueOf(key), (V) Integer.valueOf(value));
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity; // evict least recently used
    }
}
```

**Python:**

```python
from collections import OrderedDict


class LRUCache:
    def __init__(self, capacity: int) -> None:
        self.capacity = capacity
        self.cache: OrderedDict[int, int] = OrderedDict()

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)  # mark as most recently used
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # evict least recently used
```


---

## The Dummy (Sentinel) Node Trick

Most linked list bugs happen when modifying the **head** node (empty list, deleting the first element, merging two lists). Creating a throwaway **dummy node** before `head` eliminates every special case:


**Java:**

```java
public Node removeElements(Node head, int target) {
    Node dummy = new Node(0);
    dummy.next = head;
    Node curr = dummy;

    while (curr.next != null) {
        if (curr.next.val == target) {
            curr.next = curr.next.next;  // works even when deleting original head!
        } else {
            curr = curr.next;
        }
    }
    return dummy.next;
}
```

**Python:**

```python
def remove_elements(head: Node | None, target: int) -> Node | None:
    dummy = Node(0)
    dummy.next = head
    curr = dummy

    while curr.next is not None:
        if curr.next.val == target:
            curr.next = curr.next.next  # works even when deleting original head!
        else:
            curr = curr.next
    return dummy.next
```


Use a dummy node by default for **merging sorted lists**, **removing the Nth node from the end**, **partitioning**, and **pairwise swapping**.

---

## Common Linked List Interview Pitfalls

1. **Losing the rest of the list before rewiring:** In `reverse()`, if you set `curr.next = prev` before saving `Node nextNode = curr.next`, the remaining nodes vanish forever.
2. **NullPointerException on `fast.next.next`:** In slow/fast [two-pointer](/blog/two-pointers) loops, always guard **both** `fast != null && fast.next != null` — checking only `fast != null` crashes on odd-length lists.
3. **Forgetting to detach the old tail:** When splitting or rotating a list, remember to set the new tail's `next = null`, or you accidentally introduce an infinite cycle.
4. **Assuming `O(1)` deletion means you don't need traversal:** Deleting a node *given its reference* in a doubly linked list is O(1), but finding that node by value first is still **O(n)**.
5. **Recursive reversal stack overflow:** Reversing a linked list recursively is concise, yet uses **O(n)** call-stack space (see [Recursion](/blog/recursion)). Always default to the **iterative O(1)-space** `reverse()` in interviews.

---

## When Linked Lists Are Actually Used in Production

Because of poor CPU cache locality compared to [arrays](/blog/arrays), you rarely store general collections in `java.util.LinkedList`. Instead, linked-list mechanics shine inside targeted designs:

- **LRU & LFU Caches:** Hash map + doubly linked list gives **O(1)** `get`, `put`, and eviction (also the pattern behind interview classic *LRU Cache*). Compare lookup internals in [Hash Tables](/blog/hash-tables).
- **OS & memory allocators:** Free lists and page tables chain non-contiguous blocks cheaply.
- **Undo/redo & navigation chains:** Doubly linked pointers step backward and forward cleanly alongside [stacks](/blog/stacks) and [queues](/blog/queues).

---

## Key Takeaway

- Linked lists deliver **O(1)** head insert/delete and pointer rewiring without shifting elements — unlike [arrays](/blog/arrays).
- Always reach for the **dummy (sentinel) node** trick to eliminate head-edge-case bugs.
- **Slow/fast [two pointers](/blog/two-pointers)** handle middle-node, cycle detection, and Nth-from-end problems in O(1) space.
- Reversing a list iteratively (`prev`, `curr`, `nextNode`) is a must-memorize building block.
- Doubly linked lists + [hash maps](/blog/hash-tables) power **LRU caches** in O(1).

**Continue learning:** Contrast with contiguous memory in [Arrays](/blog/arrays), apply linked structures to [Stacks](/blog/stacks) and [Queues](/blog/queues), or review every core pattern in [Top Data Structures for Interviews](/blog/top-data-structures-interviews).

---

📌 **Full visual guide & structured path:** [TechPaths — Linked Lists — Singly and Doubly](https://www.techpaths.dev/blog/linked-lists) · [Browse Learning Paths](https://www.techpaths.dev/learn)
