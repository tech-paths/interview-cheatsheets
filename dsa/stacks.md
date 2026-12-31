# Stacks — LIFO and Real-World Uses

> Stacks are everywhere — your browser's back button, function call management, undo/redo. Learn how they work and how to use them to solve problems.
> **Topic:** DSA · **Read time:** 9 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/stacks)**

## What is a Stack?

A stack is a **Last In, First Out (LIFO)** data structure. The last element added is the first one removed — like a stack of plates.


```mermaid
graph TD
    Push[Push 30] --> S3[30 - top]
    S3 --> S2[20]
    S2 --> S1[10 - bottom]
    Pop[Pop returns 30] -.-> S3
    style S3 fill:#6366f1,color:#fff
    style Push fill:#10b981,color:#fff
    style Pop fill:#ef4444,color:#fff
```


---

## Core Operations — All O(1)


**Java:**

```java
class Stack {
    private List<Integer> data;

    public Stack() {
        data = new ArrayList<>();
    }

    public void push(int val) {
        data.add(val);             // O(1)
    }

    public int pop() {
        return data.remove(data.size() - 1); // O(1)
    }

    public int peek() {
        return data.get(data.size() - 1);    // O(1) — look without removing
    }

    public boolean isEmpty() {
        return data.isEmpty();
    }

    public int size() {
        return data.size();
    }
}
```

**Python:**

```python
class Stack:
    def __init__(self) -> None:
        self._data: list[int] = []

    def push(self, val: int) -> None:
        self._data.append(val)  # O(1) amortized

    def pop(self) -> int:
        return self._data.pop()  # O(1)

    def peek(self) -> int:
        return self._data[-1]    # O(1) — look without removing

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def size(self) -> int:
        return len(self._data)
```


In Java, avoid the legacy `java.util.Stack` class in production and modern interviews — it extends `Vector`, so **every method is `synchronized`**, adding unnecessary locking overhead in single-threaded code. Prefer `Deque<Integer> stack = new ArrayDeque<>()` (`push`, `pop`, `peek`).

| Choice | Thread-safe? | Overhead | Recommendation |
|---|---|---|---|
| `ArrayDeque` | No | Lowest (contiguous ring buffer) | **Default choice** for stacks & queues |
| `Stack` (legacy) | Yes (`Vector` lock) | Higher (synchronized on every call) | Avoid in new code |
| `LinkedList` | No | Node allocation per push | Use only if `null` elements are needed |

*(Note: `ArrayDeque` throws `NullPointerException` if you push `null`, and `pop()` throws `NoSuchElementException` when empty.)*

---

## Real-World Uses


```mermaid
graph LR
    Stack[Stack Uses] --> Browser[Browser back button]
    Stack --> Undo[Undo and redo]
    Stack --> Call[Function call stack]
    Stack --> Parse[Expression parsing]
    Stack --> DFS[DFS traversal]
    style Stack fill:#6366f1,color:#fff
    style Browser fill:#3b82f6,color:#fff
    style Undo fill:#3b82f6,color:#fff
    style Call fill:#10b981,color:#fff
    style Parse fill:#f59e0b,color:#fff
    style DFS fill:#f59e0b,color:#fff
```


### The Call Stack
Every function call pushes a frame, every return pops it:
```
main() calls foo()
foo() calls bar()

Stack: [main | foo | bar]  ← bar is executing
bar returns → Stack: [main | foo]
foo returns → Stack: [main]
```

---

## Classic Stack Problems

### Valid Parentheses

**Java:**

```java
public boolean isValid(String s) {
    Stack<Character> stack = new Stack<>();
    for (char ch : s.toCharArray()) {
        if (ch == '(' || ch == '{' || ch == '[') {
            stack.push(ch);
        } else if (ch == ')' || ch == '}' || ch == ']') {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if ((ch == ')' && top != '(') ||
                (ch == '}' && top != '{') ||
                (ch == ']' && top != '[')) {
                return false;
            }
        }
    }
    return stack.isEmpty();
}

// isValid("()[]{}")  -> true
// isValid("([)]")    -> false
```

**Python:**

