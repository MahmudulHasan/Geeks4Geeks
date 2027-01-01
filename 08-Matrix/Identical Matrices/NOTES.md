# Identical Matrices

## Idea

Compare the two matrices cell by cell.

## How the code works

1. Loop over rows and columns.
2. Return 0 at the first difference.
3. If none is found, return 1.

## Complexity

- **Time: O(n²)**, because all n × n cells may be compared.
- **Space: O(1)**, because only the indexes.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. The `break` after `return 0` never runs, so remove it.
