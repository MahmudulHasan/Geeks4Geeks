# Sum of an AP

## Idea

An arithmetic progression is `a, a+d, a+2d, ...`. Add the first `n` terms.

## How the code works

1. `sum` holds the current term, starting at `a`.
2. `total` holds the running total, also starting at `a`.
3. Repeat `n − 1` times: move to the next term and add it.

Example: `n=5, a=1, d=3` → 1+4+7+10+13 = 35.

## Complexity

- **Time: O(n)**, because one step per term.
- **Space: O(1)**, because two running values.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

The problem expects **O(1)**: `return (n * (2 * a + (n - 1) * d)) / 2;`. Also, `term` would be a clearer name than `sum`.