```python
def is_valid(s: str) -> bool:
    stack: list[str] = []
    pairs = {")": "(", "}": "{", "]": "["}
    openers = set(pairs.values())

    for ch in s:
        if ch in openers:
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False

    return not stack

# is_valid("()[]{}")  -> True
# is_valid("([)]")    -> False
```


### Evaluate Reverse Polish Notation

**Java:**

```java
public int evalRPN(String[] tokens) {
    Stack<Integer> stack = new Stack<>();
    for (String token : tokens) {
        if ("+-*/".contains(token)) {
            int b = stack.pop();
            int a = stack.pop();
            switch (token) {
                case "+": stack.push(a + b); break;
                case "-": stack.push(a - b); break;
                case "*": stack.push(a * b); break;
                case "/": stack.push(a / b); break;
            }
        } else {
            stack.push(Integer.parseInt(token));
        }
    }
    return stack.pop();
}

// evalRPN(new String[]{"2","1","+","3","*"})  -> (2+1)*3 = 9
```

**Python:**

```python
def eval_rpn(tokens: list[str]) -> int:
    stack: list[int] = []
    operators = {"+", "-", "*", "/"}

    for token in tokens:
        if token in operators:
            b = stack.pop()
            a = stack.pop()
            if token == "+":
                stack.append(a + b)
            elif token == "-":
                stack.append(a - b)
            elif token == "*":
                stack.append(a * b)
            else:
                stack.append(int(a / b))  # truncate toward zero
        else:
            stack.append(int(token))

    return stack.pop()

# eval_rpn(["2", "1", "+", "3", "*"])  -> (2+1)*3 = 9
```


### Monotonic Stack — Next Greater Element

**Java:**

```java
public int[] nextGreater(int[] arr) {
    int[] result = new int[arr.length];
    Arrays.fill(result, -1);
    Stack<Integer> stack = new Stack<>(); // stores indices

    for (int i = 0; i < arr.length; i++) {
        while (!stack.isEmpty() && arr[stack.peek()] < arr[i]) {
            int idx = stack.pop();
            result[idx] = arr[i]; // arr[i] is the next greater for idx
        }
        stack.push(i);
    }

    return result;
}

// nextGreater(new int[]{2, 1, 2, 4, 3})  -> [4, 2, 4, -1, -1]
```

**Python:**

```python
def next_greater(arr: list[int]) -> list[int]:
    result = [-1] * len(arr)
    stack: list[int] = []  # stores indices

    for i, val in enumerate(arr):
        while stack and arr[stack[-1]] < val:
            idx = stack.pop()
            result[idx] = val  # val is the next greater for idx
        stack.append(i)

    return result

# next_greater([2, 1, 2, 4, 3])  -> [4, 2, 4, -1, -1]
```



```mermaid
graph LR
    subgraph Input[Input - 2 1 2 4 3]
        A[2] --> B[1] --> C[2] --> D[4] --> E[3]
    end
    subgraph Output[Next Greater - 4 2 4 -1 -1]
        R1[4] --> R2[2] --> R3[4] --> R4[-1] --> R5[-1]
    end
    style D fill:#10b981,color:#fff
```


### Step-by-Step Monotonic Stack Trace (`[2, 1, 2, 4, 3]`)

The stack always stores **indices** whose values are **strictly decreasing** from bottom to top — waiting for a bigger number to arrive:

| Step `i` | `arr[i]` | Action | Stack indices (values) | `result` |
|---|---|---|---|---|
| 0 | `2` | Push `0` | `[0 (2)]` | `[-1, -1, -1, -1, -1]` |
| 1 | `1` | `1 < 2`, push `1` | `[0 (2), 1 (1)]` | `[-1, -1, -1, -1, -1]` |
| 2 | `2` | `2 > 1` → pop `1`, set `result[1] = 2`. `2 == 2` (stop). Push `2`. | `[0 (2), 2 (2)]` | `[-1, 2, -1, -1, -1]` |
| 3 | `4` | `4 > 2` → pop `2`, set `result[2] = 4`; `4 > 2` → pop `0`, set `result[0] = 4`. Push `3`. | `[3 (4)]` | `[4, 2, 4, -1, -1]` |
| 4 | `3` | `3 < 4`, push `4` | `[3 (4), 4 (3)]` | `[4, 2, 4, -1, -1]` |

