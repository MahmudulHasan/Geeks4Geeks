# Check for Binary String

## Idea

The string is binary if every character is `0` or `1`.

## How the code works

1. Check each character.
2. Return `false` at the first one that is neither.
3. Otherwise return `true`.

Example: `"101"` → true. `"75"` → false.

## Complexity

- **Time:** **O(n)**.
- **Space:** **O(1)**.

## What can be better

Optimal. A one-line form: `return /^[01]+$/.test(s);`
