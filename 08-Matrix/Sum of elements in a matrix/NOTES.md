# Sum of elements in a matrix

## Idea

Visit every cell and add it.

## How the code works

1. The outer loop goes over `N` rows.
2. The inner loop goes over `M` columns.
3. Add each value to `sum`.

Example: `[[1,0,1],[-8,9,-2]]` → 1.

## Complexity

- **Time: O(N × M)**, because every cell is added once.
- **Space: O(1)**, because one running sum.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal.
