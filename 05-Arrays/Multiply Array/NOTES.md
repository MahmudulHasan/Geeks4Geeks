# Multiply Array

## Idea

Multiply all the elements together.

## How the code works

1. Start with `multi = 1`.
2. Multiply it by each element.

Example: `{1,2,3,4,5}` → 120.

## Complexity

- **Time: O(n)**, because one multiplication per element.
- **Space: O(1)**, because one running product.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. With at most 10 values of at most 5, `int` is enough. Larger inputs would need `long long`.
