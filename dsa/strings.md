# Strings — Manipulation and Patterns

> Strings are in almost every coding interview. Master the core techniques — sliding window, two pointers, hashing — and you'll handle any string problem.
> **Topic:** DSA · **Read time:** 11 min read · **[Interactive version on TechPaths →](https://www.techpaths.dev/blog/strings)**

## Strings in Memory

A string is a sequence of characters stored as an array of bytes. In most languages, strings are **immutable** — operations like concatenation create new strings rather than modifying the original.


**Java:**

```java
String s = "hello";
// Strings are immutable in Java
// s.charAt(0) = 'H'; // ❌ Compiler error

s = "H" + s.substring(1); // ✅ creates a new string "Hello"
```

**Python:**

```python
s = "hello"
# Strings are immutable in Python
# s[0] = "H"  # ❌ TypeError

s = "H" + s[1:]  # ✅ creates a new string "Hello"
```


**Implication:** Concatenating strings in a loop is O(n²) — use a `StringBuilder` instead.


**Java:**

```java
// ❌ O(n²) — creates a new string each iteration
String result = "";
for (char c : chars) {
    result += c;
}

// ✅ O(n) — use StringBuilder
StringBuilder sb = new StringBuilder();
for (char c : chars) {
    sb.append(c);
}
String result = sb.toString();
```

**Python:**

```python
# ❌ O(n²) — creates a new string each iteration
result = ""
for c in chars:
    result += c

# ✅ O(n) — collect in a list and join
parts: list[str] = []
for c in chars:
    parts.append(c)
result = "".join(parts)
```


---

## Essential String Operations

| Operation | Java | Time |
|---|---|---|
| Length | `s.length()` | O(1) |
| Access char | `s.charAt(i)` | O(1) |
| Substring | `s.substring(i, j)` | O(j-i) |
| Concatenate | `s1 + s2` | O(n) |
| Find substring | `s.indexOf(t)` | O(n·m) |
| Split | `s.split(" ")` | O(n) |
| Join | `String.join("", arr)` | O(n) |
| Reverse | `new StringBuilder(s).reverse().toString()` | O(n) |
| Lower/Upper | `s.toLowerCase()` | O(n) |

---

## Pattern 1 — Two Pointers

Use when checking palindromes, reversing, or comparing from both ends.

### Valid Palindrome

**Java:**

```java
public boolean isPalindrome(String s) {
    int left = 0, right = s.length() - 1;
    while (left < right) {
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) {
            left++;
        }
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) {
            right--;
        }
        if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}

// isPalindrome("A man, a plan, a canal: Panama")  -> true
```

**Python:**

```python
def is_palindrome(s: str) -> bool:
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True

# is_palindrome("A man, a plan, a canal: Panama")  -> True
```


### Reverse Words in a String

**Java:**

```java
public String reverseWords(String s) {
    String[] words = s.trim().split("\\s+");
    StringBuilder sb = new StringBuilder();
    for (int i = words.length - 1; i >= 0; i--) {
        sb.append(words[i]);
        if (i > 0) sb.append(" ");
    }
    return sb.toString();
}

// reverseWords("  hello world  ")  -> "world hello"
```

**Python:**

```python
def reverse_words(s: str) -> str:
    words = s.split()
    return " ".join(reversed(words))

# reverse_words("  hello world  ")  -> "world hello"
```


---

## Pattern 2 — Sliding Window

Use for substrings with constraints — longest, shortest, with/without repeats.

### Longest Substring Without Repeating Characters

**Java:**

```java
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> charIndex = new HashMap<>();
    int left = 0, maxLen = 0;

    for (int right = 0; right < s.length(); right++) {
        char ch = s.charAt(right);
        if (charIndex.containsKey(ch) && charIndex.get(ch) >= left) {
            left = charIndex.get(ch) + 1; // shrink window
        }
        charIndex.put(ch, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }

    return maxLen;
}

// lengthOfLongestSubstring("abcabcbb")  -> 3 ("abc")
```

**Python:**

```python
def length_of_longest_substring(s: str) -> int:
    char_index: dict[str, int] = {}
    left = 0
    max_len = 0

    for right, ch in enumerate(s):
        if ch in char_index and char_index[ch] >= left:
            left = char_index[ch] + 1  # shrink window
        char_index[ch] = right
        max_len = max(max_len, right - left + 1)

    return max_len

# length_of_longest_substring("abcabcbb")  -> 3 ("abc")
```



```mermaid
graph LR
    subgraph Window[Sliding Window on abcabcbb]
        S1[a b c - len 3]
        S2[b c a - len 3]
        S3[c a b - len 3]
        S4[a b c - len 3]
        S5[b c - len 2]
        S6[b - len 1]
    end
    style S1 fill:#10b981,color:#fff
```


### Minimum Window Substring

**Java:**

```java
public String minWindow(String s, String t) {
    if (s.length() == 0 || t.length() == 0) return "";
    int[] need = new int[128];
    for (char c : t.toCharArray()) need[c]++;
    
    int missing = t.length(), left = 0;
    int[] ans = {-1, 0, 0}; // length, left, right

    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        if (need[c] > 0) missing--;
        need[c]--;

        while (missing == 0) { // valid window found
            if (ans[0] == -1 || right - left + 1 < ans[0]) {
                ans[0] = right - left + 1;
                ans[1] = left;
                ans[2] = right;
            }
            char leftChar = s.charAt(left);
            need[leftChar]++;
            if (need[leftChar] > 0) missing++;
            left++;
        }
    }

    return ans[0] == -1 ? "" : s.substring(ans[1], ans[2] + 1);
}
```

**Python:**

```python
from collections import Counter

def min_window(s: str, t: str) -> str:
    if not s or not t:
        return ""
    need = Counter(t)

    missing = len(t)
    left = 0
    best = (-1, 0, 0)  # length, left, right

    for right, c in enumerate(s):
        if need[c] > 0:
            missing -= 1
        need[c] -= 1

        while missing == 0:  # valid window found
            if best[0] == -1 or right - left + 1 < best[0]:
                best = (right - left + 1, left, right)
            left_char = s[left]
            need[left_char] += 1
            if need[left_char] > 0:
                missing += 1
            left += 1

    return "" if best[0] == -1 else s[best[1] : best[2] + 1]
```


---

## Pattern 3 — Hashing / Frequency Count

Use for anagrams, character frequency problems.

### Valid Anagram

**Java:**

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) return false;
    int[] count = new int[26];
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }
    for (int c : count) {
        if (c != 0) return false;
    }
    return true;
}
```

**Python:**

```python
def is_anagram(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    count = [0] * 26
    for cs, ct in zip(s, t):
        count[ord(cs) - ord("a")] += 1
        count[ord(ct) - ord("a")] -= 1
    return all(c == 0 for c in count)
```


### Group Anagrams

**Java:**

```java
import java.util.*;

public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = new String(chars); // canonical form
        groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(groups.values());
}

