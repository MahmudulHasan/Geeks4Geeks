# Exceptionally odd

## Idea

XOR all numbers. Pairs cancel out (`x ^ x = 0`), leaving the number that appears an odd number of times.

## How the code works

1. Start with 0.
2. XOR every element into it.
3. What is left is the answer.

Example: `[1,2,3,2,3,1,3]` → 3.

## Complexity

- **Time: O(n)**, because each element is XORed once.
- **Space: O(1)**, because one variable.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. `result` would be a clearer name than `count`, since it does not count anything.
