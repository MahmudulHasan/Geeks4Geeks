# Remove Consecutive Characters

## Idea

Replace every run of the same letter with a single letter, using a regular expression.

## How the code works

In `/(.)\1+/g`:
- `(.)` captures one character,
- `\1+` matches more copies of it,
- `'$1'` keeps just one,
- `g` applies it to the whole string.

Example: `"aabb"` → `"ab"`.

## Complexity

- **Time:** **O(n)**.
- **Space:** **O(n)**.

## What can be better

Already optimal and concise.