// groupAnagrams(new String[]{"eat","tea","tan","ate","nat","bat"})
// [["eat","tea","ate"], ["tan","nat"], ["bat"]]
```

**Python:**

```python
from collections import defaultdict

def group_anagrams(strs: list[str]) -> list[list[str]]:
    groups: dict[str, list[str]] = defaultdict(list)
    for s in strs:
        key = "".join(sorted(s))  # canonical form
        groups[key].append(s)
    return list(groups.values())

# group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"])
# [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```


---

## Pattern 4 — String Matching (KMP)

For finding a pattern in a string efficiently — O(n+m) instead of O(n·m).


**Java:**

```java
public List<Integer> kmpSearch(String text, String pattern) {
    int m = pattern.length();
    int[] fail = new int[m];
    int j = 0;
    // Build failure function
    for (int i = 1; i < m; i++) {
        while (j > 0 && pattern.charAt(i) != pattern.charAt(j)) {
            j = fail[j - 1];
        }
        if (pattern.charAt(i) == pattern.charAt(j)) {
            j++;
        }
        fail[i] = j;
    }

    // Search
    j = 0;
    List<Integer> results = new ArrayList<>();
    for (int i = 0; i < text.length(); i++) {
        while (j > 0 && text.charAt(i) != pattern.charAt(j)) {
            j = fail[j - 1];
        }
        if (text.charAt(i) == pattern.charAt(j)) {
            j++;
        }
        if (j == m) {
            results.add(i - m + 1);
            j = fail[j - 1];
        }
    }
    return results;
}
```

**Python:**

