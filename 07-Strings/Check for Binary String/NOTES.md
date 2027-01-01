# Check for Binary String

## Idea

The string is binary if every character is `0` or `1`.

## How the code works

1. Check each character.
2. Return `false` at the first one that is neither.
3. Otherwise return `true`.

Example: `"101"` → true. `"75"` → false.

## Complexity

- **Time: O(n)**, because each character is checked once; it stops early on a bad one.
- **Space: O(1)**, because only the index.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal. A one-line form: `return /^[01]+$/.test(s);`
