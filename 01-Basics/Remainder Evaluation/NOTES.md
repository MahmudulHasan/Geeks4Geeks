# Remainder Evaluation

## Idea

Use the remainder operator `%`.

## How the code works

1. If `n1` is smaller than `n2`, the remainder is `n1` itself.
2. Otherwise return `n1 % n2`.

Example: `5, 3` → 2. `5, 10` → 5.

## Complexity

- **Time: O(1)**, because one comparison and one operation.
- **Space: O(1)**, because no extra storage.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The `if` is not needed, because `%` already returns `n1` when `n1 < n2`: `return n1 % n2;`
