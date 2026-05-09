# 344. Reverse String — Stack Solution Documentation - Leetcode

## Problem Description

Write a function that reverses a string.

The input string is provided as a list of characters `s`.

The string must be reversed by modifying the original list in-place.

---

# Function Definition

```python id="zq0w6g"
class Solution:
    def reverseString(self, s: List[str]) -> None:
```

---

# Parameters

| Parameter | Type        | Description                                |
| --------- | ----------- | ------------------------------------------ |
| `s`       | `List[str]` | A list containing characters of the string |

---

# Return Value

| Return Type | Description                                                          |
| ----------- | -------------------------------------------------------------------- |
| `None`      | The function modifies the list directly and does not return anything |

---

# Stack Solution

```python id="q92sdt"
class Solution:
    def reverseString(self, s: List[str]) -> None:
        """
        Do not return anything, modify s in-place instead.
        """

        # Create an empty stack
        stack = []

        # Push all characters into the stack
        for i in s:
            stack.append(i)

        # Pop characters from the stack
        # and place them back into the list
        for i in range(len(s)):
            s[i] = stack.pop()
```

---

# Example 1

## Input

```python id="tgh3ql"
s = ["h","e","l","l","o"]
```

## Output

```python id="odjlwm"
["o","l","l","e","h"]
```

---

# Example 2

## Input

```python id="d2w9jl"
s = ["H","a","n","n","a","h"]
```

## Output

```python id="c1e1y4"
["h","a","n","n","a","H"]
```

---

# Step-by-Step Explanation

## Initial List

```python id="1qst4z"
["h","e","l","l","o"]
```

---

## Step 1: Push Characters Into Stack

```python id="3chfxj"
stack = ["h", "e", "l", "l", "o"]
```

A stack follows the **Last In, First Out (LIFO)** rule.

The last item added is removed first.

---

## Step 2: Pop Characters Back Into the List

### First Pop

```python id="4v93og"
stack.pop() → "o"
```

List becomes:

```python id="p8gcq0"
["o","e","l","l","o"]
```

---

### Second Pop

```python id="p5myx4"
stack.pop() → "l"
```

List becomes:

```python id="4x9r4f"
["o","l","l","l","o"]
```

---

### Continue Until Stack Is Empty

Final list:

```python id="0ekxgf"
["o","l","l","e","h"]
```

---

# Important Concepts

## What Is a Stack?

A stack is a data structure that follows:

```python id="9sdd0l"
Last In, First Out (LIFO)
```

Example:

```python id="yqarfh"
stack = []

stack.append("a")
stack.append("b")
stack.append("c")
```

Stack becomes:

```python id="vtv7gu"
["a", "b", "c"]
```

Removing elements:

```python id="hax3fb"
stack.pop()  # removes "c"
```

---

# Why Does This Reverse the String?

The last character added to the stack is removed first.

Example:

```python id="ryv2c4"
["h","e","l","l","o"]
```

Characters are removed in this order:

```python id="wzjlwm"
"o", "l", "l", "e", "h"
```

This naturally reverses the string.

---

# Time Complexity

## Time Complexity

```python id="7brt3n"
O(n)
```

* One loop to push elements
* One loop to pop elements

---

## Space Complexity

```python id="1jlwm9"
O(n)
```

Because an additional stack is used to store characters.

---

# Note About the Problem Requirement

The original problem asks for:

```python id="pgt4o6"
O(1) extra memory
```

The stack solution uses extra memory:

```python id="0nl0fx"
O(n)
```

So while this solution works correctly, the two-pointer approach is more optimal for this problem.
