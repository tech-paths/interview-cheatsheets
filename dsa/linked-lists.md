# Linked Lists — Singly and Doubly

> Linked lists are the gateway to understanding pointers, dynamic memory, and how more complex data structures like stacks and queues are built.
> **Topic:** DSA · **Read time:** 5 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/linked-lists)**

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
```java
public void prepend(int val) {
    Node node = new Node(val);
    node.next = this.head;
    this.head = node;
}
```

### Insert at tail — O(n)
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

### Delete a value — O(n)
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

### Reverse a linked list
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

---

## Key Takeaway

- Linked lists excel at O(1) insert/delete at head — arrays can't match this
- **Two pointers** (slow/fast) solve most linked list problems
- Reversing a linked list is a fundamental operation — memorize it
- Doubly linked lists power LRU caches, browser history, and undo/redo

---

📌 **Full visual guide & structured path:** [TechPaths — Linked Lists — Singly and Doubly](https://www.techpaths.dev/blog/linked-lists) · [Browse Learning Paths](https://www.techpaths.dev/learn)
