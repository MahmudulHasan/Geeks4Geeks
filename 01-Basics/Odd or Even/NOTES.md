# Odd or Even

## Idea

A number is even if dividing by 2 leaves no remainder.

## How the code works

1. If `N % 2 === 0`, return `"even"`.
2. Otherwise return `"odd"`.

Example: 15 → `"odd"`, 44 → `"even"`.

## Complexity

- **Time: O(1)**, because one remainder check.
- **Space: O(1)**, because no extra storage.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Nothing important. Shorter: `return N % 2 === 0 ? "even" : "odd";`
