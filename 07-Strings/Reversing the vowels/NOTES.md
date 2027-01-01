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

- **Time:** **O(n)**.
- **Space:** **O(n)** for the character array.

## What can be better

Already optimal.