Each index is pushed **once** and popped **at most once**, so even though there is a `while` loop inside the `for` loop, total runtime is **O(n)** — not O(n²).

---

## Recursion ↔ Explicit Stack

Every recursive function implicitly uses the runtime **call stack** (see [Recursion](/blog/recursion)). That means any recursive algorithm — especially DFS on deep graphs or trees — can be rewritten iteratively with an explicit `ArrayDeque` to prevent `StackOverflowError`. For example, iterative DFS simply pushes neighbors onto a stack instead of recursing, whereas swapping that stack for a [queue](/blog/queues) switches the traversal to BFS. Compare both templates in [BFS and DFS](/blog/bfs-dfs).

---

## Common Interview Pitfalls

1. **Calling `pop()` or `peek()` without checking `isEmpty()`:** In Java, `ArrayDeque` throws `NoSuchElementException` and `Stack` throws `EmptyStackException`. Always guard closing-bracket matches or `while` loops with `!stack.isEmpty()`.
2. **Checking only during the loop in Valid Parentheses:** Input `"((("` never hits a mismatch inside the loop. You must return `stack.isEmpty()` at the end so unclosed openers fail properly.
3. **Swapping operand order in RPN evaluation:** When popping `b = stack.pop(); a = stack.pop();`, compute `a - b` and `a / b`, **not** `b - a` or `b / a` — because the right-hand operand was pushed last and pops first.
4. **Storing values instead of indices in monotonic stacks:** If an interview asks for **distances** (like "Daily Temperatures"), storing raw values loses position information. Default to storing indices.
5. **Stack overflow on deep recursion or cyclic linked lists:** Know when an explicit stack or iterative pointer approach (see [Linked Lists](/blog/linked-lists)) keeps heap usage predictable.

---

## Min Stack — O(1) Minimum


**Java:**

```java
class MinStack {
    private Deque<Integer> stack;
    private Deque<Integer> minStack; // tracks minimums

    public MinStack() {
        stack = new ArrayDeque<>();
        minStack = new ArrayDeque<>();
    }

    public void push(int val) {
        stack.push(val);
        int minVal = minStack.isEmpty() ? val : Math.min(val, minStack.peek());
        minStack.push(minVal);
    }

    public void pop() {
        stack.pop();
        minStack.pop();
    }

    public int getMin() {
        return minStack.peek();      // O(1)!
    }
}
```

**Python:**

```python
class MinStack:
    def __init__(self) -> None:
        self._stack: list[int] = []
        self._min_stack: list[int] = []  # tracks minimums

    def push(self, val: int) -> None:
        self._stack.append(val)
        min_val = val if not self._min_stack else min(val, self._min_stack[-1])
        self._min_stack.append(min_val)

    def pop(self) -> None:
        self._stack.pop()
        self._min_stack.pop()

    def get_min(self) -> int:
        return self._min_stack[-1]       # O(1)!
```


---

## Stack vs Queue

| | Stack | Queue |
|---|---|---|
| Order | LIFO — last in, first out | FIFO — first in, first out |
| Add | push to top | enqueue to back |
| Remove | pop from top | dequeue from front |
| Use case | DFS, undo, call stack | BFS, task scheduling |

---

## Key Takeaway

- Stack = LIFO, all operations O(1) — default to **`ArrayDeque`** in Java, not legacy `Stack`.
- Use a stack when you need to **reverse**, **match pairs**, or **defer work** until a later element arrives.
- **Monotonic stack** solves "next greater/smaller element" problems in O(n) amortized time.
- The call stack in your program IS a stack — [recursion](/blog/recursion) uses it implicitly.

**Continue learning:** Compare LIFO vs FIFO in [Queues](/blog/queues), master call-stack thinking in [Recursion](/blog/recursion), apply stacks to graphs in [BFS and DFS](/blog/bfs-dfs), or review the full roadmap in [Top Data Structures for Interviews](/blog/top-data-structures-interviews) and [Coding Interview Algorithms Guide](/blog/coding-interview-algorithms-guide).

---

📌 **Full visual guide & structured path:** [TechPaths — Stacks — LIFO and Real-World Uses](https://www.techpaths.dev/blog/stacks) · [Browse Learning Paths](https://www.techpaths.dev/learn)
