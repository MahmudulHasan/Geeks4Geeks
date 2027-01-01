# Median of an Array

## Idea

Sort the array and take the middle.

## How the code works

1. Sort ascending.
2. Odd length: return the middle element.
3. Even length: return the average of the two middle elements.

Example: `[90,100,78,89,67]` → sorted, middle is 89.

## Complexity

- **Time: O(n log n)**, because sorting is the slow part; picking the middle is instant.
- **Space: O(1)**, because sorting happens in the same array (it may use some internal memory).

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Delete the commented-out `sortArr` code. `sort` also changes the input; use `[...arr].sort(...)` to keep it. For large arrays, **quickselect** finds the middle in O(n) on average.
