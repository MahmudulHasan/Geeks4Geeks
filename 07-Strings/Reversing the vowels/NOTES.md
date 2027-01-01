# Reversing the vowels

## Idea

Use two pointers from both ends and swap vowels when both point at one.

## How the code works

1. `i` starts at the left, `j` at the right.
2. If `s[i]` is not a vowel, move `i` right.
3. Else if `s[j]` is not a vowel, move `j` left.
4. Else swap them and move both.

Example: `"practice"` → vowels a, i, e become e, i, a → `"prectica"`.

## Complexity

- **Time: O(n)**, because the two pointers together cross the string once.
- **Space: O(n)**, because the character array.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Already optimal.
