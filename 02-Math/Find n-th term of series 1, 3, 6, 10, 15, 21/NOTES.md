# Find n-th term of series 1, 3, 6, 10, 15, 21

## Idea

These are triangular numbers: the n-th term is 1 + 2 + ... + n.

## How the code works

There is **no solution file** in this folder yet. A solution looks like this:

```js
class Solution {
    findNthTerm(n) {
        return (n * (n + 1)) / 2;
    }
}
```

Example: `n = 4` → 4×5/2 = 10.

## Complexity

- **Time: O(1)**, because one formula.
- **Space: O(1)**, because no extra storage.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Add the solution file to this folder. Check the function name against the GeeksforGeeks template.
