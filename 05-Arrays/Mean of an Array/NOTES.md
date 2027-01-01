# Mean of an Array

## Idea

Add everything, divide by the count and round down.

## How the code works

1. Sum all elements.
2. Return `Math.floor(sum / arr.length)`.

Example: `[1,3,4,2,6,5,8,7]` → 36 / 8 → 4.

## Complexity

- **Time: O(n)**, because every element is added once.
- **Space: O(1)**, because one running sum.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. `arr.reduce((a, b) => a + b, 0)` can replace the loop.
