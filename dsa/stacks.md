# Stacks — LIFO and Real-World Uses

> Stacks are everywhere — your browser's back button, function call management, undo/redo. Learn how they work and how to use them to solve problems.
> **Topic:** DSA · **Read time:** 4 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/stacks)**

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

In Java, you can use the built-in `Stack` class, or more preferably, `Deque` implementations like `ArrayDeque` which provide `push()` and `pop()` methods.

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

### Evaluate Reverse Polish Notation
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

### Monotonic Stack — Next Greater Element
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


---

## Min Stack — O(1) Minimum

```java
class MinStack {
    private Stack<Integer> stack;
    private Stack<Integer> minStack; // tracks minimums

    public MinStack() {
        stack = new Stack<>();
        minStack = new Stack<>();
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

- Stack = LIFO, all operations O(1)
- Use a stack when you need to **reverse** something or **match pairs**
- **Monotonic stack** solves "next greater/smaller element" problems
- The call stack in your program IS a stack — recursion uses it implicitly

---

📌 **Full visual guide & structured path:** [TechPaths — Stacks — LIFO and Real-World Uses](https://www.techpaths.dev/blog/stacks) · [Browse Learning Paths](https://www.techpaths.dev/learn)
