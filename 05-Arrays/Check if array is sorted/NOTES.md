# Check if array is sorted

## Idea

An array is sorted if no element is bigger than the one after it.

## How the code works

1. Compare each neighbouring pair.
2. If one pair is out of order, return `false` at once.
3. Otherwise return `true`.

Example: `[90,80,100]` → 90 > 80 → false.

## Complexity

- **Time: O(n)**, because one comparison per neighbouring pair; it stops early if unsorted.
- **Space: O(1)**, because only the index.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal.
