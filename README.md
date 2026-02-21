# 📱 Algoscript – Mobile-Friendly Pseudocode For Algorithms

A compact pseudocode style guide designed for practicing algorithms on mobile.

The goal is simple:

* Reduce syntax noise
* Improve readability
* Focus on patterns, not language mechanics
* Make LeetCode-style problem solving easier to think through

This is **not** real TypeScript (it is based on typescript and python)
It is a simplified, consistent rule set for learning and clarity.

---

# 🎯 Core Principles

## 1. Use 2-Space Indentation

Compact and mobile-friendly.

```ts
left = 0
right = n - 1

while (left < right) {
  if (nums[left] < nums[right])
    left++
  else
    right--
}
```

---

## 2. Use TypeScript-Like Syntax (Without `let` / `const`)

Keep it minimal.

```ts
for (i = 0; i < nums.len; i++)
  sum += nums[i]
```

Avoid verbose boilerplate.

---

## 3. Use Short Variable Names (When Clear)

```ts
prev = null
curr = head

while (curr) {
  next = curr.next
  curr.next = prev
  prev = curr
  curr = next
}
```

Avoid unnecessary verbosity.

---

## 4. Standard Abbreviations

| Short | Meaning   |
| ----- | --------- |
| idx   | index     |
| len   | length    |
| max   | maximum   |
| min   | minimum   |
| freq  | frequency |
| prev  | previous  |
| curr  | current   |
| next  | next      |
| tmp   | temporary |
| arr   | array     |
| str   | string    |
| num   | number    |
| cnt   | count     |
| val   | value     |

Use `.len` instead of `.length`.

---

## 5. Condense Conditions (But Stay Vertical)

```ts
if (a > b && c < d)
  return true
```

Avoid long horizontal lines.

---

## 6. Inline Function Declarations (No Arrow Functions)

```ts
isAlpha(c) {
  return /[a-z0-9]/i.test(c)
}
```

---

## 7. Extract Complex Sub-Expressions

Prefer clarity over cleverness.

```ts
sub = s.slice(j, i)
hasWord = wordSet.has(sub)

if (dp[j] && hasWord)
```

---

## 8. Avoid Multi-Variable Assignments on One Line

```ts
twoBack = nums[0]
oneBack = max(nums[0], nums[1])
```

---

## 9. Extract Complex Boolean Logic

```ts
if (a)
  return true
if (b)
  return true
if (c)
  return true
```

---

## 10. Avoid One-Liners

```ts
for (x of nums)
  console.log(x)
```

Not:

```
for (x of nums) console.log(x)
```

---

## 11. Extract Nested Index Expressions

```ts
up = dp[i - 1][j]
left = dp[i][j - 1]
dp[i][j] = max(up, left)
```

Avoid cryptic nesting.

---

## 12. Comment Above Key Logic

Add short comments explaining:

* What a variable represents
* Why a condition exists
* Edge case handling
* What a step accomplishes

```ts
// Remove expired meetings from heap
while (heap.len > 0 && heap.peek() <= start)
  heap.pop()
```

Avoid obvious comments.

---

## 13. Avoid Bitwise Tricks When Math Is Clearer

```ts
return 2^depth - 1
```

Not:

```ts
return (1 << depth) - 1
```

Clarity over cleverness.

---

## 14. Make Hardcoded Arrays Vertical

```ts
directions = [
  [0, 1], [0, -1],
  [1, 0], [-1, 0],
  [1, 1], [1, -1],
  [-1, 1], [-1, -1]
]
```

---

## 15. Use Fake Helper Methods (For Readability)

These are conceptual helpers, not real TypeScript.

```ts
val = arr.last()
result.sort('desc')
```

---

# 📦 Common Patterns

## Array Operations

```ts
result = []
result.push(val)
result.pop()
result.sort()
result.slice(start, end)
```

---

## Map Operations

```ts
map = new Map()
map.set(key, val)
map.get(key)
map.has(key)
```

---

## String Operations

```ts
str.split(',')
str.join('')
str.toLowerCase()
str.charAt(i)
```

---

## Loop Variants

```ts
for (i = 0; i < arr.len; i++)
for (i = arr.len - 1; i >= 0; i--)
for (x of arr)
```

Nested:

```ts
for (i = 0; i < rows; i++) {
  for (j = 0; j < cols; j++)
    dp[i][j] = val
}
```

---

# 🧱 Common Data Structures

## Stack

```ts
class Stack {
  push(val)
  pop()
  peek()
}
```

---

## Queue

```ts
class Queue {
  enqueue(val)
  dequeue()
  peek()
}
```

---

## Min Heap

```ts
class MinHeap {
  push(val)
  pop()
  peek()
}
```

---

## Trie

```ts
class Trie {
  constructor()
  insert(word)
  search(word)
  startsWith(prefix)
}
```

---

# 🔁 Recursion Example

```ts
dfs(node) {
  if (!node)
    return 0

  left = dfs(node.left)
  right = dfs(node.right)

  return 1 + max(left, right)
}

return dfs(root)
```

---

# 🧠 Example Patterns

## Two Sum

```ts
seen = new Map()

for (i = 0; i < nums.len; i++) {
  needed = target - nums[i]

  if (seen.has(needed))
    return [seen.get(needed), i]

  seen.set(nums[i], i)
}
```

---

## Binary Search

```ts
left = 0
right = n - 1

while (left <= right) {
  mid = floor((left + right) / 2)

  if (nums[mid] === target)
    return mid

  if (nums[mid] < target)
    left = mid + 1
  else
    right = mid - 1
}

return -1
```

---

## Sliding Window

```ts
left = 0
maxLen = 0
freq = new Map()

for (right = 0; right < s.len; right++) {
  char = s[right]
  count = freq.get(char) || 0
  freq.set(char, count + 1)

  while (freq.size > k) {
    leftChar = s[left]
    count = freq.get(leftChar) - 1
    freq.set(leftChar, count)

    if (count === 0)
      freq.delete(leftChar)

    left++
  }

  maxLen = max(maxLen, right - left + 1)
}
```

---

# ✅ Commit Checklist

* Lines under ~30 characters
* No unnecessary braces
* Short, clear variable names
* Extract nested expressions
* No arrow functions
* Use `.len`
* Avoid obvious comments
* Prefer vertical structure over horizontal density