```python
def kmp_search(text: str, pattern: str) -> list[int]:
    m = len(pattern)
    fail = [0] * m
    j = 0
    # Build failure function
    for i in range(1, m):
        while j > 0 and pattern[i] != pattern[j]:
            j = fail[j - 1]
        if pattern[i] == pattern[j]:
            j += 1
        fail[i] = j

    # Search
    j = 0
    results: list[int] = []
    for i, ch in enumerate(text):
        while j > 0 and ch != pattern[j]:
            j = fail[j - 1]
        if ch == pattern[j]:
            j += 1
        if j == m:
            results.append(i - m + 1)
            j = fail[j - 1]
    return results
```


---

## Common Interview Problems

| Problem | Pattern | Key insight |
|---|---|---|
| Valid palindrome | Two pointers | Skip non-alphanumeric |
| Longest substring no repeat | Sliding window + hash | Track last seen index |
| Minimum window substring | Sliding window | Shrink when valid |
| Group anagrams | Hashing | Sorted string as key |
| Valid anagram | Frequency count | 26-char array |
| Longest palindromic substring | Expand around center | Check odd and even length |
| String compression | Two pointers | Count consecutive chars |
| Encode/decode strings | Delimiter encoding | Length-prefix protocol |

---

## Longest Palindromic Substring


**Java:**

```java
public String longestPalindrome(String s) {
    if (s == null || s.length() < 1) return "";
    int start = 0, end = 0;

    for (int i = 0; i < s.length(); i++) {
        int len1 = expand(s, i, i);     // odd length: "aba"
        int len2 = expand(s, i, i + 1); // even length: "abba"
        int len = Math.max(len1, len2);
        if (len > end - start) {
            start = i - (len - 1) / 2;
            end = i + len / 2;
        }
    }
    return s.substring(start, end + 1);
}

private int expand(String s, int left, int right) {
    while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
        left--;
        right++;
    }
    return right - left - 1;
}

// longestPalindrome("babad")  -> "bab"
```

**Python:**

```python
def longest_palindrome(s: str) -> str:
    if not s:
        return ""
    start = end = 0

    def expand(left: int, right: int) -> int:
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return right - left - 1

    for i in range(len(s)):
        len1 = expand(i, i)      # odd length: "aba"
        len2 = expand(i, i + 1)  # even length: "abba"
        length = max(len1, len2)
        if length > end - start:
            start = i - (length - 1) // 2
            end = i + length // 2

    return s[start : end + 1]

# longest_palindrome("babad")  -> "bab"
```


---

## Common String Interview Pitfalls

1. **Comparing strings with `==` instead of `.equals()` in Java:** `==` compares object references, not character content — always use `s1.equals(s2)` (or `Objects.equals(s1, s2)` when `null` is possible).
2. **Assuming `new int[26]` works for arbitrary Unicode / digits:** `s.charAt(i) - 'a'` throws `ArrayIndexOutOfBoundsException` on uppercase letters, spaces, or emoji. Use a `HashMap<Character, Integer>` (see [Hash Tables](/blog/hash-tables)) whenever the alphabet isn't guaranteed lowercase ASCII.
3. **Forgetting `split(" ")` produces empty tokens on multiple spaces:** Use `s.trim().split("\\s+")` when collapsing whitespace, and note `split(".")` treats `.` as a regex wildcard (escape as `"\\."`).
4. **Calling `s.substring()` repeatedly inside heavy loops:** Remember `substring` copies characters in modern Java (`O(k)` time & allocation). Prefer passing `(left, right)` indices until you need the final answer!

---

## Key Takeaway

- Strings are immutable — use `StringBuilder` not `+=` in loops (avoid hidden `O(n²)` copies; see [Big-O Notation](/blog/big-o-notation)).
- **[Two pointers](/blog/two-pointers)** — palindromes, reversal, comparison from both ends.
- **[Sliding window](/blog/sliding-window)** — longest/shortest substring with constraints.
- **[Hashing / frequency counts](/blog/hash-tables)** — anagrams and grouping; **[Tries](/blog/tries)** for autocomplete and prefix matching.
- Always clarify: ASCII or Unicode? Case sensitive? What counts as a valid character?

**Continue learning:** Pair string patterns with [Arrays](/blog/arrays), [Two Pointers](/blog/two-pointers), [Sliding Window](/blog/sliding-window), [Hash Tables](/blog/hash-tables), and [Tries](/blog/tries) — or review the complete prep map in [Coding Interview Algorithms Guide](/blog/coding-interview-algorithms-guide).

---

📌 **Full visual guide & structured path:** [TechPaths — Strings — Manipulation and Patterns](https://www.techpaths.dev/blog/strings) · [Browse Learning Paths](https://www.techpaths.dev/learn)
