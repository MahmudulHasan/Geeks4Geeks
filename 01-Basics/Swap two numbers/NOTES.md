# Swap two numbers

## Idea

Swap two values without a temporary variable, using addition and subtraction.

## How the code works

1. `a = a + b` stores the total.
2. `b = a - b` gives the old `a`.
3. `a = a - b` gives the old `b`.

Example: `13, 9` → a=22, b=13, a=9 → `[9, 13]`.

## Complexity

- **Time: O(1)**, because three arithmetic steps.
- **Space: O(1)**, because no temporary variable; the returned array has two items.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

JavaScript can swap directly, which is clearer and has no precision risk with very large numbers: `[a, b] = [b, a];`
