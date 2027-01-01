# The dice problem

## Idea

Return the number on the opposite face of a die.

## How the code works

Each `if` maps a face to its opposite: 1↔6, 2↔5, 3↔4.

Example: `n = 2` → 5.

## Complexity

- **Time: O(1)**, because at most six comparisons.
- **Space: O(1)**, because no extra storage.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Opposite faces always add up to 7, so one line is enough: `return 7 - n;`
