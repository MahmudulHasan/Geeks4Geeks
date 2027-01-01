# Fascinating Number

## Idea

Join `n`, `2n` and `3n`. The number is fascinating if that string uses each digit 1-9 exactly once.

## How the code works

1. Numbers below 100 are rejected.
2. Build the joined string.
3. It must be exactly 9 characters long.
4. A `Set` of 9 different digits with no `0` means 1-9 each appear once.

Example: 192 → `192384576` → true.

## Complexity

- **Time: O(d)**, because building and checking the joined string touches each digit once. Only 3-digit numbers can give exactly 9 digits.
- **Space: O(d)**, because the strings and set hold those digits.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already clean and correct.
