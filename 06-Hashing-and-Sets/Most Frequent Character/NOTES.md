# Most Frequent Character

## Idea

Count each of the 26 letters, then pick the one with the highest count.

## How the code works

1. `freq` has one slot per letter; `'a'` is slot 0.
2. Count every character.
3. Scan from `a` to `z` and replace the best only on a **strictly** higher count, so ties go to the alphabetically smaller letter.

Example: `"output"` → `t` and `u` tie → `t`.

## Complexity

- **Time: O(n)**, because one pass to count, then 26 fixed steps.
- **Space: O(1)**, because always 26 counters.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Optimal.
