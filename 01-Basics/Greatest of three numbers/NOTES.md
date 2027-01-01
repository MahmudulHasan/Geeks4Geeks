# Greatest of three numbers

## Idea

Compare the numbers and return the biggest.

## How the code works

1. Return `A` if it is greater than both others.
2. Otherwise return `B` if it is greater than both others.
3. Otherwise return `C`.

Example: `10, 3, 2` → 10.

## Complexity

- **Time: O(1)**, because a few comparisons.
- **Space: O(1)**, because no extra storage.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

**This has a bug.** When the two largest values are equal, both `>` checks fail and `C` is returned. For `5, 5, 1` the code returns `1` instead of `5`. Use:

```js
return Math.max(A, B, C);
```
