# Simple Interest

## Idea

Apply the formula `P × R × T / 100`.

## How the code works

1. Compute the interest.
2. `toFixed(2)` formats it with two decimals. It returns a **string**.

Example: `100, 20, 2` → `"40.00"`.

## Complexity

- **Time: O(1)**, because a fixed formula.
- **Space: O(1)**, because one short string.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

`parseFloat` does nothing here, since the value is already a number: `return ((P * R * T) / 100).toFixed(2);`
