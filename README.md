# 344. Reverse String — Documentation - Leetcode Question

## Problem Description

Write a function that reverses a string.

The input is provided as an array of characters `s`.

The string must be reversed **in-place**, meaning:

* You must modify the original array directly
* You cannot create another large array
* Extra memory usage must be `O(1)`

---

# Function Definition

```python id="6sqnzd"
class Solution:
    def reverseString(self, s: List[str]) -> None:
```

---

# Parameters

| Parameter | Type        | Description                                  |
| --------- | ----------- | -------------------------------------------- |
| `s`       | `List[str]` | A list of characters representing the string |

---

# Return Value

| Return Type | Description                                                          |
| ----------- | -------------------------------------------------------------------- |
| `None`      | The function modifies the list in-place and does not return anything |

---

# Example 1

## Input

```python id="0k6gnk"
s = ["h","e","l","l","o"]
```

## Output

```python id="wwz1rm"
["o","l","l","e","h"]
```

---

# Example 2

## Input

```python id="zbbmjv"
s = ["H","a","n","n","a","h"]
```

## Output

```python id="cck1os"
["h","a","n","n","a","H"]
```

---

# Solution Using Two Pointers

```python id="u84ut5"
class Solution:
    def reverseString(self, s: List[str]) -> None:

        # Pointer starting from the beginning
        left = 0

        # Pointer starting from the end
        right = len(s) - 1

        # Continue until pointers meet
        while left < right:

            # Swap characters
            s[left], s[right] = s[right], s[left]

            # Move pointers
            left += 1
            right -= 1
```

---

# Step-by-Step Explanation

## Initial List

```python id="y7v8d2"
["h","e","l","l","o"]
```

### Step 1

Swap:

```python id="gk9g9i"
"h" ↔ "o"
```

List becomes:

```python id="f8k9dz"
["o","e","l","l","h"]
```

---

### Step 2

Swap:

```python id="lmccp7"
"e" ↔ "l"
```

List becomes:

```python id="s8fx8q"
["o","l","l","e","h"]
```

---

### Step 3

Pointers meet → Stop.

Final result:

```python id="0z7d4d"
["o","l","l","e","h"]
```

---

# Why Use Two Pointers?

The two-pointer approach:

* Uses constant extra memory
* Reverses the list efficiently
* Swaps elements directly inside the original array

This satisfies the requirement:

```python id="rqx3x6"
O(1) extra memory
```

---

# Important Concepts

## In-Place Modification

Instead of creating a new list:

```python id="r6gk5v"
new_list = s[::-1]
```

we modify the original list directly.

---

## Swapping Elements

Python allows swapping in one line:

```python id="0b8nhd"
s[left], s[right] = s[right], s[left]
```

---

## Two Pointer Technique

One pointer starts at the beginning:

```python id="0u5f2y"
left = 0
```

Another starts at the end:

```python id="53gdf7"
right = len(s) - 1
```

Both move toward the center.

---

# Time Complexity

The algorithm visits each character once.

* **Time Complexity:** `O(n)`
* **Space Complexity:** `O(1)`

Where `n` is the length of the string.

---

# Alternative Solution Using Built-In Function

```python id="qpr7ic"
class Solution:
    def reverseString(self, s: List[str]) -> None:
        s.reverse()
```

This is shorter, but interviewers often prefer the manual two-pointer solution.
