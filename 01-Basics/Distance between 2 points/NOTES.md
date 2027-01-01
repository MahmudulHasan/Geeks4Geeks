# Distance between 2 points

## Idea

Use the distance formula (Pythagoras) and round to the nearest integer.

## How the code works

1. `x1-x2` and `y1-y2` are the horizontal and vertical gaps.
2. Square both, add them, and take the square root (`** 0.5`).
3. `Math.round` gives the nearest integer.

Example: (0,0) and (2,-2) → √8 = 2.83 → 3.

## Complexity

- **Time: O(1)**, because a few arithmetic steps and one square root.
- **Space: O(1)**, because no extra storage.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Correct and optimal. `Math.round(Math.hypot(x1 - x2, y1 - y2))` is easier to read.
