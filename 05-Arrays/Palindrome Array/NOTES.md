# Palindrome Array

## Idea

Make a reversed copy and check that it matches the original.

## How the code works

1. Copy the elements from last to first into `newArr`.
2. `every` compares each position.

Example: `[1,2,2,1]` → true. `[1,2,3]` → false.

## Complexity

- **Time: O(n)**, because one pass to copy and one to compare.
- **Space: O(n)**, because `newArr` is a full copy.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem expects **O(1)** space. Compare from both ends instead:

```js
for (let i = 0, j = arr.length - 1; i < j; i++, j--) {
    if (arr[i] !== arr[j]) return false;
}
return true;
```
