# Remove vowels from string

## Idea

Keep only the characters that are not vowels.

## How the code works

1. Split into characters.
2. `filter` drops those found in `"aeiou"`.
3. Join the rest.

Example: `"welcome"` → `"wlcm"`.

## Complexity

- **Time: O(n)**, because each character is checked against 5 vowels, a fixed cost.
- **Space: O(n)**, because the character arrays and result string.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Fine. One line with a regular expression: `return s.replace(/[aeiou]/g, '');`
