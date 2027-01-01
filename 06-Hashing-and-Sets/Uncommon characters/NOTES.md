# Uncommon characters

## Idea

Find letters that are in one string but not the other.

## How the code works

1. Make a `Set` of each string.
2. Collect letters of the first that are not in the second, and the reverse.
3. Sort and join.

Example: `"characters"` and `"alphabets"` → `"bclpr"`.

## Complexity

- **Time:** **O(n + m)**: sorting at most 26 letters is constant.
- **Space:** **O(1)**: at most 26 letters.

## What can be better

Already optimal.
