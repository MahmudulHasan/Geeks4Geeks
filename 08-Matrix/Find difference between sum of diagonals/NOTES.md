# Find difference between sum of diagonals

## Idea

Add both diagonals in one loop and return the absolute difference.

## How the code works

1. The main diagonal is `grid[i][i]`.
2. The other diagonal is `grid[i][n-1-i]`.
3. Return `|primarySum − secondarySum|`.

Example: `[[1,2,3],[4,5,6],[7,8,9]]` → 15 and 15 → 0.

## Complexity

- **Time: O(n)**, because one loop picks one cell from each diagonal per row, without reading the other cells.
- **Space: O(1)**, because two sums.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal.
