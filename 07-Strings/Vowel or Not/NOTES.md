# Vowel or Not

## Idea

Lowercase the letter and compare it with the five vowels.

## How the code works

1. `toLowerCase()` handles capitals.
2. Return `"YES"` for a vowel, otherwise `"NO"`.

Example: `'A'` → `"YES"`.

## Complexity

- **Time: O(1)**, because one character and five comparisons.
- **Space: O(1)**, because one lowercase letter.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Shorter: `return 'aeiou'.includes(c.toLowerCase()) ? 'YES' : 'NO';`
