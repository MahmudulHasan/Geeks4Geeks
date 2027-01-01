# Square Root

## Idea

Return the whole part of the square root.

## How the code works

1. `Math.sqrt(n)` computes the root.
2. `Math.floor` drops the decimals.

Example: 11 → 3.31 → 3.

## Complexity

- **Time:** **O(1)**.
- **Space:** **O(1)**.

## What can be better

Fine. If an interviewer forbids `Math.sqrt`, binary search between 1 and `n` takes O(log n).
