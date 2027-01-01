# Intersection of Arrays with Distinct

## Idea

Count the values that are in both arrays.

## How the code works

1. Put `a` in a `Set`.
2. Keep the elements of `b` that are in the set.
3. Return how many there are. Values are distinct, so nothing is counted twice.

Example: `[89,24,75]` and `[89,2,4]` → 1.

## Complexity

- **Time: O(n + m)**, because building the set reads `a`, filtering reads `b`.
- **Space: O(n + m)**, because the set holds `a` and the new array holds the matches.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Time is optimal. Counting in a loop instead of `filter` avoids the extra array.
