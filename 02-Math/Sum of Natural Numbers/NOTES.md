# Sum of Natural Numbers

## Idea

Add the numbers from 1 to `n`.

## How the code works

1. Start with `sum = 0`.
2. Add every `i` from 1 to `n`.

Example: 5 → 15.

## Complexity

- **Time: O(n)**, because one addition per number up to n.
- **Space: O(1)**, because one running sum.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Use the formula for **O(1)**: `return (n * (n + 1)) / 2;`
