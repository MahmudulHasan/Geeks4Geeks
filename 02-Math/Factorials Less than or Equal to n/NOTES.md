# Factorials Less than or Equal to n

## Idea

Build factorials one after another and stop when one is larger than `n`.

## How the code works

1. Start with `factorial = 1` (that is 1!).
2. While it is at most `n`, save it.
3. Multiply by the next number to get the next factorial.

Example: `n = 20` → `[1, 2, 6]`.

## Complexity

- **Time:** **O(k)**, where k is the number of factorials up to n (fewer than 20 here).
- **Space:** **O(k)** for the result.

## What can be better

Already good.
