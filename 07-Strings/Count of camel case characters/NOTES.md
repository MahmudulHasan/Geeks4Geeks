# Count of camel case characters

## Idea

Count the uppercase letters.

## How the code works

1. Make a lowercase copy of the string.
2. For each position, turn the lowercase letter back to uppercase.
3. If that equals the original character, it was uppercase.

Example: `"ckjkUUYII"` → 5.

## Complexity

- **Time: O(n)**, because one pass to lowercase and one to compare.
- **Space: O(n)**, because the lowercase copy.

[What does Big-O mean?](../../COMPLEXITY.md)

## What can be better

Digits and symbols do not change with case, so they would be counted too. A range check counts only capitals and uses **O(1)** space, as the problem expects:

```js
let count = 0;
for (const c of s) if (c >= 'A' && c <= 'Z') count++;
return count;
```
