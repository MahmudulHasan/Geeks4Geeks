# First Repeated Character

## Idea

Remember the letters already seen. The first letter you meet again is the answer.

## How the code works

1. For each character, check the `Set`.
2. If it is there, return it.
3. Otherwise add it. If nothing repeats, return -1.

Example: `"hellogeeks"` → `l`.

## Complexity

- **Time:** **O(n)**.
- **Space:** **O(1)**: at most 26 lowercase letters.

## What can be better

Optimal. Returning the string `"-1"` would match the problem statement and keep one return type.
