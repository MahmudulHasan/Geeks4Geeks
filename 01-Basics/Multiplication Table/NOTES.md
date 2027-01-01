# Multiplication Table

## Idea

Return `N×1` to `N×10` as an array.

## How the code works

1. Start with an empty array.
2. Loop `i` from 1 to 10 and push `N * i`.

Example: `N = 9` → `[9, 18, 27, ..., 90]`.

## Complexity

- **Time: O(1)**, because the loop always runs 10 times.
- **Space: O(1)**, because the array always has 10 items.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal. A one-line form: `return Array.from({ length: 10 }, (_, i) => N * (i + 1));`
