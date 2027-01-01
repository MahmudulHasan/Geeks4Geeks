# GCD of two numbers

## Idea

Euclid's algorithm: `gcd(a, b)` is the same as `gcd(b, a % b)`.

## How the code works

1. While `b` is not 0, replace `(a, b)` with `(b, a % b)`.
2. When `b` becomes 0, `a` is the answer.

Example: `(48, 18)` → `(18, 12)` → `(12, 6)` → `(6, 0)` → 6.

## Complexity

- **Time: O(log min(a, b))**, because the remainder shrinks quickly: every two steps it at least halves.
- **Space: O(1)**, because only two or three variables.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal. `[a, b] = [b, a % b];` removes the `temp` variable.
