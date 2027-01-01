# Small Factorial

## Idea

Multiply all numbers from 1 to `n`.

## How the code works

1. Start with `fact = 1`.
2. Multiply by each `i` up to `n`.

Example: 5 → 120.

## Complexity

- **Time: O(n)**, because one multiplication per number up to n.
- **Space: O(1)**, because one running product.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. With `n ≤ 18` the result still fits exactly in a JavaScript number. Larger values would need `BigInt`.
